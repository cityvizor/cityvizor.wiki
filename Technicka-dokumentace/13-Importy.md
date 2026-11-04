Cityvizor podporuje následující vstupní cesty a formáty importu dat:

* `cityvizor` – vstupní CSV formát pro účetní záznamy, platby a číselník akcí. Používá jej ODT modul i ruční import souborů vytvořených externím konvertorem.
* `ginis_kxx` – přímý import účetního a rozpočtového souboru KXX (věta 56g) ze systému GINIS. Soubory lze nahrát v administraci nebo předat přes importní API. ODT modul nadále používá Cityvizor ZIP a formát `cityvizor`.
* `internetstream` – automatický import otevřených dat. Worker podle nastavení roku stáhne ZIP se soubory `RU.csv` a `SK.csv`, převede je na účetní záznamy a platby a zapíše je do Cityvizoru.
* `pbo_expected_plan`, `pbo_real_plan`, `pbo_aa_names` – samostatné CSV importy očekávaného plánu, reálného plánu a názvů analytických účtů příspěvkových organizací.

```mermaid
flowchart TB
  subgraph ODT[ODT modul]
    direction TB
    O1["GINIS"]
    O2["ODT modul"]
    O3["Formát cityvizor<br/>ZIP: data / accounting / payments / events CSV"]
    O4["Import API<br/>automatizované předání"]
    O1 --> O2 --> O3 --> O4
  end

  subgraph INTERNET[InternetStream]
    direction TB
    I1["InternetStream / open data"]
    I2["ZIP: RU.csv + SK.csv"]
    I3["Automatické stažení z URL<br/>podle periody nastavené u roku"]
    I1 --> I2 --> I3
  end

  subgraph KXX[KXX bez ODT modulu]
    direction TB
    K1["GINIS"]
    K2["Účetní KXX + rozpočtový KXX"]
    K5["Upload v administraci<br/>nebo přes importní API"]
    K1 --> K2 --> K5
  end

  subgraph PBO[PBO]
    direction TB
    P1["PBO CSV<br/>očekávaný plán / reálný plán / názvy"]
    P2["Ruční upload v administraci"]
    P1 --> P2
  end

  O4 --> UPLOAD
  K5 --> UPLOAD
  P2 --> UPLOAD
  I3 --> DOWNLOAD

  UPLOAD["HTTP server<br/>uloží CSV / KXX nebo rozbalí ZIP<br/>do importního adresáře"]
  DOWNLOAD["Download worker<br/>stáhne ZIP z URL a rozbalí jej<br/>do importního adresáře"]
  Q["Společná fronta<br/>app.imports: pending"]
  W["Worker vezme job z fronty<br/>a podle formátu spustí parser"]

  UPLOAD --> Q
  DOWNLOAD --> Q
  Q --> W

  W -->|"ODT / CSV: cityvizor"| CV["Cityvizor parser"]
  W -->|ginis_kxx| GK["GINIS KXX parser a transformer"]
  W -->|internetstream| IS["InternetStream parser"]
  W -->|PBO| PP["PBO parser"]

  CV --> D1[("data.accounting<br/>data.payments<br/>data.events")]
  IS --> D2[("data.accounting<br/>data.payments")]
  PP --> D3[("data.pbo_expected_plans<br/>data.pbo_real_plans<br/>data.pbo_aa_names")]
  GK --> D2

  D1 -->|"změna účetnictví obce"| S["Přepočet souhrnů<br/>ve stejné transakci"]
  D2 -->|"změna účetnictví obce"| S
  S --> D4[("data.accounting_year_summaries<br/>data.accounting_group_summaries")]

  classDef automatic fill:#e9f7ec,stroke:#4b8f58,color:#18351d;
  classDef manual fill:#e8f1ff,stroke:#4a78b8,color:#14253d;
  classDef process fill:#fff4dd,stroke:#b8892d,color:#3f2c0c;
  classDef database fill:#f3eafa,stroke:#80609a,color:#291d33;

  class O1,O2,O3,O4,I1,I2,I3 automatic;
  class K1,K2,K5,P1,P2 manual;
  class UPLOAD,DOWNLOAD,Q,W,CV,IS,PP,GK,S process;
  class D1,D2,D3,D4 database;
```

