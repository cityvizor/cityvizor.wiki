Cityvizor podporuje nasledujici typy importu dat:

* `cityvizor` - primarni zpusob importu dat do Cityvizoru, vstupem jsou .csv soubory, co obsahuji danou mnozinu sloupcu (tzv. cityvizor format) 
* `ginis` - soubory vyexportovane z ucetniho systemu Ginis ve formaty .kxx (veta 56g), importer nejprve provede konverzi z .kxx do `cityvizor` .csv formatu a pote provede standardni cityvizor import
* `internerstream` - TODO
*  `pbo_expected_plan`, `pbo_real_plan`  `pbo_aa_names`  - TODO

```mermaid
flowchart TB
  subgraph ODT[ODT modul]
    direction TB
    O1["GINIS"]
    O2["ODT modul"]
    O3["Cityvizor ZIP<br/>data / accounting / payments / events CSV"]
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
    K3["KXX parser<br/>→ Cityvizor accounting.csv + payments.csv"]
    K4["Ruční upload v administraci"]
    K1 --> K2 --> K3 --> K4
  end

  subgraph PBO[PBO]
    direction TB
    P1["PBO CSV<br/>očekávaný plán / reálný plán / názvy"]
    P2["Ruční upload v administraci"]
    P1 --> P2
  end

  O4 --> UPLOAD
  K4 --> UPLOAD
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
  class K1,K2,K3,K4,P1,P2 manual;
  class UPLOAD,DOWNLOAD,Q,W,CV,IS,PP process;
  class D1,D2,D3 database;
```

## Import pipeline

Import se sklada z nasledujicich kroku (viz nasledujici diagram):

1. uzivatel posle API request se soubory, ktere si preje importovat

2. API:

   * ulozi obdrzene soubory na disk na serveru
   * vytvori zaznam v databazi v tabulce `app.imports` , zaznam obsahuje cestu k adresari, kam byly soubory nahrany, format importu (`cityvizor`, `gninis`... ) a import status `pending`

3. schedulovany job (worker) v pravidelnych intervalech kontroluje tabulku `app.imports`. Pokud v ni najde zaznam se statusem `pending`, nacte prislusne soubory z disku (podle cesty v import zaznamu) a zahaji prislusny typ importu podle formatu ulozenem v import zaznamu, samotny import zpacuje data zpusobem, ktery je specificky typu importu a vysledek ulozi do databaze

   * jelikoz je import pipeline aktualne ve fazi prestavby, existuji dva separatni workeri

     * puvodni worker implementovani v javascriptu, ktery aktualne resi vsechny typy importu krome `ginis`
     * novy worker implementovany v ASP.NET, ktery aktualne resi pouze `ginis` importy

     workeri zpracovavaji pouze ty `pending` import zaznamy, co maji format, ktery dany worker podporuje.

   *  do budoucna je snaha presunout veskerou logiku importu do ASP.NET workera

![ImportComponents](https://github.com/cityvizor/cityvizor/assets/54283724/6011ef20-5fdf-4e32-af91-3f7071d0eff4)

## Cityvizor import

* TODO
* ocekava soubory
  * `/^.*accounting.*\.csv/` - ucetni zaznamy
    * obsahuje zaznamy typu
      * `POK` - ty se na cityvizoru zobrazuji jako "skutecnost"
      * `ROZ` - ty se na cityvizory zobrazuji jako "rozpocet"
  * `/^.*payments.*\.csv/` - faktury
  * `/^.*data.*\.csv/` - obsahuje jak accounting tak payments zaznamy
  * `/^.*events.*\.csv/` - ciselnik akci

## Ginis import a .kxx format

* ASP.NET worker najde v databazi v `app.imports` tabulce zaznam se statusem `pending` a formatem `ginis`. Ocekava, ze field `importDir` tohoto zaznamu bude nastaven na cestu k souboru `import_metadata.json`, ktery se nachazi v import adresari. Ocekava, ze metadata soubor ma nasledujici strukturu:

  ```json
  {
  	"Format": "kxx",
  	"ImportId": 42,
  	"AccoutingFileName": "/path/ucto.kxx",
  	"BudgetFileName" : "/path/rozp.kxx"
  }
  ```

* worker nacte soubory urcene cestami v metadatech, provede parsovani .kxx (viz. dale), tim ziska seznam `AccountingRecords` a seznam `PaymentRecords` (slitim zaznamu z obou souboru). Ty ulozi na disk do souboru `/path/accounting.csv.` a `/path/payments.csv`. Nastavi format prislusne import entity v db na `cityvizor` a `importDir` teto entity na `/path/`, aby byla dalsi faze importu zpacoavana puvodnim .js parserem.

  * pozdeji, az bude i `cityvizor` faze importu zpracovavana novym ASP.NET workerem, woker na konci `ginis` importu vytvori novy metadata file s informacemi pro `cityvizor`  fazi importu a nastavi `importDir` na cestu k tomuto souboru

    ```json
    {
    	"Format": "kxx",
    	"ImportId": 42,
    	"AccoutingFileName": "/path/accounting.csv",
    	"PaymentsFileName": "/path/payments.csv"
    }
    ```

### Parsovani .kxx

* parsovani .kxx formatu ma na starost `Converter` projekt `Cityvizor.Importer.sln` 
* parsovani probiha ve dvou fazich
  * nejprve `KxxParser` naparsuje jedtotlive radky .kxx souboru a sestavi z nich seznam `KxxDocument` objektu (radky prislusne danemu "dokumentu" jsou urceny podle `DocumentId`)
  * nasledne `KxxRecordBuilder` zpracuje `KxxDocument`s a vytvori na jejich zaklade seznam `AccountingRecord`s a seznam `PaymentRecords` - tyto objekty uz maji format odpovidajici strukture `accounting.csv` a `payments.csv` souboru, ktere ocekava `citivizor` import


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





