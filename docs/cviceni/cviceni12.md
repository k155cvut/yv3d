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



V&nbsp;minulém cvičení byl obsah AR na stole nebo na značce. Pokud chceme virtuální objekty umístit **na konkrétní místo v&nbsp;prostoru** – informační panel u&nbsp;dveří, rekonstrukci zaniklé stavby na jejím původním místě, navigační šipky na chodbě – potřebujeme vědět, kde přesně telefon je. GPS je pro to nepřesná (metry až desítky metrů) a&nbsp;uvnitř budov nefunguje.

**VPS** (*Visual Positioning System*) určuje polohu a&nbsp;natočení telefonu porovnáním obrazu z&nbsp;kamery s&nbsp;předem pořízenou **mapou prostoru** (mračnem bodů). Přesnost je v&nbsp;řádu centimetrů a&nbsp;funguje i&nbsp;uvnitř. Použijeme **Immersal**, který nabízí bezplatnou licenci pro vývojáře, mobilní aplikaci pro mapování a&nbsp;SDK pro Unity.

``` Použitá verze: Unity 6000.4.0f1, Immersal SDK 2.5.0, AR Foundation 6.4 ```

| Část | Obsah | Orientační čas |
|---|---|---|
| Mapování | účet, aplikace Immersal Mapper, vytvoření mapy | 30 min |
| Projekt v&nbsp;Unity | SDK, ukázková scéna, stažení mapy | 35 min |
| Obsah | umístění objektů, stav lokalizace, informační body | 60 min |
| Test v&nbsp;terénu | sestavení a&nbsp;vyzkoušení na místě | 20 min |

## Co bude potřeba?

