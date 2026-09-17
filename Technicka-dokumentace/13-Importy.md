Cityvizor podporuje následující vstupní cesty a formáty importu dat:

* `cityvizor` – výměnný vstupní CSV formát pro účetní záznamy, platby a číselník akcí. Používá jej ODT modul i ruční import souborů vytvořených externím konvertorem.
* GINIS / KXX – ODT modul vytvoří Cityvizor ZIP a předá jej přes importní API. Bez ODT modulu je nejprve nutné převést soubory KXX (věta 56g) na `accounting.csv` a `payments.csv`; do aplikace pak vstupují jako formát `cityvizor`.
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
    K2["KXX"]
    K3["KXX parser"]
    K4["Formát cityvizor<br/>accounting.csv + payments.csv"]
    K5["Ruční upload v administraci"]
    K1 --> K2 --> K3 --> K4 --> K5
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

  UPLOAD["HTTP server<br/>přijme upload a rozbalí soubory<br/>do importního adresáře"]
  DOWNLOAD["Download worker<br/>stáhne ZIP z URL a rozbalí jej<br/>do importního adresáře"]
  Q["Společná fronta<br/>app.imports: pending"]
  W["Worker vezme job z fronty<br/>a podle formátu spustí parser"]

  UPLOAD --> Q
  DOWNLOAD --> Q
  Q --> W

  W -->|"ODT + KXX: cityvizor"| CV["Cityvizor parser"]
  W -->|internetstream| IS["InternetStream parser"]
  W -->|PBO| PP["PBO parser"]

  CV --> D1[("data.accounting<br/>data.payments<br/>data.events")]
  IS --> D2[("data.accounting<br/>data.payments")]
  PP --> D3[("data.pbo_expected_plans<br/>data.pbo_real_plans<br/>data.pbo_aa_names")]

  classDef automatic fill:#e9f7ec,stroke:#4b8f58,color:#18351d;
  classDef manual fill:#e8f1ff,stroke:#4a78b8,color:#14253d;
  classDef process fill:#fff4dd,stroke:#b8892d,color:#3f2c0c;
  classDef database fill:#f3eafa,stroke:#80609a,color:#291d33;

  class O1,O2,O3,O4,I1,I2,I3 automatic;
  class K1,K2,K3,K4,K5,P1,P2 manual;
  class UPLOAD,DOWNLOAD,Q,W,CV,IS,PP process;
  class D1,D2,D3 database;
