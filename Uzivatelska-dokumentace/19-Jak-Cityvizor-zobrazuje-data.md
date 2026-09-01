## 1. Druhové členění — rozpočtové položky

```mermaid
flowchart LR
  subgraph POLOZKA["ROZPOČTOVÁ POLOŽKA"]
  direction LR

  subgraph FINANCOVANI[" "]
    direction TB
    FIN["FINANCOVÁNÍ<br/><b>třída 8</b>"]
    FIN --> C81["<b>81</b> · Financování z tuzemska"]
    FIN --> C82["<b>82</b> · Financování ze zahraničí"]
    FIN --> C83["<b>83</b> · Ostatní pohyby na účtech<br/>pro financování"]
    FIN --> C84["<b>84</b> · Aktivní financování<br/>ze zvláštních účtů"]
    FIN --> C89["<b>89</b> · Opravné položky<br/>k peněžním operacím"]

    C81 --> X81["Příklady:<br/><b>8115</b> změna stavu prostředků na účtech<br/><b>8123</b> přijaté dlouhodobé půjčené prostředky<br/><b>8124</b> splátky dlouhodobých půjčených prostředků"]
    C82 --> X82["Příklady:<br/><b>8211</b> krátkodobé vydané dluhopisy<br/><b>8224</b> splátky dlouhodobých půjčených prostředků"]
    C83 --> X8300["<b>8300</b><br/>Pohyby na účtech pro financování<br/>nepatřící jinam"]
    C84 --> X8413["<b>8413</b><br/>Krátkodobé přijaté půjčené prostředky"]
    C89 --> X8901["<b>8901</b><br/>Operace na peněžních účtech bez charakteru<br/>příjmů a výdajů vládního sektoru"]
  end

  subgraph VYDAJE[" "]
    direction TB
    VYD["VÝDAJE<br/><b>třídy 5–6</b>"]
    VYD --> C5["<b>5</b> · Běžné výdaje"]
    VYD --> C6["<b>6</b> · Kapitálové výdaje"]

    C5 --> C51["<b>51</b> · Neinvestiční nákupy…<br/>→ <b>516</b> · Výdaje na nákup služeb"]
    C51 --> X5169["<b>5169</b><br/>Nákup ostatních služeb"]

    C6 --> C61["<b>61</b> · Investiční nákupy…<br/>→ <b>612</b> · Pořízení dlouhodobého hmotného majetku"]
    C61 --> X6121["<b>6121</b><br/>Stavby"]
  end

  subgraph PRIJMY[" "]
    direction TB
    PRI["PŘÍJMY<br/><b>třídy 1–4</b>"]
    PRI --> C1["<b>1</b> · Daňové příjmy"]
    PRI --> C2["<b>2</b> · Nedaňové příjmy"]
    PRI --> C3["<b>3</b> · Kapitálové příjmy"]
    PRI --> C4["<b>4</b> · Přijaté transfery"]

    C1 --> C11["<b>11</b> · Daně z příjmů…<br/>→ <b>111</b> · Daně z příjmů fyzických osob"]
    C11 --> X1111["<b>1111</b><br/>Daň z příjmů fyzických osob<br/>placená plátci"]

    C2 --> C21["<b>21</b> · Příjmy z vlastní činnosti…<br/>→ <b>211</b> · Příjmy z vlastní činnosti"]
    C21 --> X2111["<b>2111</b><br/>Příjmy z poskytování služeb a výrobků"]

    C3 --> C31["<b>31</b> · Příjmy z prodeje dlouhodobého majetku…<br/>→ <b>311</b> · Příjmy z prodeje dlouhodobého majetku"]
    C31 --> X3111["<b>3111</b><br/>Příjmy z prodeje pozemků"]

    C4 --> C41["<b>41</b> · Neinvestiční přijaté transfery<br/>→ <b>411</b> · Neinvestiční transfery od veřejných rozpočtů"]
    C41 --> X4111["<b>4111</b><br/>Neinvestiční přijaté transfery<br/>z všeobecné pokladní správy"]
  end

  PRIJMY ~~~ VYDAJE ~~~ FINANCOVANI
  end

  classDef root fill:#172554,stroke:#172554,color:#fff,stroke-width:2px;
  classDef income fill:#e7f3ff,stroke:#2878b5,color:#102a43;
  classDef expense fill:#fff0e8,stroke:#bd6335,color:#4b2411;
  classDef finance fill:#f2eafd,stroke:#7a4fa3,color:#2d1745;
  classDef example fill:#fff,stroke:#64748b,color:#172033;

  class PRI,C1,C2,C3,C4,C11,C21,C31,C41 income;
  class VYD,C5,C6,C51,C61 expense;
  class FIN,C81,C82,C83,C84,C89 finance;
  class X1111,X2111,X3111,X4111,X5169,X6121,X81,X82,X8300,X8413,X8901 example;
```

## 2. Odvětvové členění — rozpočtové paragrafy

