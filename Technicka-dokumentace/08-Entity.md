* semanticky popis entit, uml diagramy vztahu mezi entitami
* co je app a data?
  
## Profile
Centralní entitou celé aplikace je `Profile`. `Profile`` reprezentuje správní celek, zapojený do projektu Cityvizor - např. obec, příspevkovou organizaci, kraj či městskou část.
**Entita profile obsahuje následující položky:**

* `id`
* `name`
* `popup_name`
* `email` - koho?
* `ico` - koho?
* `databox`
* `gps_x`
* `gps_y`
* `url`
* `status` - podílí se na rozhodnutí o tom, jestli a jak je profil zobrazován (další faktory, co se na tomto rozhodnutí podílí, jsou `section_id` a `parent` viz sekce "Profily obcí a příspěvkových organizací v této dokumentaci": TODO). Sloupec je enum, možné hodnoty jsou nadefinovány v kódu. Aktuálně jsou následující:
  * `visible` :
    * V seznamu profilů v administraci neodpovídá žádnému  popisku.
    * Profil je viditelný na `landing-page` (pokud má nastavené `sectionId`) případně na `profile-selection-page` příslušného rodičovského profilu (pokud má nastevený `parent`). Po rozkliknutí je uživatel přesměrován na `profile-detail-page` příslušného profilu.
  * `pending`"
    *  V seznamu profilů v administraci odpovídá popisku "připravovaný". 
    * Profil je viditelný na `landing-page` (pokud má nastavené `sectionId`) případně na `profile-selection-page` příslušného rodičovského profilu (pokud má nastevený `parent`), ale je zobrazen šedou barvou a po rozkliknutí se uživateli zobrazí pop-up informující, že "Data pro tento profil připravujeme.".
    *  `Profile-detail-page` příslušného profilu je ale dostupná, pokud na ní uživatel má odkaz. 
  * `hidden`
    * V seznamu profilů v administraci odpovídá popisku "skrytý".
    * Profil není viditelný ani na `landing-page` ani na `profile-selection-page` rodičovského profilu.
    *   `Profile-detail-page` profilu není uživatelům dostupná.
  * `preview`
    * ???
* `edesky`
* `mapasamospravy`
* `avatar_type`
* `token_code`
* `sum_mode`

**Entita profil obsahuje následující cizí klíče:**

* `type` - Odkazuje se do tabulky `ProfileType`, určuje typ profilu. Aktuálně profil může mít jeden z následujících typů:
  * `municipality` - profil kraje, obce či městské části
  * `pbo` - profil příspěvkové organizace
  * `external` - profil správního celku, který provozuje vlastní instanci Cityvizoru. Po rozkliknutí tohoto profilu bude uživatel přesměrován do příslušné instance.
* `parent` - odkazuje se do tabulky `Profiles`. Určuje nadřazený (rodičovský) profil tohoto profilu. Je povolena třípatrová hiearchie profilů. Profil typu municipalita (např. magistrát města), pod sebou může mít profily příspěvkových organizací a zároveň také profily jiných jiných municipalit (např. městských částí příslušného města). Každá mětská část pod sebou dále může mít profily příspěvkových organizací. Profil příspěvkové organizace pod sebou nemůže mít žádné další profily. Parent může nabývat hodnoty `null` - profil nemusí mít přiřazen žádný rodičovský profil.
![Cityvizor-parent-hiearchy](https://github.com/cityvizor/cityvizor/assets/54283724/a762fb6a-e91c-42c6-a4ec-0a191502e5da)

* `pbo_category_id` - odkazuje se do tabulky `pbo_categories`. Je validní pouze pro profily typu `pbo`. Pro ostatní profily by mělo být vždy nastaveno na `null`. Pole `pbo_category_id`  určuje kategorii, do které příspěvková organizace spadá (např. kultura, školství, sport...). Kategorie příspěvkové organizace slouží především k tomu, aby podle ní mohly být profily příspěvkových organizací filtrovány a umožňuje tedy uživateli snadněji najít profil, který ho zajímá, v případě, že pod danou municipalitu spadá velké množství příspěvkových organizací. Tabulka `pbo_categories` obsahuje pouze český a anglický název kategorie příspěvkové organizace. Anglický název aplikace aktuálně nevyužívá a je přítomný pouze v naději toho, že Cityvizor bude v budoucnu podporovat angličtinu. 
* `section_id` - odkazuje se do tabulky `sections`. Sekce združují profily, které budou zobrazeny na hlavní stránce aplikace (TODO: terminologie). Pouze tz profily, které mají nastavené `section_id` budou zobrazeny na halvní stránce a to v příslušné sekci. Každá sekce má jméno, které bude zobrazeno na hlavní stránce, a pořadí, ve kterém se má na hlavní stránce zobrazit.