## Import pipeline

Graf výše zachycuje zdroje dat i jejich společnou cestu přes frontu. Uvnitř aplikace má import dvě oddělené fáze: přijetí vstupu a asynchronní zpracování workerem.

### 1. Přijetí vstupu a vytvoření jobu

Import může začít dvěma způsoby:

* **Upload přes API** – administrace, ODT modul nebo jiný klient odešle multipart request. Express router ověří rok a oprávnění, případně založí záznam roku v `app.years`, vytvoří unikátní importní adresář a do něj přesune CSV nebo KXX, případně rozbalí ZIP.
* **Automatické stažení** – u roků s nastaveným `importUrl` a `importPeriodMinutes` kontroluje worker při startu a každých deset minut, zda nastal čas na nový import. Stáhne ZIP, rozbalí jej a u formátu `internetstream` předem ověří přítomnost neprázdných souborů `RU.csv` a `SK.csv`.

Obě cesty nakonec vytvoří v `app.imports` záznam se stavem `pending`. Obsahuje zejména profil, rok, formát, cestu k importnímu adresáři a příznak `append`. Odpověď upload API tedy potvrzuje přijetí jobu, nikoli úspěšné zapsání dat.

`POST` standardně nahrazuje data odpovídající nahraným souborům, zatímco podporované `PATCH` endpointy nastavují režim append. InternetStream vždy nahrazuje účetní záznamy i platby daného profilu a roku.

Pod `/api/import/profiles/:profile` podporují `PATCH` cesty `/data`, `/payments`, `/events`, `/plans/expected` a `/plans/real`. Cesty `/accounting` a `/aa/names` mají pouze funkční `POST`; připojovací režim pro ně klient nabízí, ale odpovídající serverová cesta chybí.

Při automatickém stahování vzniká job až po úspěšném stažení, rozbalení a případné vstupní kontrole ZIPu. Selhání v této fázi se zapisuje do konzolového logu workeru a nemusí být vidět v historii importů. Pokud poslední job daného profilu a roku ještě čeká nebo běží, automatické stažení se přeskočí; jinak se perioda počítá od jeho dokončení, případně vytvoření.

### 2. Zpracování workerem

Samostatný Node.js/TypeScript worker kontroluje frontu každých deset sekund. Pokud právě žádný import neběží, vybere nejstarší `pending` job, označí jej jako `processing` a podle hodnoty `format` spustí odpovídající importer:

* `cityvizor` → Cityvizor parser,
* `internetstream` → InternetStream parser,
* `ginis_kxx` → GINIS KXX parser a transformer,
* `pbo_expected_plan`, `pbo_real_plan`, `pbo_aa_names` → PBO parser.

Cityvizor, InternetStream a GINIS KXX mají odlišné vstupní soubory a vlastní parsery. Jejich parsery a transformery ale převádějí řádky do stejné interní reprezentace `ImportChunk`, která rozlišuje účetní záznam, platbu a akci. Tyto objekty potom procházejí společnou validací `PostprocessingTransformer` a společným zápisem přes `DatabaseWriter`. Společná část tedy začíná až za parsery; nejde o společný souborový formát. PBO importy používají vlastní záznamy, validaci a writer.

Fronta je určená pro sériové zpracování jedním workerem. Výběr a převzetí jobu nemají atomický zámek, takže více souběžných workerů může převzít stejný job. Job ve stavu `processing` starší než 30 minut worker označí jako chybný; toto označení samo o sobě nezastaví případné stále běžící zpracování.