Také paragraf se čte zleva: **skupina → oddíl → pododdíl → konkrétní
paragraf**. Níže jsou všechny hlavní skupiny, ale pouze reprezentativní nižší
větve — úplný číselník obsahuje stovky paragrafů.

```mermaid
flowchart LR
  subgraph PARAGRAFY["ROZPOČTOVÝ PARAGRAF"]
  direction LR

  subgraph SG6[" "]
    direction TB
    G6["<b>6</b> · Všeobecná veřejná<br/>správa a služby"]
    G6 --> O61["<b>61</b> · Státní moc, státní správa<br/>a územní samospráva"]
    O61 --> D617["<b>617</b> · Regionální a místní správa"]
    D617 --> X6171["<b>§ 6171</b> · Činnost místní správy"]
  end

  subgraph SG5[" "]
    direction TB
    G5["<b>5</b> · Bezpečnost státu<br/>a právní ochrana"]
    G5 --> O55["<b>55</b> · Požární ochrana a integrovaný záchranný systém"]
    O55 --> D551["<b>551</b> · Požární ochrana"]
    D551 --> X5512["<b>§ 5512</b> · Požární ochrana — dobrovolná část"]
  end

  subgraph SG4[" "]
    direction TB
    G4["<b>4</b> · Sociální věci<br/>a politika zaměstnanosti"]
    G4 --> O43["<b>43</b> · Sociální služby a společné činnosti"]
    O43 --> D435["<b>435</b> · Služby sociální péče"]
    D435 --> X4351["<b>§ 4351</b> · Osobní asistence, pečovatelská služba<br/>a podpora samostatného bydlení"]
  end

  subgraph SG3[" "]
    direction TB
    G3["<b>3</b> · Služby<br/>pro fyzické osoby"]
    G3 --> O31["<b>31/32</b> · Vzdělávání"]
    G3 --> O33["<b>33</b> · Kultura"]
    G3 --> O34["<b>34</b> · Sport a zájmová činnost"]
    G3 --> O36["<b>36</b> · Bydlení a komunální služby"]
    G3 --> O37["<b>37</b> · Ochrana životního prostředí"]

    O31 --> D311["<b>311</b> · Předškolní a základní vzdělávání"]
    D311 --> X3113["<b>§ 3113</b> · Základní školy"]
    O33 --> D331["<b>331</b> · Kultura"]
    D331 --> X3314["<b>§ 3314</b> · Činnosti knihovnické"]
    O34 --> D341["<b>341</b> · Sport"]
    D341 --> X3412["<b>§ 3412</b> · Sportovní zařízení ve vlastnictví obce"]
    O36 --> D361["<b>361</b> · Rozvoj bydlení a bytové hospodářství"]
    D361 --> X3612["<b>§ 3612</b> · Bytové hospodářství"]
    O37 --> D372["<b>372</b> · Nakládání s odpady"]
    D372 --> X3722["<b>§ 3722</b> · Sběr a svoz komunálních odpadů"]
  end

  subgraph SG2[" "]
    direction TB
    G2["<b>2</b> · Průmyslová a ostatní<br/>odvětví hospodářství"]
    G2 --> O22["<b>22</b> · Doprava"]
    G2 --> O23["<b>23</b> · Vodní hospodářství"]
    O22 --> D221["<b>221</b> · Pozemní komunikace"]
    D221 --> X2212["<b>§ 2212</b> · Silnice"]
    O23 --> D231["<b>231</b> · Pitná voda"]
    D231 --> X2310["<b>§ 2310</b> · Pitná voda"]
  end

  subgraph SG1[" "]
    direction TB
    G1["<b>1</b> · Zemědělství,<br/>lesní hospodářství a rybářství"]
    G1 --> O10["<b>10</b> · Zemědělství, lesní hospodářství a rybářství"]
    O10 --> D103["<b>103</b> · Lesní hospodářství"]
    D103 --> X1031["<b>§ 1031</b> · Pěstební činnost"]
  end

  SG1 ~~~ SG2 ~~~ SG3 ~~~ SG4 ~~~ SG5 ~~~ SG6
  end

  classDef root fill:#172554,stroke:#172554,color:#fff,stroke-width:2px;
  classDef group fill:#eaf7ed,stroke:#3f8b55,color:#173b23,stroke-width:2px;
  classDef division fill:#e7f3ff,stroke:#2878b5,color:#102a43;
  classDef subdivision fill:#fff7df,stroke:#bd8b22,color:#4b3507;
  classDef example fill:#fff,stroke:#64748b,color:#172033;

  class G1,G2,G3,G4,G5,G6 group;
  class O10,O22,O23,O31,O33,O34,O36,O37,O43,O55,O61 division;
  class D103,D221,D231,D311,D331,D341,D361,D372,D435,D551,D617 subdivision;
  class X1031,X2212,X2310,X3113,X3314,X3412,X3612,X3722,X4351,X5512,X6171 example;
```