```

## Import pipeline

Graf výše zachycuje zdroje dat i jejich společnou cestu přes frontu. Uvnitř aplikace má import dvě oddělené fáze: přijetí vstupu a asynchronní zpracování workerem.

### 1. Přijetí vstupu a vytvoření jobu

Import může začít dvěma způsoby:

* **Upload přes API** – administrace, ODT modul nebo jiný klient odešle multipart request. Express router ověří rok a oprávnění, případně založí záznam roku v `app.years`, vytvoří unikátní importní adresář a do něj přesune CSV nebo rozbalí ZIP.
* **Automatické stažení** – u roků s nastaveným `importUrl` a `importPeriodMinutes` kontroluje worker každých deset minut, zda nastal čas na nový import. Stáhne ZIP, rozbalí jej a u formátu `internetstream` předem ověří přítomnost neprázdných souborů `RU.csv` a `SK.csv`.

Obě cesty nakonec vytvoří v `app.imports` záznam se stavem `pending`. Obsahuje zejména profil, rok, formát, cestu k importnímu adresáři a příznak `append`. Odpověď upload API tedy potvrzuje přijetí jobu, nikoli úspěšné zapsání dat.

`POST` standardně nahrazuje data odpovídající nahraným souborům, zatímco podporované `PATCH` endpointy nastavují režim append. InternetStream vždy nahrazuje účetní záznamy i platby daného profilu a roku.

### 2. Zpracování workerem

Samostatný Node.js/TypeScript worker kontroluje frontu každých deset sekund. Pokud právě žádný import neběží, vybere nejstarší `pending` job, označí jej jako `processing` a podle hodnoty `format` spustí odpovídající importer:

* `cityvizor` → Cityvizor parser,
* `internetstream` → InternetStream parser,
* `pbo_expected_plan`, `pbo_real_plan`, `pbo_aa_names` → PBO parser.

Cityvizor a InternetStream mají odlišné vstupní soubory a vlastní parsery. Oba parsery ale převádějí řádky do stejné interní reprezentace `ImportChunk`, která rozlišuje účetní záznam, platbu a akci. Tyto objekty potom procházejí společnou validací `PostprocessingTransformer` a společným zápisem přes `DatabaseWriter`. Společná část tedy začíná až za parsery; nejde o společný souborový formát. PBO importy používají vlastní záznamy, validaci a writer.

Importy se zpracovávají sériově. Job ve stavu `processing` starší než 30 minut worker označí jako chybný; toto označení samo o sobě nezastaví případné stále běžící zpracování.

Importer načte soubory z `importDir`, naparsuje a zvaliduje řádky a přes transformery je zapíše do příslušných tabulek `data.*`. Zápis business dat probíhá v databázové transakci: při běžné chybě se změny rollbacknou, jinak se commitnou. Aktualizace validity roku a finálního stavu importu probíhají samostatně mimo tuto transakci.

Po dokončení worker uloží do `app.imports` stav `success` nebo `error`, čas dokončení, chybovou zprávu a logy. InternetStream může skončit jako `success` s nenulovým `warningCount`, pokud přeskočil jednotlivé neplatné řádky, ale oba vstupní soubory obsahovaly použitelná data.

## Cityvizor import

Formát `cityvizor` je CSV formát pro předání dat do Cityvizoru. Přímo jej vytváří ODT modul a stejný formát je také výstupem KXX parseru u převodu KXX bez ODT modulu. Takto připravené soubory lze předat přes importní API nebo ručně nahrát v administraci. InternetStream naproti tomu používá vlastní soubory `RU.csv` a `SK.csv`, které zpracovává samostatný parser.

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
* **Bez ODT modulu** – účetní a rozpočtová data se vyexportují jako soubory KXX (věta 56g). Ty je nejprve nutné převést na `accounting.csv` a `payments.csv` a výsledné soubory ručně nahrát v administraci jako import `cityvizor`.

Aktuální serverový worker formát `ginis` nepodporuje a KXX soubory přímo nezpracovává. Níže popsaný převodník pochází z vývojové větve `feature/importer`; není součástí hlavní importní pipeline v tomto repozitáři.

### Převod formátu KXX

Převodní logika je v projektu `Cityvizor.Importer.Converter`, který je součástí řešení `Cityvizor.Importer.sln`. Převod probíhá ve dvou hlavních krocích:

1. `KxxParser` načte jednotlivé řádky KXX a sestaví z nich objekty `KxxDocument`. Řádky patřící ke stejnému dokladu propojuje pomocí `DocumentId`.
2. `KxxRecordBuilder` dokumenty zvaliduje a převede na kolekce `AccountingRecord` a `PaymentRecord`, které odpovídají struktuře souborů `accounting.csv` a `payments.csv`.

Převodník může zpracovat účetní i rozpočtový KXX soubor, sloučí vytvořené záznamy a zapíše výsledná CSV. Další zpracování už zajišťuje standardní Cityvizor import popsaný výše.

![kxxParser](https://github.com/cityvizor/cityvizor/assets/54283724/82972f0f-507a-464e-9caf-4fe25aa289c9)



### Struktura  .kxx dokumentu (veta 56g)

Kxx soubor se sklada z radek 5 typu. Zacina radkou 5/@, ktera predtavuje hlavicku celeho souboru a obsahuje ICO organizace, jejiz ucetni data soubor obsahuje.  

Pak nasleduje mnozina bloku, z nichz kazdy zacina radkou 6/@. Kazdy blok predstavuje mnozinu ucetnich zaznamu daneho typu (urceneho polem "druh dokladu") pro dany mesic. Kombinace mesic a druh dokladu by v souboru mela byt unikatni.

Dale nasleduje mnozina G/@ radek, ktere predstavuji jednotlive ucetni zaznamy (`Balances`) pro dany mesic a typ, pripadne prokladanych G/$ radkami, krere ucetnim zaznamum pridavaji textove popisy. 

6/@ blok muze take obsahovat G/\# radky, ktere pridavaji popisy a metadata `KxxDocument`u (navazano podle `DocumentId`).

6/@ blok neurcuje `KxxDocument`, radky, ktere se vazi ke stejnemu `KxxDocument`u maji stejne `DocumentId` a jsou ve stejnem bloku.

#### 5/@ -  hlavicka celeho .kxx souboru

```
5/@xxxxxxxx00yy000cccc 
```

* `xxxxxxxx` 8-10 mist ICO - cely soubor obsahuje zaznamy pro jednu entitu urcenou timto ICO
* `00` delimiter
* `yy`  2 mista obdobi zpracovani - mesic
* `000` delimiter
* `cccc` 4 mista číslo licence zpracovatelského programu (ignorujeme)

Budeme parsovat z prava, tam vime fixni format

Priklad:

```
5/@44992785160009000MBMC
```

#### 6/@ - hlavicka zaznamu pro dany mesic

* do dalsiho 6/@ nasleduji zaznamy pro dane obdobi,G/@ zaznamy pak zacinaji dnem, ke kteremy se vazi
* dvojice mesic a druh dokladu(`DocumentType`) by mela byt v kxx souboru unikatni - kxx soubor muze obsahovat nejvys jeden blok pro dany mesic s danym druhem dokladu vstupu

```
6/@xxxxxxxxyyzz_t_rrrr 
```

* `xxxxxxxx ` 8 mist ICO (Medlanky maji z nejakeho duvodu 10 mist (s 16 na konci)) - asi by melo matchovat na to, co je na zacatku souboru
* `yy`  2 mista obdobi zpracovani - mesic
* `zz` - druh dokladu - aktualne podporujeme pouze hodnoty 0, 2 a 3, ostatni jsou logovany jako error a zaznam je ignorovan, urcuje typ vysledneho `accountingRecord`
  * 00 = běžný měsíc -> `POK`
  * 01 = počáteční stavy 
  * 02 = rozpočet schválený -> `RozSh`
  * 03 = rozpočet upravený (interní) -> `RozPz`
  * 04 = závěrečné zápisy 
  * 05 = uzavírací zápisy 
  * 06 = blokace rozpočtu 
  * 07 = rozpočet resortní 
  * 08 = rozpočet vládní 
  * 09 = požadavek na rozpočet 
* mezera
* `t` - identifikátor vstupu - ignorujeme
  * 0,1 = připojí doklad k existujícímu dokladu 
  * 2 = přepíše existující doklad se stejnou licencí 
  * 3 = přepíše existující doklad bez ohledu na licenci 
  * 4 = před vstupem vymaže kompletní měsíční data 
  * 5 = před vstupem vymaže kompletní měsíční data a po vstupu přepočte stavy 
  * 6 = před vstupem vymaže data podle měsíce a druhu dokladu 
  * 7 = před vstupem vymaže data podle měsíce a druhu dokladu a po vstupu přepočte stavy 
* mezera
* `rrrr` - účetní rok - pro nase ucely by mel byt u vsech zaznamu v jednom souboru stejny, protoze delame vzdy import v ramci jednoho roku

Priklad:

```
6/@44992785160102 2 2023
```

#### G/@ - radek dokladu

```
G/@ddccccccccc000sssaaaakkoooooollllzzzuuuuuuuuujjjjjjjjjjgggggggggggggmmmmmmmmmmmmmmmmmm_
dddddddddddddddddd_
```

* `dd` - den zauctovani, 2 mista
* `ccccccccc` - cislo dokladu, 9 mist, v datech medlanek casto obsahuje zleva mezery - ktere pravdepodobne nahrazuji leading zeros (semantically null), pro jedno cislo dokladu muzu mit (ve stejne sekci) hodne zaznamu
* `000` delimiter
* `sss` syntetika (SU) - 3 místa (cislice - melo by se to mapovat na neco v tabulce ciselniky?) (synteticky ucet)
* `aaaa`- analytika (AU) - 4 místa (cislice - melo by se to mapovat na neco v tabulce ciselniky?) (analyticky ucet)
* `kk` - kapitola(KAP) - 2 místa (cislice)
* `oooooo` - oddíl,paragraf (ODPA) - 6 míst (cislice)
* `llll` - položka (POL) - 4 místa (cislice)
* `zzz` - záznamová jednotka (ZJ) - 3 místa (cislice)
* `uuuuuuuuu` - účelový znak (UZ) - 9 míst (cislice)
* `jjjjjjjjjj` - organizační jednotka (ORJ) - 10 míst (cislice)
* `ggggggggggggg` - organizace (ORG) - 13 míst
* `mmmmmmmmmmmmmmmmmm` - má dáti - pevná desetinná tečka - 18 míst
* `dddddddddddddddddd` - dal - pevná desetinná tečka - 18 míst
  * cisla jsou uvedena s pevnou desetinnou teckou - 16 pozic pred desetinou teckou, posledni 2 za desetinnou teckou
  * podtrzitko je placeholder pro (vztahuje se k `ma dati` `dal` castkam)
    * mezeru pro kladnou castku 
    * `C` ci `-` pro zapornou castku
  * hopefully by v kazdem zaznamu melo byt nejvys jedno z nich nenulove

Priklad:

```
G/@01   100001000231001000006310516300000000000000000000001610000000000000000000000000000 000000000000002760 
```

#### G/\# přenos popisu dokladu  # 

* popis, co se vztahuje k celemu dokladu (ktery se sklada z potencialne vetsiho mnozstvi G/@ radek se stejnym cislem dokladu (`DocumentId`))

* následuje za posledním řádkem dokladu po případném popisu řádku dokladu

```
G/@01   830041000311030400000000000000000000000000000000000000000000000000000000000481100 000000000000000000 
G/@01   830041000603030000000000000025000000000000000000000000000000000000000000000000000 000000000000481100 
G/@01   830041000797031100000000060100000000011100000000000000000000000000000000000481100 000000000000000000 
G/@01   830041000797060300000001000500000000000000000000000000000000111000000000000000000 000000000000481100 
G/#0001   830041*PDD-A;*ODPH-2022;*ECDD-16000448/17;*DICT-Vlasák Petr;*EVK-DDP-201316000448;
G/#0002   830041*EVKT-16DDP1602 - pronájmy zahrádek;*PID-MBMCX001RAK2;
G/#0003   830041*OFJP-Vlasák Petr;*OFMP-Žebětínek 178/15, Brno, 62100, Česká republika;*DZP-20220301;*DUD-20220301;
G/#0004   830041*DVD-20220301;*DEV-20220301;*OZP-A;*POP-N;*INR-N;*ECDDO-16000448/17;*DUDO-20220301;
```

```
G/$rrrrccccccccctttttttttttttttttttttttttttttttttttttttt...
```

* `rrrr` - jednoznačné číslo řádky popisu v rámci dokladu
* `ccccccccc`  číslo dokladu,  melo by sedet na cislo dokladu na predchazejici G/@ radce
* `ttttttt...` - text k řádku dokladu - stringovy popis, libobvolne dlouhy, konci newline
  * seznam dvojic: `*key-value;` 
    * parsuji se do `Descriptions` dictionary na `KxxDocument`
    * nektere klice jsou specialni
      * `IC` - urcuje `CounterpartyId` (required na kxx dokumentu)
      * `DIC` - urcuje `CounterpartyName`  (required na kxx dokumentu)
      * `EVKT` - pokud je pritomny, jako descriptions se pouzije jeho hodnota, jinak se pouzije konkatenace `PlainTextDescriptions` nactenych z `G/$ ` radku
  * nebo EVK (evidencni kniha) zaznam: `*EVK-key-value;` `*EVK-DDP-201316000448;`
    * zajimaji nas klice: (pokud je jeden z nich pritomny, `KxxDocument` reprezentuje fakturu, hodnota pak urcuje typ `paymentRecordu`, co odpovida teto fakture)
      * `KOF` kniha odeslych faktur
      * `KDF` kniha doslych faktur

#### G/$ přenos popisu řádku dokladu 

* následuje pouze za G/@, ke kterému se vztahuje - pridava textovy popis predchazejicimu G/@ radku - vztahuje se k poslednimu predchozimu G/@ s prislusnym cislem dokladu

* parsuje se na `Descriptions` prislusne konkretnimu `DocumentBalance` zaznamu

  * priklad

    ```
    G/@07   100003000231000000003639612200000000000000000000001610000000000000000000000000000 000000000015200000 
    G/$0001   100003Komunální služby a územní rozvoj - akce "Prvky pro psí výběh"
    G/@07   100003000231000000003113612100000000006600000000001610000003192000000000000000000 000000000370000000 
    G/$0001   100003Základní škola - zapojení investičního transferu na akci"Projekt na Sportoviště a další prostory pro ZŠ Hudcova 35 a komunitní činnost v Medlánkách"
    G/@07   100003000231000000000000811500000000000000000000000000000000000000000000015200000 000000000000000000 
    G/$0001   100003Zapojení nedočerpaných finančních prostředků z roku 2021 do výdajů roku 2022 na akci "Prvky pro psí výběh"
    G/@07   100003000231000000000000811500000000000000000000000000000000000000000000370000000 000000000000000000 
    G/$0001   100003Zapojení nedočerpaných finančních prostředků z roku 2021 do výdajů roku 2022 na akci "Projekt na Sportoviště a další prostory pro ZŠ Hudcova 35"
    ```

```
G/$rrrrccccccccctttttttttttttttttttttttttttttttttttttttt...
```

* `rrrr` -  4 jednoznačné číslo řádky v dokladu v rámci dokladu 
* `ccccccccc` 9 číslo dokladu,  melo by sedet na cislo dokladu na predchazejici G/@ radce
* `ttttttt...` - text k řádku dokladu - stringovy popis, libobvolne dlouhy, konci newline

### KxxRecordBuilder

`KxxDocument` vyprodukovany predchozim krokem svoji strukturou neodpovida datum, ktere ocekava Cityvizor. Proto je potreba, aby `KxxRecordBuilder` data preusporadal do `AccountingRecords` a `PaymentRecords`, ktere uz odpovidaji strukture dat Cityvizoru.

`KxxRecordBuilder` nejprve zvaliduje, zda `KxxDocument` ma podporovany typ (`DocumentType` nacteny z 6/@ hlavicky bloku). Aktualne podporujeme pouze hodnoty 0, 2, 3. Pokud se jedna o `AccountingRecord` (viz. nize), `DocumentType` urcuje typ recodu.

```
0 => POK
2 => RozSch // rozpocet schvaleny
3 => RozPz // rozpocet po zmenach
```

`KxxRecordBuilder` musi odlisit, zda dany `KxxDocument` obsahuje data, ktera odpovidaji Cityvizorovym `AccountingRecords` , nebo `PaymentRecords`.  To je urceno tim, zda `EvkDesriptions` (evidencni kniha) (naparsovane z G/\# radku) obsahuji klic `KDF` (kniha doslych faktur) ci `KOF` (kniha odeslych faktur). Pokud ano, jedna se o Payments, jinak o Accounting. Pokud se jedna o `PaymentRecord`, `KOF` ci `KDF` urcuje typ recordu. 

`KxxRecordBuilder` dale vyfiltruje balances daneho dokumentu.`KxxRecordBuilder` pouziva pouze balances, co maji `ItemNumber` > 1000 && `ItemNumber` < 9000. Ostatni balances ignoruje.

Pokud `KxxDocument` odpovida typu payments, z kazdeho balance zaznamu v danem dokumentu je vytvoren 1 `PaymentRecord`.

Pokud `KxxDocument` odpovida typu accounting, jeho balances se sgrupuju podle `uint Paraghraph, uint Item, ulong Organization, ulong OrganizationUnit, AccountingRecordType RecordType`. Z kazde takove grupy balances je vytvoren 1 `AccountingRecord` tak, ze jsou castky jednotlivych balances secteny.