Importer načte soubory z `importDir`, naparsuje a zvaliduje řádky a přes transformery je zapíše do příslušných tabulek `data.*`. Zápis business dat probíhá v databázové transakci: při běžné chybě se změny rollbacknou, jinak se commitnou. Aktualizace validity roku a finálního stavu importu probíhají samostatně mimo tuto transakci.

Pokud se změnilo účetnictví obce (`municipality`), worker před commitem zavolá `rebuildAccountingSummaries` pro daný profil a rok. Přepočet obnoví roční a skupinové souhrny v `data.accounting_year_summaries` a `data.accounting_group_summaries`, včetně příjmů, výdajů, financování a částek vlastních převodů. Probíhá ve stejné transakci jako zdrojová data; jeho chyba proto vrátí zpět i import. Spouští jej Cityvizor import s účetními daty, InternetStream a GINIS KXX. Samotný číselník akcí a PBO importy jej nespouštějí. Přepočet běží i při vypnutém flagu `precomputed-accounting-summaries`, který řídí pouze čtení veřejného API.

Po dokončení worker uloží do `app.imports` stav `success` nebo `error`, čas dokončení, chybovou zprávu a logy. InternetStream může skončit jako `success` s nenulovým `warningCount`, pokud přeskočil jednotlivé neplatné řádky, ale oba vstupní soubory obsahovaly použitelná data. GINIS KXX může obdobně skončit úspěšně s varováními po vynechání známých nepoužívaných typů nebo technických účetních vět; podrobnosti jsou níže.

## Cityvizor import

Formát `cityvizor` je CSV formát pro předání dat do Cityvizoru. Přímo jej vytváří ODT modul; připravit jej mohou také externí konvertory. Takto připravené soubory lze předat přes importní API nebo ručně nahrát v administraci. InternetStream naproti tomu používá vlastní soubory `RU.csv` a `SK.csv`, které zpracovává samostatný parser.

Jeden Cityvizor importní adresář může obsahovat několik CSV souborů; importer je rozpoznává podle názvu bez ohledu na velikost písmen.

| Vzor názvu souboru | Účel | Data odstraněná před importem v režimu nahrazení |
| --- | --- | --- |
| `/^.*accounting.*\.csv/` | Účetní záznamy | `data.accounting` |
| `/^.*payments.*\.csv/` | Platby a faktury | `data.payments` |
| `/^.*data.*\.csv/` | Společný soubor účetních záznamů a plateb | `data.accounting` a `data.payments` |
| `/^.*events.*\.csv/` | Číselník akcí | `data.events` |

První tři druhy souborů procházejí stejným datovým parserem. Z každého řádku vznikne účetní záznam; u typů `KDF` a `KOF` navíc vznikne odpovídající platba. Název souboru tedy ovlivňuje především to, která původní data se při režimu nahrazení smažou. V režimu append se předchozí data nemažou.

Řádky typu `POK` představují skutečnost a řádky typu `ROZ` rozpočet. CSV používá středník jako oddělovač. Parser podporuje anglické i vybrané české aliasy hlaviček, nezávisle na velikosti písmen; povinné sloupce závisejí na typu profilu a souboru. Následná validace kontroluje povinné hodnoty, čísla a data. Chyba v běžném Cityvizor importu ukončí celý job a zápis doménových dat se vrátí zpět.

## GINIS import a formát KXX

Účetní systém GINIS poskytuje data dvěma cestami:

* **S ODT modulem** – modul vytvoří ZIP s CSV ve formátu Cityvizoru a odešle jej přímo do importního API. Server proto zakládá běžný job s formátem `cityvizor`.
* **Bez ODT modulu** – účetní a rozpočtová data se vyexportují jako dva soubory KXX (věta 56g). Ty lze přímo nahrát v administraci volbou **GINIS KXX** nebo odeslat přes importní API. Server zakládá jeden společný job s formátem `ginis_kxx`.

Přímý import KXX zajišťuje serverový worker v `server/src/worker/import/ginis/`. Parser používá `kxx-reader` a Cityvizor fork `kxx-reader-core`, transformer převádí načtené záznamy na `ImportChunk` a zápis pokračuje přes společnou validaci a `DatabaseWriter`.