- telefon s&nbsp;ARCore (Android) nebo ARKit (iPhone) – na mapování i&nbsp;na test aplikace
- **Git** nainstalovaný v&nbsp;počítači (<https://git-scm.com/>) – Unity přes něj stahuje balíček SDK
- projekt z&nbsp;minulého cvičení nebo nový projekt ze šablony **AR Mobile**

[skripty po krocích](../assets/cviceni12/skripty_cviceni12.zip){ .md-button .md-button--primary }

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
- pokud Unity upozorní na nový Input System, potvrdíme a&nbsp;necháme editor restartovat
- *File > Build Profiles* → **Android** → *Switch Platform* (pokud už není přepnuto)
- *Immersal SDK > Project Validation* → **Fix all**; poskytovatele AR (*Google ARCore* v&nbsp;*XR Plug-in Management*) Unity nedovolí zapnout automaticky, zaškrtneme ho ručně

!!! note "&nbsp;<span>Kompatibilita</span>"
    Immersal SDK 2.5.0 uvádí podporu Unity 6 (testováno s&nbsp;6.3 LTS) a&nbsp;AR Foundation 5.1 a&nbsp;novější. S&nbsp;verzí 6000.4 by mělo fungovat stejně; případná varování vyřeší *Project Validation*.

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
| **On Successful Localizations** (`int[]`) | po každé úspěšné lokalizaci, předává čísla map |
| **On Failed Localizations** | když se lokalizace nepodaří v&nbsp;žádné mapě |

- na Canvas přidáme text *Text - TextMeshPro* (horní okraj obrazovky)
- skript `StavLokalizace` dáme na nový prázdný objekt `Aplikace` a&nbsp;přiřadíme mu text
- v&nbsp;Localizeru napojíme události: **+** → objekt `Aplikace` → funkce `StavLokalizace.PrvniLokalizace`, `UspesnaLokalizace` (v&nbsp;části *Dynamic int[]*) a `NeuspesnaLokalizace`

``` csharp
using TMPro;
using UnityEngine;

// Zobrazuje stav lokalizace Immersal VPS na obrazovce.
// Metody se volají z událostí komponenty Localizer (objekt ImmersalSDK → Localizer),
// propojení se nastaví v Inspectoru.
public class StavLokalizace : MonoBehaviour
{
    [SerializeField] TMP_Text text;

    int uspesne, neuspesne;
    float casStartu;
    bool nalezeno;

    void Start()
    {
        casStartu = Time.time;
        Zobrazit("Hledám polohu… Pomalu se rozhlížejte po zmapovaném prostoru.");
    }

    // Localizer → On First Successful Localization
    public void PrvniLokalizace()
    {
        nalezeno = true;
        Zobrazit($"Poloha nalezena za {Time.time - casStartu:F0} s");
    }

    // Localizer → On Successful Localizations (Dynamic int[] = čísla map)
    public void UspesnaLokalizace(int[] mapy)
    {
        uspesne++;
        Zobrazit($"Lokalizováno v mapě {string.Join(", ", mapy)} · úspěšně {uspesne}×, neúspěšně {neuspesne}×");
    }

    // Localizer → On Failed Localizations
    public void NeuspesnaLokalizace()
    {
        neuspesne++;
        if (!nalezeno)
            Zobrazit($"Hledám polohu… (pokus {neuspesne})");
    }

    void Zobrazit(string zprava)
    {
        if (text != null) text.text = zprava;
        Debug.Log(zprava);
    }
}
```

??? note "&nbsp;<span style="color:#448aff">Stav kódu po dokončení kroku 5) Stav lokalizace</span>"

    === "StavLokalizace.cs"

        ``` csharp
        using TMPro;
        using UnityEngine;

        // Zobrazuje stav lokalizace Immersal VPS na obrazovce.
        // Metody se volají z událostí komponenty Localizer (objekt ImmersalSDK → Localizer),
        // propojení se nastaví v Inspectoru.
        public class StavLokalizace : MonoBehaviour
        {
            [SerializeField] TMP_Text text;

            int uspesne, neuspesne;
            float casStartu;
            bool nalezeno;

            void Start()
            {
                casStartu = Time.time;
                Zobrazit("Hledám polohu… Pomalu se rozhlížejte po zmapovaném prostoru.");
            }

            // Localizer → On First Successful Localization
            public void PrvniLokalizace()
            {
                nalezeno = true;
                Zobrazit($"Poloha nalezena za {Time.time - casStartu:F0} s");
            }

            // Localizer → On Successful Localizations (Dynamic int[] = čísla map)
            public void UspesnaLokalizace(int[] mapy)
            {
                uspesne++;
                Zobrazit($"Lokalizováno v mapě {string.Join(", ", mapy)} · úspěšně {uspesne}×, neúspěšně {neuspesne}×");
            }

            // Localizer → On Failed Localizations
            public void NeuspesnaLokalizace()
            {
                neuspesne++;
                if (!nalezeno)
                    Zobrazit($"Hledám polohu… (pokus {neuspesne})");
            }

            void Zobrazit(string zprava)
            {
                if (text != null) text.text = zprava;
                Debug.Log(zprava);
            }
        }
        ```


### 6) Obsah až po lokalizaci

Před první lokalizací neví aplikace, kde v&nbsp;mapě je, a&nbsp;obsah by se zobrazil na nesprávném místě. Skryjeme ho a&nbsp;po úspěšné lokalizaci ho plynule zobrazíme.

- skript `ZobrazitPoLokalizaci` přidáme na objekt `Aplikace`, do pole *Obsah* přiřadíme `Content`
- v&nbsp;Localizeru do **On First Successful Localization** přidáme funkci `ZobrazitPoLokalizaci.Zobrazit`
- korutina (`IEnumerator` + `yield return null`) rozloží animaci do více snímků

``` csharp
using System.Collections;
using UnityEngine;

// Obsah AR (objekt Content pod XR Space) se zobrazí až po první úspěšné lokalizaci –
// do té doby by byl na špatném místě. Objekty se plynule „vynoří“ (zvětší z nuly).
public class ZobrazitPoLokalizaci : MonoBehaviour
{
    [SerializeField] GameObject obsah;          // objekt Content
    [SerializeField] float dobaAnimace = 1f;    // v sekundách

    void Start()
    {
        obsah.SetActive(false);
    }

    // Localizer → On First Successful Localization
    public void Zobrazit()
    {
        if (obsah.activeSelf) return;
        obsah.SetActive(true);
        StartCoroutine(Vynoreni());
    }

    IEnumerator Vynoreni()
    {
        // každý přímý potomek se zvětšuje kolem vlastního středu
        Transform[] objekty = new Transform[obsah.transform.childCount];
        Vector3[] meritka = new Vector3[objekty.Length];
        for (int i = 0; i < objekty.Length; i++)
        {
            objekty[i] = obsah.transform.GetChild(i);
            meritka[i] = objekty[i].localScale;
        }

        for (float t = 0f; t < dobaAnimace; t += Time.deltaTime)
        {
            float k = Mathf.SmoothStep(0f, 1f, t / dobaAnimace);
            for (int i = 0; i < objekty.Length; i++)
                objekty[i].localScale = meritka[i] * k;
            yield return null;   // počkat na další snímek
        }

        for (int i = 0; i < objekty.Length; i++)
            objekty[i].localScale = meritka[i];
    }
}
```

??? note "&nbsp;<span style="color:#448aff">Stav kódu po dokončení kroku 6) Obsah až po lokalizaci</span>"

    === "ZobrazitPoLokalizaci.cs"

        ``` csharp
        using System.Collections;
        using UnityEngine;

        // Obsah AR (objekt Content pod XR Space) se zobrazí až po první úspěšné lokalizaci –
        // do té doby by byl na špatném místě. Objekty se plynule „vynoří“ (zvětší z nuly).
        public class ZobrazitPoLokalizaci : MonoBehaviour
        {
            [SerializeField] GameObject obsah;          // objekt Content
            [SerializeField] float dobaAnimace = 1f;    // v sekundách

            void Start()
            {
                obsah.SetActive(false);
            }

            // Localizer → On First Successful Localization
            public void Zobrazit()
            {
                if (obsah.activeSelf) return;
                obsah.SetActive(true);
                StartCoroutine(Vynoreni());
            }

            IEnumerator Vynoreni()
            {
                // každý přímý potomek se zvětšuje kolem vlastního středu
                Transform[] objekty = new Transform[obsah.transform.childCount];
                Vector3[] meritka = new Vector3[objekty.Length];
                for (int i = 0; i < objekty.Length; i++)
                {
                    objekty[i] = obsah.transform.GetChild(i);
                    meritka[i] = objekty[i].localScale;
                }

                for (float t = 0f; t < dobaAnimace; t += Time.deltaTime)
                {
                    float k = Mathf.SmoothStep(0f, 1f, t / dobaAnimace);
                    for (int i = 0; i < objekty.Length; i++)
                        objekty[i].localScale = meritka[i] * k;
                    yield return null;   // počkat na další snímek
                }

                for (int i = 0; i < objekty.Length; i++)
                    objekty[i].localScale = meritka[i];
            }
        }
        ```

    === "StavLokalizace.cs – beze změny"

        ``` csharp
        using TMPro;
        using UnityEngine;

        // Zobrazuje stav lokalizace Immersal VPS na obrazovce.
        // Metody se volají z událostí komponenty Localizer (objekt ImmersalSDK → Localizer),
        // propojení se nastaví v Inspectoru.
        public class StavLokalizace : MonoBehaviour
        {
            [SerializeField] TMP_Text text;

            int uspesne, neuspesne;
            float casStartu;
            bool nalezeno;

            void Start()
            {
                casStartu = Time.time;
                Zobrazit("Hledám polohu… Pomalu se rozhlížejte po zmapovaném prostoru.");
            }

            // Localizer → On First Successful Localization
            public void PrvniLokalizace()
            {
                nalezeno = true;
                Zobrazit($"Poloha nalezena za {Time.time - casStartu:F0} s");
            }

            // Localizer → On Successful Localizations (Dynamic int[] = čísla map)
            public void UspesnaLokalizace(int[] mapy)
            {
                uspesne++;
                Zobrazit($"Lokalizováno v mapě {string.Join(", ", mapy)} · úspěšně {uspesne}×, neúspěšně {neuspesne}×");
            }

            // Localizer → On Failed Localizations
            public void NeuspesnaLokalizace()
            {
                neuspesne++;
                if (!nalezeno)
                    Zobrazit($"Hledám polohu… (pokus {neuspesne})");
            }

            void Zobrazit(string zprava)
            {
                if (text != null) text.text = zprava;
                Debug.Log(zprava);
            }
        }
        ```


### 7) Informační body

Klepnutím na objekt v&nbsp;prostoru zobrazíme informace o&nbsp;něm.

- na Canvas přidáme panel (*GameObject > UI (Canvas) > Panel*) s&nbsp;nadpisem, textem a&nbsp;tlačítkem **Zavřít**; skript `InfoPanel` dáme na Canvas a&nbsp;přiřadíme mu panel a&nbsp;oba texty, tlačítku nastavíme *On Click* → `InfoPanel.Zavrit`
- objektům v `Content` přidáme komponentu **Box Collider** (nebo jiný Collider) a&nbsp;skript `InfoBod` s&nbsp;názvem a&nbsp;popisem
- skript `KlepnutiNaObjekt` dáme na objekt `Aplikace` a&nbsp;přiřadíme mu `InfoPanel`
- `Physics.Raycast` vyšle paprsek z&nbsp;kamery přes místo dotyku a&nbsp;vrátí první zasažený Collider

``` csharp
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.EventSystems;
using UnityEngine.InputSystem.EnhancedTouch;
using Touch = UnityEngine.InputSystem.EnhancedTouch.Touch;
using TouchPhase = UnityEngine.InputSystem.TouchPhase;

// Klepnutí na objekt s komponentou InfoBod zobrazí jeho informace v panelu.
public class KlepnutiNaObjekt : MonoBehaviour
{
    [SerializeField] InfoPanel panel;
    [SerializeField] float maxVzdalenost = 50f;   // v metrech

    void OnEnable() => EnhancedTouchSupport.Enable();
    void OnDisable() => EnhancedTouchSupport.Disable();

    void Update()
    {
        foreach (Touch dotyk in Touch.activeTouches)
        {
            // krátké klepnutí: prst zvednut do 0,5 s a skoro bez posunu
            if (dotyk.phase != TouchPhase.Ended) continue;
            if (dotyk.time - dotyk.startTime > 0.5) continue;
            if ((dotyk.screenPosition - dotyk.startScreenPosition).magnitude > 30f) continue;
            if (DotykNaUI(dotyk.screenPosition)) continue;

            // paprsek z kamery přes místo dotyku do scény
            Ray paprsek = Camera.main.ScreenPointToRay(dotyk.screenPosition);
            if (Physics.Raycast(paprsek, out RaycastHit zasah, maxVzdalenost))
            {
                InfoBod bod = zasah.collider.GetComponentInParent<InfoBod>();
                if (bod != null)
                    panel.Zobrazit(bod.nazev, bod.popis);
            }
        }
    }

    static bool DotykNaUI(Vector2 pozice)
    {
        if (EventSystem.current == null) return false;
        PointerEventData data = new PointerEventData(EventSystem.current) { position = pozice };
        List<RaycastResult> vysledky = new List<RaycastResult>();
        EventSystem.current.RaycastAll(data, vysledky);
        return vysledky.Count > 0;
    }
}
```

<figure markdown>
![](../assets/cviceni12/krok7.png){ width="400" }
    <figcaption>Informační bod v&nbsp;zmapovaném prostoru</figcaption>
</figure>

??? note "&nbsp;<span style="color:#448aff">Stav kódu po dokončení kroku 7) Informační body</span>"

    === "InfoBod.cs"

        ``` csharp
        using UnityEngine;

        // Informace k objektu v AR. Objekt musí mít Collider (např. Box Collider),
        // jinak na něj nejde klepnout.
        public class InfoBod : MonoBehaviour
        {
            public string nazev;
            [TextArea(3, 10)] public string popis;

            void Awake()
            {
                if (GetComponentInChildren<Collider>() == null)
                    Debug.LogWarning($"{name}: InfoBod potřebuje Collider, jinak na něj nejde klepnout.");
            }
        }
        ```

    === "InfoPanel.cs"

        ``` csharp
        using TMPro;
        using UnityEngine;

        // Panel s informacemi o objektu (UI na Canvasu).
        public class InfoPanel : MonoBehaviour
        {
            [SerializeField] GameObject okno;      // panel, který se zobrazuje a skrývá
            [SerializeField] TMP_Text nadpis;
            [SerializeField] TMP_Text text;

            void Start()
            {
                okno.SetActive(false);
            }

            public void Zobrazit(string titulek, string popis)
            {
                nadpis.text = titulek;
                text.text = popis;
                okno.SetActive(true);
            }

            // tlačítko Zavřít → On Click
            public void Zavrit()
            {
                okno.SetActive(false);
            }
        }
        ```

    === "KlepnutiNaObjekt.cs"

        ``` csharp
        using System.Collections.Generic;
        using UnityEngine;
        using UnityEngine.EventSystems;
        using UnityEngine.InputSystem.EnhancedTouch;
        using Touch = UnityEngine.InputSystem.EnhancedTouch.Touch;
        using TouchPhase = UnityEngine.InputSystem.TouchPhase;

        // Klepnutí na objekt s komponentou InfoBod zobrazí jeho informace v panelu.
        public class KlepnutiNaObjekt : MonoBehaviour
        {
            [SerializeField] InfoPanel panel;
            [SerializeField] float maxVzdalenost = 50f;   // v metrech

            void OnEnable() => EnhancedTouchSupport.Enable();
            void OnDisable() => EnhancedTouchSupport.Disable();

            void Update()
            {
                foreach (Touch dotyk in Touch.activeTouches)
                {
                    // krátké klepnutí: prst zvednut do 0,5 s a skoro bez posunu
                    if (dotyk.phase != TouchPhase.Ended) continue;
                    if (dotyk.time - dotyk.startTime > 0.5) continue;
                    if ((dotyk.screenPosition - dotyk.startScreenPosition).magnitude > 30f) continue;
                    if (DotykNaUI(dotyk.screenPosition)) continue;

                    // paprsek z kamery přes místo dotyku do scény
                    Ray paprsek = Camera.main.ScreenPointToRay(dotyk.screenPosition);
                    if (Physics.Raycast(paprsek, out RaycastHit zasah, maxVzdalenost))
                    {
                        InfoBod bod = zasah.collider.GetComponentInParent<InfoBod>();
                        if (bod != null)
                            panel.Zobrazit(bod.nazev, bod.popis);
                    }
                }
            }

            static bool DotykNaUI(Vector2 pozice)
            {
                if (EventSystem.current == null) return false;
                PointerEventData data = new PointerEventData(EventSystem.current) { position = pozice };
                List<RaycastResult> vysledky = new List<RaycastResult>();
                EventSystem.current.RaycastAll(data, vysledky);
                return vysledky.Count > 0;
            }
        }
        ```

    === "StavLokalizace.cs – beze změny"

        ``` csharp
        using TMPro;
        using UnityEngine;

        // Zobrazuje stav lokalizace Immersal VPS na obrazovce.
        // Metody se volají z událostí komponenty Localizer (objekt ImmersalSDK → Localizer),
        // propojení se nastaví v Inspectoru.
        public class StavLokalizace : MonoBehaviour
        {
            [SerializeField] TMP_Text text;

            int uspesne, neuspesne;
            float casStartu;
            bool nalezeno;

            void Start()
            {
                casStartu = Time.time;
                Zobrazit("Hledám polohu… Pomalu se rozhlížejte po zmapovaném prostoru.");
            }

            // Localizer → On First Successful Localization
            public void PrvniLokalizace()
            {
                nalezeno = true;
                Zobrazit($"Poloha nalezena za {Time.time - casStartu:F0} s");
            }

            // Localizer → On Successful Localizations (Dynamic int[] = čísla map)
            public void UspesnaLokalizace(int[] mapy)
            {
                uspesne++;
                Zobrazit($"Lokalizováno v mapě {string.Join(", ", mapy)} · úspěšně {uspesne}×, neúspěšně {neuspesne}×");
            }

            // Localizer → On Failed Localizations
            public void NeuspesnaLokalizace()
            {
                neuspesne++;
                if (!nalezeno)
                    Zobrazit($"Hledám polohu… (pokus {neuspesne})");
            }

            void Zobrazit(string zprava)
            {
                if (text != null) text.text = zprava;
                Debug.Log(zprava);
            }
        }
        ```

    === "ZobrazitPoLokalizaci.cs – beze změny"

        ``` csharp
        using System.Collections;
        using UnityEngine;

        // Obsah AR (objekt Content pod XR Space) se zobrazí až po první úspěšné lokalizaci –
        // do té doby by byl na špatném místě. Objekty se plynule „vynoří“ (zvětší z nuly).
        public class ZobrazitPoLokalizaci : MonoBehaviour
        {
            [SerializeField] GameObject obsah;          // objekt Content
            [SerializeField] float dobaAnimace = 1f;    // v sekundách

            void Start()
            {
                obsah.SetActive(false);
            }

            // Localizer → On First Successful Localization
            public void Zobrazit()
            {
                if (obsah.activeSelf) return;
                obsah.SetActive(true);
                StartCoroutine(Vynoreni());
            }

            IEnumerator Vynoreni()
            {
                // každý přímý potomek se zvětšuje kolem vlastního středu
                Transform[] objekty = new Transform[obsah.transform.childCount];
                Vector3[] meritka = new Vector3[objekty.Length];
                for (int i = 0; i < objekty.Length; i++)
                {
                    objekty[i] = obsah.transform.GetChild(i);
                    meritka[i] = objekty[i].localScale;
                }

                for (float t = 0f; t < dobaAnimace; t += Time.deltaTime)
                {
                    float k = Mathf.SmoothStep(0f, 1f, t / dobaAnimace);
                    for (int i = 0; i < objekty.Length; i++)
                        objekty[i].localScale = meritka[i] * k;
                    yield return null;   // počkat na další snímek
                }

                for (int i = 0; i < objekty.Length; i++)
                    objekty[i].localScale = meritka[i];
            }
        }
        ```


### 8) Test na místě

- vizualizaci mračna bodů přepneme na *Render Mode* **Editor Only**, aby ji uživatel neviděl
- sestavíme aplikaci (**Build and Run**) a&nbsp;vyzkoušíme ji v&nbsp;různých částech zmapovaného prostoru a&nbsp;za jiného osvětlení
- zapíšeme si, kde lokalizace funguje dobře a&nbsp;kde ne – špatná místa můžeme domapovat

## Samostatná práce

Zmapujte vlastní místo (např. vchod do fakulty, chodbu, nádvoří) a&nbsp;vytvořte aplikaci s&nbsp;alespoň třemi informačními body a&nbsp;jedním 3D modelem umístěným ve skutečném prostoru.

!!! note "&nbsp;<span>Další ukázky v SDK</span>"
    Balíček *Core Samples* obsahuje i&nbsp;scény **ContentPlacementSample** (umísťování obsahu přímo v&nbsp;telefonu a&nbsp;jeho uložení), **MultimapSample** (více map najednou), **NavigationSampleNavMesh** a&nbsp;**NavigationSampleGraph** (navigace v&nbsp;budově) a&nbsp;**MapDownloadSample** (stažení mapy za běhu aplikace).

???+ note "&nbsp;<span style="color:#448aff">Užitečné odkazy</span>"
    - Immersal – dokumentace: <https://developers.immersal.com/docs/>
    - Immersal SDK pro Unity (GitHub): <https://github.com/immersal/imdk-unity>
    - Immersal Mapper 2.0: <https://developers.immersal.com/docs/mapsmapping/howtomap/mapper-2.0/>
    - Licence Immersal: <https://developers.immersal.com/docs/immersal-sdk/pricing/>
