---
icon: custom/vc-numeric-12-box
title: Cvičení 12
---

# Mobilní aplikace s geolokalizovanou AR

## Doporučená literatura

- Mužík, F. a Běloch, L. (2026): Using a Visual Positioning System for a Geolocated Visualization of an Archaeological Site in Augmented Reality. ISPRS International Journal of Geo-Information, 15(5), 219. <https://doi.org/10.3390/ijgi15050219>

- Jorová, E. (2025): [Vizualizace zaniklé vsi Zadní Jetřichovice na Děčínsku s podporou prostředků rozšířené reality](http://hdl.handle.net/10467/124819). ČVUT v Praze.

- Havrdová, R. (2025): [Vizualizace zaniklé obce Sklenářovice pomocí rozšířené reality](http://hdl.handle.net/10467/124803). ČVUT v Praze.

- Dufek, J. (2026): [Virtuální vizualizace movitých kulturních památek pomocí moderních technologií v Mariánské Týnici](https://hdl.handle.net/10467/183751). ČVUT v Praze.

- Immesal SDK Documentation: <https://developers.immersal.com/docs/immersal-sdk/>


**VPS** (*Visual Positioning System*) určuje polohu a&nbsp;natočení telefonu porovnáním obrazu z&nbsp;kamery s&nbsp;předem pořízenou **mapou prostoru** (mračnem bodů). Přesnost je v&nbsp;řádu centimetrů a&nbsp;funguje i&nbsp;uvnitř. Použijeme **Immersal**, který nabízí bezplatnou licenci pro vývojáře, mobilní aplikaci pro mapování a&nbsp;SDK pro Unity.

``` Použitá verze: Unity 6000.4.0f1, Immersal SDK 2.5.0, AR Foundation 6.4 ```

## Co bude potřeba?

- telefon s&nbsp;ARCore (Android) nebo ARKit (iPhone) – na mapování i&nbsp;na test aplikace
- **Git** nainstalovaný v&nbsp;počítači (<https://git-scm.com/>) – Unity přes něj stahuje balíček SDK; bez Gitu lze SDK nainstalovat i&nbsp;ze zipu (viz krok 2)
- projekt z&nbsp;minulého cvičení nebo nový projekt ze šablony **AR Mobile**

!!! warning "&nbsp;<span>Licence Immersal Free</span>"
    Bezplatná licence je určená pro nekomerční vývoj menších prostor: mapa může mít nejvýše **100 snímků** a&nbsp;aplikace musí po celou dobu zobrazovat **logo Immersal** (v&nbsp;ukázkových scénách je). Pro komerční použití je potřeba placená licence Pro nebo Enterprise.

# Část 1 – Mapa prostoru

### 1) Účet a&nbsp;mapování

- registrace zdarma na **Immersal Developer Portal**: <https://developers.immersal.com/>
- do telefonu nainstalujeme aplikaci **Immersal Mapper** (Google Play / App Store) a&nbsp;přihlásíme se stejným účtem (server **International Server**)
- žlutým tlačítkem vytvoříme novou mapu; režim **Manual Mode** (snímky pořizujeme sami) nebo **Realtime Mode** (snímky se pořizují automaticky při pohybu)
- po dokončení mapu pojmenujeme (jen písmena a&nbsp;číslice, bez mezer), uložíme (**Save**) a&nbsp;nahrajeme na server (**upload**); po zpracování se objeví na portálu i&nbsp;v&nbsp;záložce **In Cloud**
- v&nbsp;aplikaci otevřeme mapu a&nbsp;tlačítkem **Localize** ověříme, že se v&nbsp;ní telefon dokáže najít
- na portálu si poznamenáme **číslo mapy** (map ID)

!!! tip "&nbsp;<span>Jak dobře zmapovat prostor</span>"
    - mapujeme místo s&nbsp;**texturou a&nbsp;detaily** (nástěnky, dveře, nábytek, cihlová zeď); bílé stěny, sklo, zrcadla a&nbsp;lesklé podlahy se mapují špatně
    - vybíráme prostor, který se **nemění** – pohybující se lidé, auta nebo přestavovaný nábytek lokalizaci zhoršují
    - telefon držíme v&nbsp;různých výškách a&nbsp;snímáme z&nbsp;**více míst a&nbsp;směrů**, sousední snímky se musí výrazně překrývat; neotáčíme se jen na místě
    - mapujeme za podobného **osvětlení**, ve kterém bude aplikace používána (den/noc, rozsvíceno)
    - s&nbsp;limitem 100 snímků zmapujeme menší prostor, např. vstupní halu, chodbu nebo nádvoří

<figure markdown>
![](../assets/cviceni12/krok1.png){ width="400" }
    <figcaption>Mapování v&nbsp;aplikaci Immersal Mapper</figcaption>
</figure>

# Část 2 – Projekt v&nbsp;Unity

### 2) Instalace Immersal SDK

- *Window > Package Manager* → **+** → *Add package from git URL* → `https://github.com/immersal/imdk-unity.git` → *Add*

!!! tip "&nbsp;<span>Instalace bez Gitu – ze zipu</span>"
    Pokud v&nbsp;počítači není Git, Unity balíček z&nbsp;adresy nestáhne. SDK pak nainstalujeme ze staženého zipu:

    - na stránce <https://github.com/immersal/imdk-unity> klikneme na **Code** → **Download ZIP**
    - zip rozbalíme do složky, kde zůstane natrvalo – nejlépe přímo do složky projektu (vedle složky `Assets`)
    - *Window > Package Manager* → **+** → *Add package from disk* (v&nbsp;některých verzích Unity *Install package from disk*) → v&nbsp;rozbalené složce `imdk-unity-main` vybereme soubor `package.json` → *Otevřít*
    - dál pokračujeme stejně jako při instalaci z&nbsp;Gitu

    Unity si balíček nezkopíruje, jen si zapamatuje cestu k&nbsp;rozbalené složce. Složku proto po instalaci nepřesouváme ani nemažeme – projekt by balíček přestal najít.

- pokud Unity upozorní na nový Input System, potvrdíme a&nbsp;necháme editor restartovat
- *File > Build Profiles* → **Android** → *Switch Platform* (pokud už není přepnuto)
- *Immersal SDK > Project Validation* → **Fix all**; poskytovatele AR (*Google ARCore* v&nbsp;*XR Plug-in Management*) Unity nedovolí zapnout automaticky, zaškrtneme ho ručně

!!! warning "&nbsp;<span>Aplikace se po sestavení nespustí</span>"
    Pokud Unity po **Build and Run** hlásí `No activity in the manifest with action MAIN and category LAUNCHER`, aplikace se do telefonu nainstalovala, ale nedá se spustit. Příčinou je vlastní manifest `Assets/Plugins/Android/AndroidManifest.xml` (např. ze staršího projektu nebo SDK), který odkazuje na aktivitu `UnityPlayerActivity`. Unity 6 ale aplikaci ve výchozím nastavení spouští přes **GameActivity**.

    Předejdeme tomu tak, že **před prvním sestavením** zkontrolujeme složku `Assets/Plugins/Android`:

    - pokud v&nbsp;ní `AndroidManifest.xml` je a&nbsp;nic jsme do něj sami nepřidávali, soubor smažeme – Unity si vytvoří vlastní manifest se správnou aktivitou a&nbsp;oprávnění k&nbsp;internetu pro Immersal doplní samo,
    - nebo v&nbsp;*Edit > Project Settings > Player* → *Other Settings* → **Application Entry Point** zaškrtneme **Activity** a&nbsp;odškrtneme **GameActivity**.


### 3) Ukázková scéna a&nbsp;stažení mapy

- *Window > Package Manager* → **Immersal SDK** → záložka *Samples* → **Core Samples** → *Import* (případně *Import TMP Essentials*)
- otevřeme scénu `SimpleSample` z `Assets/Samples/Immersal SDK/2.5.0/Core Samples/Scenes/` a&nbsp;uložíme ji pod novým názvem *File > Save As* do `Assets/Scenes/VPS` – ukázky po aktualizaci SDK přepisovat nechceme
- přihlášení k&nbsp;účtu: *Immersal SDK > Login* → e-mail a&nbsp;heslo z&nbsp;portálu → **Login**; vývojářský token se doplní do objektu **ImmersalSDK** ve scéně
- v&nbsp;*Hierarchy* vybereme **XR Space → XR Map**; v&nbsp;Inspectoru v&nbsp;části **Download from cloud** zadáme číslo mapy, zaškrtneme **Mapfile** a&nbsp;**Visualization** a&nbsp;klikneme na **Download**
- po stažení **Select visualization** → vybereme vizualizaci mračna bodů a&nbsp;nastavíme *Render Mode* na **Editor And Runtime** (body uvidíme i&nbsp;v&nbsp;telefonu – vhodné pro ladění)

| Objekt ve scéně | Úloha |
|---|---|
| **ImmersalSDK** | nastavení SDK a&nbsp;token; potomci *Localizer*, *ImmersalSession*, *TrackingAnalyzer* … řídí lokalizaci |
| **XR Origin**, **AR Session** | AR Foundation – sledování pohybu telefonu (jako v&nbsp;minulém cvičení) |
| **XR Space** | prostor mapy; po lokalizaci ho SDK posune a&nbsp;natočí tak, aby mapa seděla na skutečný prostor |
| **XR Map** | konkrétní mapa (soubor mapy, vizualizace mračna bodů) |

<figure markdown>
![](../assets/cviceni12/krok3.png){ width="800" }
    <figcaption>Stažená mapa – mračno bodů v&nbsp;Unity</figcaption>
</figure>

# Část 3 – Obsah v&nbsp;prostoru

### 4) Umístění obsahu

- pod **XR Space** vytvoříme prázdný objekt `Content` – všechny virtuální objekty budou jeho potomky
- objekty umísťujeme podle mračna bodů: např. 3D šipku nad dveře, panel s&nbsp;textem (*GameObject > 3D GameObject > TextMesh Pro - Text*) na zeď, model kostela z&nbsp;minulého cvičení na stůl
- objekty **nesmí být označené jako Static** (zaškrtávátko vpravo nahoře v&nbsp;Inspectoru) – SDK s&nbsp;nimi po lokalizaci pohybuje
- scénu přidáme do *Build Profiles → Scene List*, sestavíme (**Build and Run**) a&nbsp;vyzkoušíme na místě: po chvíli rozhlížení se mračno bodů „přichytí“ ke skutečnému prostoru a&nbsp;objekty se objeví na svých místech

!!! tip "&nbsp;<span>Ladění polohy objektů</span>"
    Mračno bodů je řídké, proto polohu objektů nejlépe doladíme na místě: v&nbsp;telefonu porovnáme, kde objekt je a&nbsp;kde by měl být, a&nbsp;v&nbsp;Unity ho posuneme. Osy mapy odpovídají prostoru v&nbsp;okamžiku mapování (osa Y je svislá).

### 5) Stav lokalizace

Uživatel by měl vědět, co aplikace dělá. Komponenta **Localizer** (objekt *ImmersalSDK → Localizer*) vyvolává **události**, na které můžeme v&nbsp;Inspectoru napojit vlastní funkce – stejně jako u&nbsp;tlačítek *On Click*:

| Událost | Kdy nastane |
|---|---|
| **On First Successful Localization** | první úspěšná lokalizace od spuštění |
| **On Successful Localizations** | po každé úspěšné lokalizaci |
| **On Failed Localizations** | když se lokalizace nepodaří |

Nám stačí první z&nbsp;nich: dokud poloha není nalezená, zobrazíme výzvu k&nbsp;rozhlížení, potom oznámíme, že je poloha nalezená.

- na Canvas přidáme text *Text - TextMeshPro* (horní okraj obrazovky)
- vytvoříme prázdný objekt `Aplikace`, přidáme mu skript `Lokalizace` a&nbsp;do pole *Text* přetáhneme text z&nbsp;Canvasu
- v&nbsp;Localizeru v&nbsp;události **On First Successful Localization** klikneme na **+**, do pole objektu přetáhneme `Aplikace` a&nbsp;vybereme funkci `Lokalizace → PolohaNalezena()`

Nový skript vytvoříme v&nbsp;okně *Project* (*Create > Scripting > MonoBehaviour Script*), pojmenujeme ho `Lokalizace` a&nbsp;celý obsah nahradíme tímto kódem:

=== "Lokalizace.cs"

    ``` csharp
    using TMPro;
    using UnityEngine;

    // Zobrazí na obrazovce, jestli už aplikace našla svou polohu v mapě.
    public class Lokalizace : MonoBehaviour
    {
        [SerializeField] TMP_Text text;   // text na Canvasu

        // Start se zavolá jednou na začátku scény
        void Start()
        {
            text.text = "Hledám polohu… Pomalu se rozhlížejte po zmapovaném prostoru.";
        }

        // Localizer → On First Successful Localization
        public void PolohaNalezena()
        {
            text.text = "Poloha nalezena";
        }
    }
    ```

??? note "&nbsp;<span style="color:#448aff">Stav kódu po dokončení kroku 5) Stav lokalizace</span>"

    === "Lokalizace.cs"

        ``` csharp
        using TMPro;
        using UnityEngine;

        // Zobrazí na obrazovce, jestli už aplikace našla svou polohu v mapě.
        public class Lokalizace : MonoBehaviour
        {
            [SerializeField] TMP_Text text;   // text na Canvasu

            // Start se zavolá jednou na začátku scény
            void Start()
            {
                text.text = "Hledám polohu… Pomalu se rozhlížejte po zmapovaném prostoru.";
            }

            // Localizer → On First Successful Localization
            public void PolohaNalezena()
            {
                text.text = "Poloha nalezena";
            }
        }
        ```


### 6) Obsah až po lokalizaci

Před první lokalizací aplikace neví, kde v&nbsp;mapě je, a&nbsp;obsah by se zobrazil na nesprávném místě. Proto ho na začátku skryjeme a&nbsp;zobrazíme ho až po nalezení polohy. Stačí rozšířit skript `Lokalizace` – napojení na Localizer zůstává stejné.

- do skriptu přidáme pole `obsah` a&nbsp;upravíme funkce `Start` a&nbsp;`PolohaNalezena` (viz níže)
- na objektu `Aplikace` přetáhneme do nového pole *Obsah* objekt `Content`
- po nalezení polohy text zmizí a&nbsp;objekty z&nbsp;`Content` se objeví na svých místech

Upravený skript – nové řádky jsou zvýrazněné:

=== "Lokalizace.cs"

    ``` csharp hl_lines="9 15 21-22"
    using TMPro;
    using UnityEngine;

    // Zobrazí na obrazovce, jestli už aplikace našla svou polohu v mapě,
    // a obsah AR ukáže až po nalezení polohy.
    public class Lokalizace : MonoBehaviour
    {
        [SerializeField] TMP_Text text;      // text na Canvasu
        [SerializeField] GameObject obsah;   // objekt Content pod XR Space

        // Start se zavolá jednou na začátku scény
        void Start()
        {
            text.text = "Hledám polohu… Pomalu se rozhlížejte po zmapovaném prostoru.";
            obsah.SetActive(false);   // dokud neznáme polohu, obsah by byl na špatném místě
        }

        // Localizer → On First Successful Localization
        public void PolohaNalezena()
        {
            text.gameObject.SetActive(false);   // text už není potřeba
            obsah.SetActive(true);              // obsah se zobrazí na správném místě
        }
    }
    ```

??? note "&nbsp;<span style="color:#448aff">Stav kódu po dokončení kroku 6) Obsah až po lokalizaci</span>"

    === "Lokalizace.cs"

        ``` csharp
        using TMPro;
        using UnityEngine;

        // Zobrazí na obrazovce, jestli už aplikace našla svou polohu v mapě,
        // a obsah AR ukáže až po nalezení polohy.
        public class Lokalizace : MonoBehaviour
        {
            [SerializeField] TMP_Text text;      // text na Canvasu
            [SerializeField] GameObject obsah;   // objekt Content pod XR Space

            // Start se zavolá jednou na začátku scény
            void Start()
            {
                text.text = "Hledám polohu… Pomalu se rozhlížejte po zmapovaném prostoru.";
                obsah.SetActive(false);   // dokud neznáme polohu, obsah by byl na špatném místě
            }

            // Localizer → On First Successful Localization
            public void PolohaNalezena()
            {
                text.gameObject.SetActive(false);   // text už není potřeba
                obsah.SetActive(true);              // obsah se zobrazí na správném místě
            }
        }
        ```


### 7) Zastavení lokalizace a&nbsp;mračno bodů

Localizer telefon lokalizuje stále dokola a&nbsp;po každé lokalizaci může obsah mírně posunout. Po několika úspěšných lokalizacích je poloha dost přesná, proto lokalizaci zastavíme. Obsah pak zůstane na místě a&nbsp;je umístěn stabilně díky sledování pohybu telefonu (AR Foundation).

- do skriptu `Lokalizace` přidáme pole `pocetLokalizaci`, počítadlo `uspesne` a&nbsp;funkci `UspesnaLokalizace` (viz níže); funkce `PauseSession()` lokalizaci pozastaví
- v&nbsp;Localizeru v&nbsp;události **On Successful Localizations** klikneme na **+**, přetáhneme objekt `Aplikace` a&nbsp;vybereme `Lokalizace → UspesnaLokalizace()` (v&nbsp;nabídce v&nbsp;části *Static Parameters*)

Upravený skript – nové řádky jsou zvýrazněné:

=== "Lokalizace.cs"

    ``` csharp hl_lines="1 11 13 29-35"
    using Immersal;
    using TMPro;
    using UnityEngine;

    // Zobrazí na obrazovce, jestli už aplikace našla svou polohu v mapě,
    // obsah AR ukáže až po nalezení polohy a po několika lokalizacích lokalizaci zastaví.
    public class Lokalizace : MonoBehaviour
    {
        [SerializeField] TMP_Text text;              // text na Canvasu
        [SerializeField] GameObject obsah;           // objekt Content pod XR Space
        [SerializeField] int pocetLokalizaci = 3;    // po kolika úspěšných lokalizacích se lokalizace zastaví

        int uspesne;   // počet dosavadních úspěšných lokalizací

        // Start se zavolá jednou na začátku scény
        void Start()
        {
            text.text = "Hledám polohu… Pomalu se rozhlížejte po zmapovaném prostoru.";
            obsah.SetActive(false);   // dokud neznáme polohu, obsah by byl na špatném místě
        }

        // Localizer → On First Successful Localization
        public void PolohaNalezena()
        {
            text.gameObject.SetActive(false);   // text už není potřeba
            obsah.SetActive(true);              // obsah se zobrazí na správném místě
        }

        // Localizer → On Successful Localizations
        public void UspesnaLokalizace()
        {
            uspesne++;
            if (uspesne == pocetLokalizaci)
                ImmersalSDK.Instance.Session.PauseSession();   // lokalizace se zastaví, obsah se už nebude posouvat
        }
    }
    ```

Mračno bodů se hodí při ladění, ale v&nbsp;hotové aplikaci překáží. Přidáme tlačítko, které ho zobrazí a&nbsp;skryje – funkci doplníme do stejného skriptu `Lokalizace`.

- vizualizace mračna bodů musí mít *Render Mode* **Editor And Runtime** (krok 3), jinak se v&nbsp;telefonu nezobrazí vůbec
- do skriptu přidáme pole `mracno` a&nbsp;funkci `PrepnoutMracno` (viz níže)
- na objektu `Aplikace` přetáhneme do nového pole *Mracno* objekt vizualizace mračna bodů (najdeme ho tlačítkem **Select visualization** u&nbsp;*XR Map*)
- na Canvas přidáme tlačítko **Mračno bodů** (*GameObject > UI (Canvas) > Button - TextMeshPro*) a&nbsp;nastavíme mu *On Click* → objekt `Aplikace` → `Lokalizace → PrepnoutMracno()`

Upravený skript – nové řádky jsou zvýrazněné:

=== "Lokalizace.cs"

    ``` csharp hl_lines="12 39-43"
    using Immersal;
    using TMPro;
    using UnityEngine;

    // Zobrazí na obrazovce, jestli už aplikace našla svou polohu v mapě,
    // obsah AR ukáže až po nalezení polohy a po několika lokalizacích lokalizaci zastaví.
    // Tlačítkem lze zobrazit a skrýt mračno bodů.
    public class Lokalizace : MonoBehaviour
    {
        [SerializeField] TMP_Text text;              // text na Canvasu
        [SerializeField] GameObject obsah;           // objekt Content pod XR Space
        [SerializeField] GameObject mracno;          // objekt vizualizace mračna bodů pod XR Map
        [SerializeField] int pocetLokalizaci = 3;    // po kolika úspěšných lokalizacích se lokalizace zastaví

        int uspesne;   // počet dosavadních úspěšných lokalizací

        // Start se zavolá jednou na začátku scény
        void Start()
        {
            text.text = "Hledám polohu… Pomalu se rozhlížejte po zmapovaném prostoru.";
            obsah.SetActive(false);   // dokud neznáme polohu, obsah by byl na špatném místě
        }

        // Localizer → On First Successful Localization
        public void PolohaNalezena()
        {
            text.gameObject.SetActive(false);   // text už není potřeba
            obsah.SetActive(true);              // obsah se zobrazí na správném místě
        }

        // Localizer → On Successful Localizations
        public void UspesnaLokalizace()
        {
            uspesne++;
            if (uspesne == pocetLokalizaci)
                ImmersalSDK.Instance.Session.PauseSession();   // lokalizace se zastaví, obsah se už nebude posouvat
        }

        // tlačítko Mračno bodů → On Click
        public void PrepnoutMracno()
        {
            mracno.SetActive(!mracno.activeSelf);   // skryté mračno zobrazí, zobrazené skryje
        }
    }
    ```

??? note "&nbsp;<span style="color:#448aff">Stav kódu po dokončení kroku 7) Zastavení lokalizace a&nbsp;mračno bodů</span>"

    === "Lokalizace.cs"

        ``` csharp
        using Immersal;
        using TMPro;
        using UnityEngine;

        // Zobrazí na obrazovce, jestli už aplikace našla svou polohu v mapě,
        // obsah AR ukáže až po nalezení polohy a po několika lokalizacích lokalizaci zastaví.
        // Tlačítkem lze zobrazit a skrýt mračno bodů.
        public class Lokalizace : MonoBehaviour
        {
            [SerializeField] TMP_Text text;              // text na Canvasu
            [SerializeField] GameObject obsah;           // objekt Content pod XR Space
            [SerializeField] GameObject mracno;          // objekt vizualizace mračna bodů pod XR Map
            [SerializeField] int pocetLokalizaci = 3;    // po kolika úspěšných lokalizacích se lokalizace zastaví

            int uspesne;   // počet dosavadních úspěšných lokalizací

            // Start se zavolá jednou na začátku scény
            void Start()
            {
                text.text = "Hledám polohu… Pomalu se rozhlížejte po zmapovaném prostoru.";
                obsah.SetActive(false);   // dokud neznáme polohu, obsah by byl na špatném místě
            }

            // Localizer → On First Successful Localization
            public void PolohaNalezena()
            {
                text.gameObject.SetActive(false);   // text už není potřeba
                obsah.SetActive(true);              // obsah se zobrazí na správném místě
            }

            // Localizer → On Successful Localizations
            public void UspesnaLokalizace()
            {
                uspesne++;
                if (uspesne == pocetLokalizaci)
                    ImmersalSDK.Instance.Session.PauseSession();   // lokalizace se zastaví, obsah se už nebude posouvat
            }

            // tlačítko Mračno bodů → On Click
            public void PrepnoutMracno()
            {
                mracno.SetActive(!mracno.activeSelf);   // skryté mračno zobrazí, zobrazené skryje
            }
        }
        ```

???+ note "&nbsp;<span style="color:#448aff">Užitečné odkazy</span>"
    - Immersal – dokumentace: <https://developers.immersal.com/docs/>
    - Immersal SDK pro Unity (GitHub): <https://github.com/immersal/imdk-unity>
    - Immersal Mapper 2.0: <https://developers.immersal.com/docs/mapsmapping/howtomap/mapper-2.0/>
    - Licence Immersal: <https://developers.immersal.com/docs/immersal-sdk/pricing/>