### Předání souborů a režim importu

Endpoint `POST /api/import/profiles/:profile/ginis-kxx` přijímá multipart request:

| Pole | Obsah |
| --- | --- |
| `accounting` | Jeden neprázdný účetní soubor s příponou `.kxx`. |
| `budget` | Jeden neprázdný rozpočtový soubor s příponou `.kxx`. |
| `year` | Cílový rok v rozsahu 1900–9999. |
| `validity` | Volitelné datum platnosti dat; administrace jeho vyplnění vyžaduje. |

Přípona souborů se kontroluje bez ohledu na velikost písmen. API soubory uloží jako `ucto.kxx` a `rozp.kxx`; původní název tedy neurčuje jejich roli. Worker v importním adresáři očekává právě jeden `ucto*.kxx` a jeden `rozp*.kxx` soubor.

Tato cesta vždy nahrazuje účetní záznamy i platby daného profilu a roku (`append: false`). PATCH ani ZIP nepřijímá. Soubory mají obsahovat úplný snímek účetnictví a rozpočtu cílového roku, nikoli pouze přírůstek od předchozího importu.

Číselník akcí se KXX importem nemaže ani nevytváří. V administraci lze přiložit samostatný CSV číselník, který se odešle jako jiný job a není součástí stejné datové transakce.

Před nahrazením dat worker projde oba soubory a ověří jejich použitelnost. Kontroluje cílový rok, shodu IČO a jednotky mezi záznamy obou souborů i jejich účetní nebo rozpočtovou roli. Účetní soubor nesmí obsahovat rozpočtové typy 2/3/7/8 a rozpočtový nesmí obsahovat skutečnost typu 0. Shodné soubory nebo soubor bez použitelných účetních pohybů import odmítne. Kontrola shody IČO a jednotky mezi vstupy sama o sobě neověřuje IČO cílového profilu.

Oba soubory a u obcí i následný přepočet souhrnů se zpracují v jedné datové transakci. Při chybě kteréhokoli souboru se vrátí zpět účetní data i platby celého KXX importu.

### Struktura .kxx dokumentu (věta 56g)

KXX používá kódování Windows-1250 a řádky s poli pevné šířky. Soubor obsahuje pět typů řádků:

* `5/@` – hlavička souboru,
* `6/@` – hlavička období a druhu dokladu,
* `G/@` – jednotlivý účetní pohyb (`balance`),
* `G/#` – popis a strukturovaná metadata dokladu,
* `G/$` – textový popis účetního pohybu.

Po sobě jdoucí řádky se stejným číslem dokladu parser spojuje do objektu `KxxRecord`, který obsahuje jednotlivé `balances`, metadata a komentáře. Při změně čísla dokladu nebo nové hlavičce se předchozí záznam uzavře. Hlavička `6/@` určuje období a typ následujících dokladů, sama nepředstavuje jeden doklad.

#### 5/@ – hlavička celého .kxx souboru

```
5/@iiiiiiii[jj]nnnnnnncccc
```

* `iiiiiiii` – osmimístné IČO,
* `[jj]` – volitelná dvoumístná jednotka; hranaté závorky nejsou součástí souboru,
* `nnnnnnn` – sedm číselných pozic hlavičky, jejichž obsah současný parser dále nevyhodnocuje,
* `cccc` – čtyřznakový údaj zpracovatelského programu, který parser dále nevyhodnocuje.

Příklad:

```
5/@44992785160009000MBMC
```

IČO je `44992785`, následující `16` označuje jednotku. Nejde o desetimístné IČO. Tato jednotka je samostatný údaj hlavičky, nikoli ORJ účetního pohybu.

#### 6/@ – hlavička období a druhu dokladu

```
6/@iiiiiiii[jj]mmzz t rrrr
```

* `iiiiiiii` – osmimístné IČO,
* `[jj]` – volitelná dvoumístná jednotka,
* `mm` – měsíc 01–12,
* `zz` – dvoumístný druh dokladu; jeho zpracování popisuje tabulka níže,
* `t` – identifikátor vstupu 0–7,
* `rrrr` – účetní rok; musí odpovídat cílovému roku importu.

Příklad:

```
6/@44992785160102 2 2023
```

Jde o IČO `44992785`, jednotku `16`, leden 2023 a druh dokladu 02. Parser kontroluje formát identifikátoru vstupu, ale neprovádí jeho původní příkazy pro připojování, přepisování nebo mazání měsíčních dokladů. Rozsah nahrazení řídí celý roční import. Jedinečnost kombinace měsíce a druhu dokladu parser nekontroluje.

#### G/@ – řádek dokladu

Následující vzor představuje jeden řádek; mezery mezi skupinami jsou doplněné pouze pro čitelnost:

```
G/@ dd ccccccccc 000 sss aaaa kk oooooo llll zzz uuuuuuuuu jjjjjjjjjj ggggggggggggg mmmmmmmmmmmmmmmmmm _ dddddddddddddddddd _
```

* `dd` – den zaúčtování, 2 místa; spolu s měsícem a rokem z hlavičky musí tvořit platné datum,
* `ccccccccc` – číslo dokladu, 9 pozic s číslicemi nebo mezerami,
* `000` – oddělovač,
* `sss` – syntetický účet (SU), 3 místa,
* `aaaa` – analytický účet (AU), 4 místa s číslicemi nebo mezerami,
* `kk` – kapitola (KAP), 2 místa,
* `oooooo` – pole oddílu/paragrafu, 6 míst; parser první dvě číslice přeskočí a poslední čtyři použije jako paragraf (ODPA),
* `llll` – položka (POL), 4 místa,
* `zzz` – záznamová jednotka (ZJ), 3 místa,
* `uuuuuuuuu` – účelový znak (ÚZ), 9 míst,
* `jjjjjjjjjj` – organizační jednotka (ORJ), 10 míst,
* `ggggggggggggg` – organizace (ORG), 13 míst,
* `mmmmmmmmmmmmmmmmmm` – má dáti, 18 číslic: 16 pro celou část a 2 pro haléře,
* `dddddddddddddddddd` – dal, stejný formát,
* `_` – pozice znaménka za každou částkou: mezera pro kladnou částku, `-` pro zápornou.

Desetinná tečka v souboru není zapsaná; parser ji doplní před poslední dvě číslice. Znaménko `C` současná vstupní validace nepřijímá. Částky má dáti a dal se vyhodnocují obě, výsledná částka je jejich rozdíl.

U technických pohybů s položkou mimo interval `1000 < POL < 9000` parser připouští také velká písmena v ÚZ a ORG, například zahraniční identifikátor. Tato pole před předáním knihovnímu parseru nahradí nulami; technický pohyb se následně vynechá. U zahrnovaných rozpočtových položek musí být ÚZ a ORG číselné.

#### G/# – přenos popisu a metadat dokladu

```
G/#rrrrccccccccctext
```

* `rrrr` – čtyřmístné číselné pořadí řádku popisu,
* `ccccccccc` – devět pozic čísla dokladu,
* `text` – volný popis nebo seznam položek `*KEY-value;`.

Metadata se ukládají do `KxxRecord.meta`. Pro vytvoření plateb se používají zejména:

* `IC` – IČO protistrany (`counterpartyId`),
* `DICT` – název protistrany (`counterpartyName`),
* `EVKT` – popis platby,
* `EVK` – evidenční kniha ve tvaru `*EVK-key-value;`; klíče `KDF` a `KOF` rozlišují došlé a odeslané faktury.

Příklad:

```
G/#0001   100001*IC-12345678;*DICT-Dodavatel;*EVK-KDF-2023001;*EVKT-Oprava budovy;
```

IČO ani název protistrany nejsou povinné. Pokud není vyplněné `EVKT`, transformer použije první řádek komentářů dokladu. Komentáře dokladu vznikají z volného textu `G/#`, který neobsahuje strukturované položky; nejde o popisy jednotlivých pohybů z `G/$`.

#### G/$ – přenos popisu řádku dokladu

```
G/$rrrrccccccccctext
```

* `rrrr` – čtyřmístné číselné pořadí řádku popisu,
* `ccccccccc` – devět pozic čísla dokladu,
* `text` – textový popis posledního předchozího účetního pohybu daného dokladu.

Parser tyto texty ukládá do `comments` příslušného `balance`. Současný transformer je nepoužívá jako náhradní popis platby.

Příklad:

```
G/@07   100003000231000000003639612200000000000000000000001610000000000000000000000000000 000000000015200000 
G/$0001   100003Komunální služby a územní rozvoj - akce "Prvky pro psí výběh"
```

### Převod účetních pohybů

`transformKxxRecord` v `ginis/transformer.ts` nejprve ověří datum, identifikaci záznamu a podporovaný druh dokladu:

| Druh dokladu v KXX | Zpracování |
| --- | --- |
| 0 – skutečnost | Účetní záznam `UCT`, nebo `KDF`/`KOF` podle metadat faktury. U faktury navíc vznikne platba. |
| 2 – schválený rozpočet | Účetní záznam `ROZ`. |
| 3, 7, 8 – změny rozpočtu | Účetní záznam `ROZ` se zachováním znaménka změny. |
| 1, 4, 5, 6, 9, 10, 11, 12, 13, 15, 16 | Vynechají se s diagnostikou `IGNORED_RECORD_TYPE`. |
| 18 | Vynechá se kvůli kompatibilitě s dřívějším demem; význam typu není ověřený. |
| Ostatní typy | Import skončí chybou. |

Výsledný rozpočet zahrnuje schválený rozpočet typu 2 a změny typů 3/7/8. Samostatné typy `RozSch` nebo `RozPz` se do Cityvizoru nezapisují.

Transformer používá pouze pohyby s `1000 < POL < 9000`. Ostatní vynechá s diagnostikou `TECHNICAL_BALANCE`. U zahrnutých pohybů zachovává paragraf, položku, ORG jako akci a ORJ jako jednotku. Financování a vlastní převody se při importu nevyřazují.

Výsledná částka se počítá se zachováním haléřové přesnosti:

* pro výdajové položky `5000 <= POL < 8000` jako `dal − má dáti`,
* pro ostatní zahrnuté položky jako `má dáti − dal`.

Z každého zahrnutého pohybu vznikne jeden účetní záznam. Pokud jde o skutečnost typu 0 a metadata obsahují `EVK.KDF` nebo `EVK.KOF`, vznikne navíc jedna platba se stejnou částkou a klasifikací. Současný výskyt obou fakturačních klíčů je chyba. Rozpočtové pohyby platby nevytvářejí.

Pohyby se před zápisem neseskupují podle paragrafu, položky, akce nebo jednotky. Faktura je už zahrnutá v příslušném účetním pohybu, proto se nevytváří další účetní kopie ani záporná korekce. Datum platby se sestavuje z místních částí data bez převodu přes UTC.

Před předáním do writeru se validují všechny výstupní chunky jednoho zdrojového záznamu, včetně rozsahu částky pro `numeric(14,2)`. Neplatná klasifikace, datum, částka nebo neznámý druh dokladu způsobí chybu celého importu. Známé vynechávané typy a technické pohyby jsou naproti tomu varováním.

Parserová varování a diagnostiky se zapisují do logu spolu s názvem souboru; diagnostiky obsahují také číslo a typ záznamu. Každé hlášení zvyšuje `warningCount`. Jde o počet hlášení, nikoli počet unikátních vynechaných záznamů. Import může skončit úspěšně s varováními, pokud oba soubory obsahují použitelné účetní pohyby a zápis i přepočet souhrnů proběhnou bez chyby.
