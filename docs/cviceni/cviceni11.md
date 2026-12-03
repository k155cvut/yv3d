---
icon: custom/vc-numeric-11-box
title: Cvičení 11
---

# Unity a rozšířená realita

## [Prezentace](DOPLNIT_ODKAZ){ .md-button .md-button--primary target="_blank" }

Na cvičení vytvoříme mobilní aplikaci pro Android se dvěma scénami:

- **Menu** s&nbsp;tlačítky pro přepínání scén,
- **Markerless AR**: model kostela sv. Bartoloměje ve Frymburku postavíme klepnutím na stůl nebo podlahu a&nbsp;gesty ho otáčíme a&nbsp;zvětšujeme.

Na příštím cvičení (12) umístíme obsah do skutečného prostoru pomocí vizuálního poziciování **Immersal VPS**. Rozšířená realita nad vytištěnou mapou (**marker AR**) je na konci návodu jako volitelná úloha.

``` Použitá verze: Unity 6000.4.0f1 (Unity 6.4), AR Foundation 6.4, Google ARCore XR Plug-in ```

| Část | Obsah | Orientační čas |
|---|---|---|
| Základy Unity | projekt, rozhraní, menu, přepínání scén | 40 min |
| Markerless AR | skripty v&nbsp;C#, AR Session, XR Origin, roviny, umístění modelu, gesta | 70 min |
| Sestavení | aplikace v&nbsp;telefonu | 20 min |
| *Volitelně: Marker AR* | *knihovna obrázků, obsah na značce* | *35 min* |

## Co bude potřeba?

- **Unity Hub** a&nbsp;editor **6000.4.0f1** s&nbsp;modulem **Android Build Support** (včetně *OpenJDK* a&nbsp;*Android SDK & NDK Tools*). Modul se doinstaluje v&nbsp;Unity Hub: *Installs* → ⚙ u&nbsp;verze editoru → *Add modules*.
- **Telefon s&nbsp;Androidem**, který podporuje ARCore (seznam: <https://developers.google.com/ar/devices>), USB kabel a&nbsp;zapnuté *Ladění přes USB* v&nbsp;nastavení pro vývojáře.
- Pro volitelnou úlohu s&nbsp;marker AR vytištěnou **značku** (A4, tisk ve skutečné velikosti, šířka mapy 20 cm).

[podklady_cviceni11.zip](../assets/cviceni11/podklady_cviceni11.zip){ .md-button .md-button--primary } [skripty po krocích](../assets/cviceni11/skripty_cviceni11.zip){ .md-button }

Podklady obsahují model kostela (`kostel.fbx`, `kostel.glb`), obrázek značky `znacka_frymburk.png` a&nbsp;PDF k&nbsp;tisku `znacka_frymburk_A4.pdf`.

!!! tip "&nbsp;<span>Testování bez telefonu – XR Simulation</span>"
    AR scény jde vyzkoušet i&nbsp;v&nbsp;editoru. V&nbsp;*Edit > Project Settings > XR Plug-in Management* zapneme na záložce pro Windows/Mac/Linux poskytovatele **XR Simulation**. Po spuštění (*Play*) se kamera pohybuje simulovaným pokojem: pravé tlačítko myši + pohyb = rozhlížení, <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> = chůze, <kbd>Q</kbd> / <kbd>E</kbd> = dolů / nahoru. Prostředí se vybírá v&nbsp;okně *Window > XR > AR Foundation > XR Environment*.

## Část 1 – Základy Unity

### Unity a&nbsp;herní enginy

**Unity** je herní engine – prostředí, které se stará o&nbsp;vykreslování 3D scény, fyziku, zvuk, vstupy (dotyk, myš) a&nbsp;sestavení aplikace pro různé platformy (Android, iOS, Windows, web, VR brýle). Programuje se v&nbsp;jazyce **C#**. Pro rozšířenou realitu používáme balíček **AR Foundation**, který jednotně zpřístupňuje ARCore (Android) a&nbsp;ARKit (iOS).

| Pojem | Význam |
|---|---|
| **Scéna** (Scene) | jedna „obrazovka“ aplikace, soubor `.unity` (menu, AR scéna) |
| **GameObject** | každý objekt ve scéně (model, kamera, světlo, tlačítko) |
| **Komponenta** (Component) | vlastnost nebo chování objektu (Transform, Mesh Renderer, Collider, skript) |
| **Transform** | poloha, natočení a&nbsp;měřítko objektu – má ho každý GameObject |
| **Prefab** | uložená šablona objektu, ze které lze vytvářet kopie (i&nbsp;ze skriptu) |
| **Asset** | soubor projektu (model, textura, materiál, skript, scéna) |
| **Skript** | třída v&nbsp;C# odvozená od `MonoBehaviour`, připojená k&nbsp;objektu jako komponenta |

### 1) Nový projekt a&nbsp;rozhraní Unity

- v&nbsp;Unity Hub: *Projects* → *New project* → editor **6000.4.0f1** → šablona **AR Mobile** (při prvním použití se šablona stáhne) → název `YV3D_AR` → *Create project*
- šablona obsahuje balíčky AR Foundation, ARCore XR Plug-in, ARKit XR Plug-in, XR Interaction Toolkit a&nbsp;nastavený Universal Render Pipeline (URP); ukázková scéna `Assets/Scenes/SampleScene` slouží jako inspirace, vlastní scény vytvoříme od začátku
- přepnutí platformy: *File > Build Profiles* → **Android** → *Switch Platform*
- v&nbsp;okně *Project* vytvoříme ve složce `Assets` složky `Models`, `Prefabs`, `Scripts`, `Images` a&nbsp;do `Models` přetáhneme `kostel.fbx`

<figure markdown>
![](../assets/cviceni11/krok1.png){ width="800" }
    <figcaption>Rozhraní Unity: Hierarchy, Scene, Game, Inspector, Project a&nbsp;Console</figcaption>
</figure>

| Okno | K&nbsp;čemu slouží |
|---|---|
| **Hierarchy** | seznam objektů v&nbsp;otevřené scéně (stromová struktura rodič–potomek) |
| **Scene** | editace scény; pravé tlačítko + <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> = pohyb, <kbd>F</kbd> = zaměřit vybraný objekt |
| **Game** | pohled kamery – tak bude vypadat aplikace |
| **Inspector** | komponenty a&nbsp;vlastnosti vybraného objektu |
| **Project** | soubory projektu (složka `Assets`) |
| **Console** | výpisy `Debug.Log`, varování a&nbsp;chyby |

!!! note "&nbsp;<span>Model z jiného formátu</span>"
    Unity načte přímo formáty FBX a&nbsp;OBJ. Pro glTF/GLB (export z&nbsp;model-vieweru, QGIS2threejs, SketchUpu) doinstalujeme balíček **Unity glTFast**: *Window > Package Manager* → **+** → *Add package by name* → `com.unity.cloud.gltfast`.

### 2) Menu s&nbsp;tlačítky

- *File > New Scene* → šablona **Basic (URP)** → uložit jako `Assets/Scenes/Menu`
- tlačítka: *GameObject > UI (Canvas) > Button - TextMeshPro* (při prvním použití Unity nabídne *Import TMP Essentials* → potvrdíme); spolu s&nbsp;tlačítkem vznikne **Canvas** a&nbsp;**EventSystem**
- vytvoříme tlačítko **Markerless AR** a&nbsp;nadpis *GameObject > UI (Canvas) > Text - TextMeshPro* (tlačítko **Marker AR** přidáme až ve volitelné úloze, metodu `OtevritMarkerAR` už ale skript obsahuje)
- na Canvasu v&nbsp;komponentě *Canvas Scaler* nastavíme *UI Scale Mode* = **Scale With Screen Size** (referenční rozlišení např. 1080 × 1920), aby menu vypadalo stejně na všech telefonech
- v `Assets/Scripts` vytvoříme skript *Create > Scripting > MonoBehaviour Script* s&nbsp;názvem `Menu` (název souboru = název třídy)
- prázdný objekt *GameObject > Create Empty* pojmenujeme `MenuComponent` a&nbsp;přetáhneme na něj skript
- u&nbsp;tlačítka v&nbsp;komponentě *Button* → *On Click ()* → **+** → přetáhneme `MenuComponent` → vybereme funkci `Menu → OtevritMarkerlessAR()`

``` csharp
using UnityEngine;

// Ovládání hlavního menu aplikace.
// Metody jsou veřejné (public), aby je šlo v Inspectoru přiřadit tlačítkům (On Click).
public class Menu : MonoBehaviour
{
    public void OtevritMarkerlessAR()
    {
        Debug.Log("Kliknuto na tlačítko Markerless AR");
    }

    public void OtevritMarkerAR()
    {
        Debug.Log("Kliknuto na tlačítko Marker AR");
    }
}
```

Po spuštění (*Play*) a&nbsp;kliknutí na tlačítko se v&nbsp;okně *Console* objeví zpráva.

<figure markdown>
![](../assets/cviceni11/krok2.png){ width="800" }
    <figcaption>Menu a&nbsp;přiřazení funkce tlačítku (On Click)</figcaption>
</figure>

??? note "&nbsp;<span style="color:#448aff">Stav kódu po dokončení kroku 2) Menu s tlačítky</span>"

    === "Menu.cs"

        ``` csharp
        using UnityEngine;

        // Ovládání hlavního menu aplikace.
        // Metody jsou veřejné (public), aby je šlo v Inspectoru přiřadit tlačítkům (On Click).
        public class Menu : MonoBehaviour
        {
            public void OtevritMarkerlessAR()
            {
                Debug.Log("Kliknuto na tlačítko Markerless AR");
            }

            public void OtevritMarkerAR()
            {
                Debug.Log("Kliknuto na tlačítko Marker AR");
            }
        }
        ```


### 3) Přepínání scén

- vytvoříme novou scénu `MarkerlessAR` (*File > New Scene* → **Basic (URP)**) – zatím jen s&nbsp;tlačítkem **Zpět**
- scény přidáme do sestavení: *File > Build Profiles* → *Scene List* → **Add Open Scenes** nebo přetažením scén z&nbsp;okna *Project*; **scéna `Menu` musí být první** (index 0), spouští se jako první
- funkce `SceneManager.LoadScene` načte scénu podle názvu; `LoaderUtility` spustí a&nbsp;ukončí AR – bez toho by se AR po návratu do menu a&nbsp;opětovném otevření AR scény nemusela znovu rozběhnout
- tlačítko **Zpět** volá skript `Zpet` (umístíme ho na prázdný objekt v&nbsp;AR scéně)
- do menu přidáme tlačítko **Ukončit** (funkce `Menu → Ukoncit()`) – v&nbsp;editoru se aplikace neukončí, funguje až v&nbsp;telefonu

??? note "&nbsp;<span style="color:#448aff">Stav kódu po dokončení kroku 3) Přepínání scén</span>"

    === "Menu.cs"

        ``` csharp
        using UnityEngine;
        using UnityEngine.SceneManagement;
        using UnityEngine.XR.ARFoundation;

        // Ovládání hlavního menu aplikace.
        // Metody jsou veřejné (public), aby je šlo v Inspectoru přiřadit tlačítkům (On Click).
        public class Menu : MonoBehaviour
        {
            // názvy scén musí odpovídat souborům scén a scény musí být v Build Profiles → Scene List
            [SerializeField] string sceneMarkerless = "MarkerlessAR";
            [SerializeField] string sceneMarker = "MarkerAR";

            public void OtevritMarkerlessAR()
            {
                Debug.Log("Kliknuto na tlačítko Markerless AR");
                OtevritARScenu(sceneMarkerless);
            }

            public void OtevritMarkerAR()
            {
                Debug.Log("Kliknuto na tlačítko Marker AR");
                OtevritARScenu(sceneMarker);
            }

            public void Ukoncit()
            {
                Debug.Log("Ukončení aplikace");   // v editoru se aplikace neukončí
                Application.Quit();
            }

            void OtevritARScenu(string nazev)
            {
                // spustí AR (ARCore/ARKit) – potřebné, když se do AR scény vracíme opakovaně
                LoaderUtility.Initialize();
                SceneManager.LoadScene(nazev);
            }
        }
        ```

    === "Zpet.cs"

        ``` csharp
        using UnityEngine;
        using UnityEngine.SceneManagement;
        using UnityEngine.XR.ARFoundation;

        // Tlačítko Zpět v AR scénách – ukončí AR a vrátí se do menu.
        public class Zpet : MonoBehaviour
        {
            [SerializeField] string sceneMenu = "Menu";

            public void ZpetDoMenu()
            {
                // ukončí AR, aby se při dalším otevření AR scény spustila čistá AR session
                LoaderUtility.Deinitialize();
                SceneManager.LoadScene(sceneMenu);
            }
        }
        ```


## Část 2 – Markerless AR

**Markerless AR** nepotřebuje žádnou značku. Telefon z&nbsp;obrazu kamery a&nbsp;pohybových senzorů průběžně počítá svou polohu (SLAM) a&nbsp;hledá v&nbsp;okolí vodorovné a&nbsp;svislé **roviny**. Na ně pak můžeme klepnutím postavit model.

### 4) Skripty v&nbsp;C# – životní cyklus

Každý skript odvozený od `MonoBehaviour` může obsahovat metody, které Unity volá samo v&nbsp;určitém okamžiku:

| Metoda | Kdy se volá | Typické použití |
|---|---|---|
| `Awake()` | jako první, hned po vytvoření objektu | získání odkazů na vlastní komponenty |
| `OnEnable()` | při každém zapnutí objektu nebo skriptu | přihlášení k&nbsp;událostem |
| `Start()` | jednou, před prvním `Update()`, po všech `Awake()` | nastavení závislé na jiných objektech |
| `Update()` | každý snímek (30–60× za sekundu) | vstupy uživatele, pohyb |
| `OnDisable()` | při vypnutí objektu nebo skriptu | odhlášení od událostí |

Proměnné označené `[SerializeField]` (nebo `public`) se zobrazí v&nbsp;Inspectoru a&nbsp;lze je měnit bez úpravy kódu.

- otevřeme scénu `MarkerlessAR` a&nbsp;přetáhneme do ní `kostel.fbx` z `Assets/Models`; nastavíme *Scale* **0,1** (kostel bude vysoký asi 4,5 m) a&nbsp;umístíme ho tak, aby byl vidět v&nbsp;okně *Game*
- vytvoříme skript `Otaceni` a&nbsp;přidáme ho kostelu (*Add Component* nebo přetažením)
- po spuštění se kostel otáčí a&nbsp;v&nbsp;*Console* vidíme pořadí volání metod; při vypnutí objektu v&nbsp;Inspectoru (zaškrtávátko u&nbsp;názvu) se zavolá `OnDisable`
- kostel ve scéně necháme – v&nbsp;kroku 6 z&nbsp;něj vytvoříme prefab pro umístění klepnutím

``` csharp
using UnityEngine;

// Otáčení objektu kolem svislé osy + výpis základních metod životního cyklu skriptu.
public class Otaceni : MonoBehaviour
{
    [SerializeField] float rychlost = 30f;   // stupně za sekundu, lze měnit v Inspectoru

    void Awake()
    {
        Debug.Log($"{name}: Awake – objekt vznikl");
    }

    void OnEnable()
    {
        Debug.Log($"{name}: OnEnable – objekt/skript byl zapnut");
    }

    void Start()
    {
        Debug.Log($"{name}: Start – těsně před prvním Update");
    }

    void Update()
    {
        // Time.deltaTime = doba od minulého snímku → rychlost nezávisí na počtu snímků za sekundu
        transform.Rotate(0f, rychlost * Time.deltaTime, 0f, Space.World);
    }

    void OnDisable()
    {
        Debug.Log($"{name}: OnDisable – objekt/skript byl vypnut");
    }
}
```

<figure markdown>
![](../assets/cviceni11/kostel-otaceni.png){ width="800" }
    <figcaption>Přidání modelu kostela do scény.</figcaption>
</figure>

??? note "&nbsp;<span style="color:#448aff">Stav kódu po dokončení kroku 4) Skripty v C# – životní cyklus</span>"

    === "Otaceni.cs"

        ``` csharp
        using UnityEngine;

        // Otáčení objektu kolem svislé osy + výpis základních metod životního cyklu skriptu.
        public class Otaceni : MonoBehaviour
        {
            [SerializeField] float rychlost = 30f;   // stupně za sekundu, lze měnit v Inspectoru

            void Awake()
            {
                Debug.Log($"{name}: Awake – objekt vznikl");
            }

            void OnEnable()
            {
                Debug.Log($"{name}: OnEnable – objekt/skript byl zapnut");
            }

            void Start()
            {
                Debug.Log($"{name}: Start – těsně před prvním Update");
            }

            void Update()
            {
                // Time.deltaTime = doba od minulého snímku → rychlost nezávisí na počtu snímků za sekundu
                transform.Rotate(0f, rychlost * Time.deltaTime, 0f, Space.World);
            }

            void OnDisable()
            {
                Debug.Log($"{name}: OnDisable – objekt/skript byl vypnut");
            }
        }
        ```

    === "Menu.cs – beze změny"

        ``` csharp
        using UnityEngine;
        using UnityEngine.SceneManagement;
        using UnityEngine.XR.ARFoundation;

        // Ovládání hlavního menu aplikace.
        // Metody jsou veřejné (public), aby je šlo v Inspectoru přiřadit tlačítkům (On Click).
        public class Menu : MonoBehaviour
        {
            // názvy scén musí odpovídat souborům scén a scény musí být v Build Profiles → Scene List
            [SerializeField] string sceneMarkerless = "MarkerlessAR";
            [SerializeField] string sceneMarker = "MarkerAR";

            public void OtevritMarkerlessAR()
            {
                Debug.Log("Kliknuto na tlačítko Markerless AR");
                OtevritARScenu(sceneMarkerless);
            }

            public void OtevritMarkerAR()
            {
                Debug.Log("Kliknuto na tlačítko Marker AR");
                OtevritARScenu(sceneMarker);
            }

            public void Ukoncit()
            {
                Debug.Log("Ukončení aplikace");   // v editoru se aplikace neukončí
                Application.Quit();
            }

            void OtevritARScenu(string nazev)
            {
                // spustí AR (ARCore/ARKit) – potřebné, když se do AR scény vracíme opakovaně
                LoaderUtility.Initialize();
                SceneManager.LoadScene(nazev);
            }
        }
        ```

    === "Zpet.cs – beze změny"

        ``` csharp
        using UnityEngine;
        using UnityEngine.SceneManagement;
        using UnityEngine.XR.ARFoundation;

        // Tlačítko Zpět v AR scénách – ukončí AR a vrátí se do menu.
        public class Zpet : MonoBehaviour
        {
            [SerializeField] string sceneMenu = "Menu";

            public void ZpetDoMenu()
            {
                // ukončí AR, aby se při dalším otevření AR scény spustila čistá AR session
                LoaderUtility.Deinitialize();
                SceneManager.LoadScene(sceneMenu);
            }
        }
        ```


### 5) AR scéna – AR Session a&nbsp;XR Origin

- ve scéně `MarkerlessAR` smažeme objekt **Main Camera** (AR má vlastní kameru); kostel z&nbsp;kroku 4 zatím necháme – v&nbsp;AR se objeví v&nbsp;místě, kde se aplikace spustila (počátek XR Origin)
- pravým tlačítkem v&nbsp;*Hierarchy*: **XR > AR Session** a&nbsp;**XR > XR Origin (Mobile AR)**

| Objekt | Úloha |
|---|---|
| **AR Session** | spouští a&nbsp;řídí AR na zařízení |
| **XR Origin** | počátek AR souřadnic, převádí polohu telefonu a&nbsp;nalezených rovin do scény |
| **Camera Offset → Main Camera** | kamera, která se pohybuje spolu s&nbsp;telefonem a&nbsp;zobrazuje obraz z&nbsp;kamery |

- na **XR Origin** přidáme komponenty **AR Plane Manager** (hledání rovin) a&nbsp;**AR Raycast Manager** (průsečík paprsku z&nbsp;místa dotyku s&nbsp;rovinou)
- vizualizace rovin: *GameObject > XR > AR Default Plane* → objekt přetáhneme do složky `Prefabs` (vznikne prefab) a&nbsp;smažeme ho ze scény → prefab přiřadíme do *AR Plane Manager → Plane Prefab*
- *Detection Mode* nastavíme na **Horizontal** (stůl, podlaha)

<figure markdown>
![](../assets/cviceni11/krok5.png){ width="800" }
    <figcaption>AR scéna: AR Session, XR Origin s&nbsp;AR Plane Managerem a&nbsp;AR Raycast Managerem</figcaption>
</figure>

!!! warning "&nbsp;<span>Kontrola nastavení AR</span>"
    *Edit > Project Settings > XR Plug-in Management* → záložka **Android** → musí být zaškrtnuto **Google ARCore**. Problémy s&nbsp;nastavením (verze Androidu, grafické API apod.) ukáže *XR Plug-in Management > Project Validation* – tlačítkem **Fix All** je opravíme.

### 6) Umístění modelu klepnutím

- z&nbsp;kostela ve scéně vytvoříme prefab: přejmenujeme ho na `KostelAR`, odebereme komponentu `Otaceni` (otáčet ho budeme gesty v&nbsp;kroku 7), nastavíme *Position* **0, 0, 0** a&nbsp;*Scale* **0,01** (měřítko 1 : 100, kostel bude vysoký asi 45 cm), přetáhneme ho z&nbsp;*Hierarchy* do složky `Prefabs` a&nbsp;ze scény ho smažeme
- skript `UmisteniModelu` přidáme na **XR Origin** a&nbsp;do pole *Prefab Modelu* přiřadíme `KostelAR`
- dotyky čteme pomocí balíčku **Input System** (`EnhancedTouch`), který šablona AR Mobile používá místo staršího `Input.GetTouch`
- `ARRaycastManager.Raycast` vrátí průsečíky paprsku z&nbsp;místa dotyku s&nbsp;rovinami, seřazené podle vzdálenosti; použijeme ten nejbližší

``` csharp
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.EventSystems;
using UnityEngine.InputSystem.EnhancedTouch;
using UnityEngine.XR.ARFoundation;
using UnityEngine.XR.ARSubsystems;
using Touch = UnityEngine.InputSystem.EnhancedTouch.Touch;
using TouchPhase = UnityEngine.InputSystem.TouchPhase;

// Umístění modelu klepnutím na detekovanou rovinu (podlaha, stůl).
// Skript patří na objekt XR Origin, kde je komponenta AR Raycast Manager.
[RequireComponent(typeof(ARRaycastManager))]
public class UmisteniModelu : MonoBehaviour
{
    [SerializeField] GameObject prefabModelu;     // prefab s modelem (např. KostelAR)

    ARRaycastManager raycastManager;
    static readonly List<ARRaycastHit> zasahy = new List<ARRaycastHit>();
    GameObject model;                             // umístěný model (jen jeden)

    void Awake()
    {
        raycastManager = GetComponent<ARRaycastManager>();
    }

    // dotyky čteme přes Input System (EnhancedTouch)
    void OnEnable() => EnhancedTouchSupport.Enable();
    void OnDisable() => EnhancedTouchSupport.Disable();

    void Update()
    {
        if (Touch.activeTouches.Count != 1) return;
        Touch dotyk = Touch.activeTouches[0];

        // reagujeme až na zvednutí prstu po krátkém klepnutí (ne při posunu nebo gestu dvěma prsty)
        if (dotyk.phase != TouchPhase.Ended) return;
        if (dotyk.time - dotyk.startTime > 0.5) return;
        if ((dotyk.screenPosition - dotyk.startScreenPosition).magnitude > 30f) return;
        if (DotykNaUI(dotyk.screenPosition)) return;

        // paprsek z místa dotyku do scény – hledáme průsečík s detekovanou rovinou
        if (raycastManager.Raycast(dotyk.screenPosition, zasahy, TrackableType.PlaneWithinPolygon))
        {
            Pose poloha = zasahy[0].pose;

            if (model == null)
                model = Instantiate(prefabModelu, poloha.position, poloha.rotation);
            else
                model.transform.position = poloha.position;

            NatocitKeKamere(model.transform);
        }
    }

    // natočí model přední stranou (osa +Z) ke kameře, jen kolem svislé osy
    static void NatocitKeKamere(Transform objekt)
    {
        Vector3 smer = Camera.main.transform.position - objekt.position;
        smer.y = 0f;
        if (smer.sqrMagnitude > 0.0001f)
            objekt.rotation = Quaternion.LookRotation(smer);
    }

    // klepnutí na tlačítko nemá umístit model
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

??? note "&nbsp;<span style="color:#448aff">Stav kódu po dokončení kroku 6) Umístění modelu klepnutím</span>"

    === "UmisteniModelu.cs"

        ``` csharp
        using System.Collections.Generic;
        using UnityEngine;
        using UnityEngine.EventSystems;
        using UnityEngine.InputSystem.EnhancedTouch;
        using UnityEngine.XR.ARFoundation;
        using UnityEngine.XR.ARSubsystems;
        using Touch = UnityEngine.InputSystem.EnhancedTouch.Touch;
        using TouchPhase = UnityEngine.InputSystem.TouchPhase;

        // Umístění modelu klepnutím na detekovanou rovinu (podlaha, stůl).
        // Skript patří na objekt XR Origin, kde je komponenta AR Raycast Manager.
        [RequireComponent(typeof(ARRaycastManager))]
        public class UmisteniModelu : MonoBehaviour
        {
            [SerializeField] GameObject prefabModelu;     // prefab s modelem (např. KostelAR)

            ARRaycastManager raycastManager;
            static readonly List<ARRaycastHit> zasahy = new List<ARRaycastHit>();
            GameObject model;                             // umístěný model (jen jeden)

            void Awake()
            {
                raycastManager = GetComponent<ARRaycastManager>();
            }

            // dotyky čteme přes Input System (EnhancedTouch)
            void OnEnable() => EnhancedTouchSupport.Enable();
            void OnDisable() => EnhancedTouchSupport.Disable();

            void Update()
            {
                if (Touch.activeTouches.Count != 1) return;
                Touch dotyk = Touch.activeTouches[0];

                // reagujeme až na zvednutí prstu po krátkém klepnutí (ne při posunu nebo gestu dvěma prsty)
                if (dotyk.phase != TouchPhase.Ended) return;
                if (dotyk.time - dotyk.startTime > 0.5) return;
                if ((dotyk.screenPosition - dotyk.startScreenPosition).magnitude > 30f) return;
                if (DotykNaUI(dotyk.screenPosition)) return;

                // paprsek z místa dotyku do scény – hledáme průsečík s detekovanou rovinou
                if (raycastManager.Raycast(dotyk.screenPosition, zasahy, TrackableType.PlaneWithinPolygon))
                {
                    Pose poloha = zasahy[0].pose;

                    if (model == null)
                        model = Instantiate(prefabModelu, poloha.position, poloha.rotation);
                    else
                        model.transform.position = poloha.position;

                    NatocitKeKamere(model.transform);
                }
            }

            // natočí model přední stranou (osa +Z) ke kameře, jen kolem svislé osy
            static void NatocitKeKamere(Transform objekt)
            {
                Vector3 smer = Camera.main.transform.position - objekt.position;
                smer.y = 0f;
                if (smer.sqrMagnitude > 0.0001f)
                    objekt.rotation = Quaternion.LookRotation(smer);
            }

            // klepnutí na tlačítko nemá umístit model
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

    === "Menu.cs – beze změny"

        ``` csharp
        using UnityEngine;
        using UnityEngine.SceneManagement;
        using UnityEngine.XR.ARFoundation;

        // Ovládání hlavního menu aplikace.
        // Metody jsou veřejné (public), aby je šlo v Inspectoru přiřadit tlačítkům (On Click).
        public class Menu : MonoBehaviour
        {
            // názvy scén musí odpovídat souborům scén a scény musí být v Build Profiles → Scene List
            [SerializeField] string sceneMarkerless = "MarkerlessAR";
            [SerializeField] string sceneMarker = "MarkerAR";

            public void OtevritMarkerlessAR()
            {
                Debug.Log("Kliknuto na tlačítko Markerless AR");
                OtevritARScenu(sceneMarkerless);
            }

            public void OtevritMarkerAR()
            {
                Debug.Log("Kliknuto na tlačítko Marker AR");
                OtevritARScenu(sceneMarker);
            }

            public void Ukoncit()
            {
                Debug.Log("Ukončení aplikace");   // v editoru se aplikace neukončí
                Application.Quit();
            }

            void OtevritARScenu(string nazev)
            {
                // spustí AR (ARCore/ARKit) – potřebné, když se do AR scény vracíme opakovaně
                LoaderUtility.Initialize();
                SceneManager.LoadScene(nazev);
            }
        }
        ```

    === "Otaceni.cs – beze změny"

        ``` csharp
        using UnityEngine;

        // Otáčení objektu kolem svislé osy + výpis základních metod životního cyklu skriptu.
        public class Otaceni : MonoBehaviour
        {
            [SerializeField] float rychlost = 30f;   // stupně za sekundu, lze měnit v Inspectoru

            void Awake()
            {
                Debug.Log($"{name}: Awake – objekt vznikl");
            }

            void OnEnable()
            {
                Debug.Log($"{name}: OnEnable – objekt/skript byl zapnut");
            }

            void Start()
            {
                Debug.Log($"{name}: Start – těsně před prvním Update");
            }

            void Update()
            {
                // Time.deltaTime = doba od minulého snímku → rychlost nezávisí na počtu snímků za sekundu
                transform.Rotate(0f, rychlost * Time.deltaTime, 0f, Space.World);
            }

            void OnDisable()
            {
                Debug.Log($"{name}: OnDisable – objekt/skript byl vypnut");
            }
        }
        ```

    === "Zpet.cs – beze změny"

        ``` csharp
        using UnityEngine;
        using UnityEngine.SceneManagement;
        using UnityEngine.XR.ARFoundation;

        // Tlačítko Zpět v AR scénách – ukončí AR a vrátí se do menu.
        public class Zpet : MonoBehaviour
        {
            [SerializeField] string sceneMenu = "Menu";

            public void ZpetDoMenu()
            {
                // ukončí AR, aby se při dalším otevření AR scény spustila čistá AR session
                LoaderUtility.Deinitialize();
                SceneManager.LoadScene(sceneMenu);
            }
        }
        ```


### 7) Otáčení a&nbsp;změna velikosti gesty

Místo hotového doplňku (loni Lean Touch) napíšeme jednoduchý skript pro gesta dvěma prsty: změna vzdálenosti prstů mění velikost modelu, otočení spojnice prstů otáčí model kolem svislé osy.

- skript `OvladaniDotykem` přidáme na prefab `KostelAR` (dvojklik na prefab otevře jeho úpravu)
- v&nbsp;Inspectoru lze zapnout/vypnout otáčení a&nbsp;změnu velikosti a&nbsp;nastavit meze velikosti

``` csharp
using UnityEngine;
using UnityEngine.InputSystem.EnhancedTouch;
using Touch = UnityEngine.InputSystem.EnhancedTouch.Touch;
using TouchPhase = UnityEngine.InputSystem.TouchPhase;

// Gesta dvěma prsty: roztažení/stažení = změna velikosti, otočení prstů = otočení modelu.
// Skript patří na prefab modelu (KostelAR).
public class OvladaniDotykem : MonoBehaviour
{
    [SerializeField] bool zmenaVelikosti = true;
    [SerializeField] bool otaceni = true;
    [SerializeField] float minNasobek = 0.3f;   // nejmenší velikost jako násobek výchozí
    [SerializeField] float maxNasobek = 5f;     // největší velikost jako násobek výchozí

    Vector3 vychoziMeritko;
    float vzdalenostNaZacatku, uhelNaZacatku, rotaceNaZacatku;
    Vector3 meritkoNaZacatku;

    void Awake()
    {
        vychoziMeritko = transform.localScale;
    }

    void OnEnable() => EnhancedTouchSupport.Enable();
    void OnDisable() => EnhancedTouchSupport.Disable();

    void Update()
    {
        if (Touch.activeTouches.Count != 2) return;
        Touch a = Touch.activeTouches[0];
        Touch b = Touch.activeTouches[1];

        Vector2 spojnice = b.screenPosition - a.screenPosition;
        float vzdalenost = spojnice.magnitude;
        float uhel = Mathf.Atan2(spojnice.y, spojnice.x) * Mathf.Rad2Deg;

        // začátek gesta: zapamatujeme si výchozí stav
        if (a.phase == TouchPhase.Began || b.phase == TouchPhase.Began)
        {
            vzdalenostNaZacatku = vzdalenost;
            uhelNaZacatku = uhel;
            meritkoNaZacatku = transform.localScale;
            rotaceNaZacatku = transform.eulerAngles.y;
            return;
        }
        if (vzdalenostNaZacatku < 1f) return;

        if (zmenaVelikosti)
        {
            Vector3 nove = meritkoNaZacatku * (vzdalenost / vzdalenostNaZacatku);
            float nasobek = nove.x / vychoziMeritko.x;
            if (nasobek >= minNasobek && nasobek <= maxNasobek)
                transform.localScale = nove;
        }

        if (otaceni)
        {
            // otočení prstů proti směru hodinových ručiček otočí model stejným směrem
            float zmenaUhlu = Mathf.DeltaAngle(uhelNaZacatku, uhel);
            transform.rotation = Quaternion.Euler(0f, rotaceNaZacatku - zmenaUhlu, 0f);
        }
    }
}
```

??? note "&nbsp;<span style="color:#448aff">Stav kódu po dokončení kroku 7) Otáčení a změna velikosti gesty</span>"

    === "OvladaniDotykem.cs"

        ``` csharp
        using UnityEngine;
        using UnityEngine.InputSystem.EnhancedTouch;
        using Touch = UnityEngine.InputSystem.EnhancedTouch.Touch;
        using TouchPhase = UnityEngine.InputSystem.TouchPhase;

        // Gesta dvěma prsty: roztažení/stažení = změna velikosti, otočení prstů = otočení modelu.
        // Skript patří na prefab modelu (KostelAR).
        public class OvladaniDotykem : MonoBehaviour
        {
            [SerializeField] bool zmenaVelikosti = true;
            [SerializeField] bool otaceni = true;
            [SerializeField] float minNasobek = 0.3f;   // nejmenší velikost jako násobek výchozí
            [SerializeField] float maxNasobek = 5f;     // největší velikost jako násobek výchozí

            Vector3 vychoziMeritko;
            float vzdalenostNaZacatku, uhelNaZacatku, rotaceNaZacatku;
            Vector3 meritkoNaZacatku;

            void Awake()
            {
                vychoziMeritko = transform.localScale;
            }

            void OnEnable() => EnhancedTouchSupport.Enable();
            void OnDisable() => EnhancedTouchSupport.Disable();

            void Update()
            {
                if (Touch.activeTouches.Count != 2) return;
                Touch a = Touch.activeTouches[0];
                Touch b = Touch.activeTouches[1];

                Vector2 spojnice = b.screenPosition - a.screenPosition;
                float vzdalenost = spojnice.magnitude;
                float uhel = Mathf.Atan2(spojnice.y, spojnice.x) * Mathf.Rad2Deg;

                // začátek gesta: zapamatujeme si výchozí stav
                if (a.phase == TouchPhase.Began || b.phase == TouchPhase.Began)
                {
                    vzdalenostNaZacatku = vzdalenost;
                    uhelNaZacatku = uhel;
                    meritkoNaZacatku = transform.localScale;
                    rotaceNaZacatku = transform.eulerAngles.y;
                    return;
                }
                if (vzdalenostNaZacatku < 1f) return;

                if (zmenaVelikosti)
                {
                    Vector3 nove = meritkoNaZacatku * (vzdalenost / vzdalenostNaZacatku);
                    float nasobek = nove.x / vychoziMeritko.x;
                    if (nasobek >= minNasobek && nasobek <= maxNasobek)
                        transform.localScale = nove;
                }

                if (otaceni)
                {
                    // otočení prstů proti směru hodinových ručiček otočí model stejným směrem
                    float zmenaUhlu = Mathf.DeltaAngle(uhelNaZacatku, uhel);
                    transform.rotation = Quaternion.Euler(0f, rotaceNaZacatku - zmenaUhlu, 0f);
                }
            }
        }
        ```

    === "Menu.cs – beze změny"

        ``` csharp
        using UnityEngine;
        using UnityEngine.SceneManagement;
        using UnityEngine.XR.ARFoundation;

        // Ovládání hlavního menu aplikace.
        // Metody jsou veřejné (public), aby je šlo v Inspectoru přiřadit tlačítkům (On Click).
        public class Menu : MonoBehaviour
        {
            // názvy scén musí odpovídat souborům scén a scény musí být v Build Profiles → Scene List
            [SerializeField] string sceneMarkerless = "MarkerlessAR";
            [SerializeField] string sceneMarker = "MarkerAR";

            public void OtevritMarkerlessAR()
            {
                Debug.Log("Kliknuto na tlačítko Markerless AR");
                OtevritARScenu(sceneMarkerless);
            }

            public void OtevritMarkerAR()
            {
                Debug.Log("Kliknuto na tlačítko Marker AR");
                OtevritARScenu(sceneMarker);
            }

            public void Ukoncit()
            {
                Debug.Log("Ukončení aplikace");   // v editoru se aplikace neukončí
                Application.Quit();
            }

            void OtevritARScenu(string nazev)
            {
                // spustí AR (ARCore/ARKit) – potřebné, když se do AR scény vracíme opakovaně
                LoaderUtility.Initialize();
                SceneManager.LoadScene(nazev);
            }
        }
        ```

    === "Otaceni.cs – beze změny"

        ``` csharp
        using UnityEngine;

        // Otáčení objektu kolem svislé osy + výpis základních metod životního cyklu skriptu.
        public class Otaceni : MonoBehaviour
        {
            [SerializeField] float rychlost = 30f;   // stupně za sekundu, lze měnit v Inspectoru

            void Awake()
            {
                Debug.Log($"{name}: Awake – objekt vznikl");
            }

            void OnEnable()
            {
                Debug.Log($"{name}: OnEnable – objekt/skript byl zapnut");
            }

            void Start()
            {
                Debug.Log($"{name}: Start – těsně před prvním Update");
            }

            void Update()
            {
                // Time.deltaTime = doba od minulého snímku → rychlost nezávisí na počtu snímků za sekundu
                transform.Rotate(0f, rychlost * Time.deltaTime, 0f, Space.World);
            }

            void OnDisable()
            {
                Debug.Log($"{name}: OnDisable – objekt/skript byl vypnut");
            }
        }
        ```

    === "UmisteniModelu.cs – beze změny"

        ``` csharp
        using System.Collections.Generic;
        using UnityEngine;
        using UnityEngine.EventSystems;
        using UnityEngine.InputSystem.EnhancedTouch;
        using UnityEngine.XR.ARFoundation;
        using UnityEngine.XR.ARSubsystems;
        using Touch = UnityEngine.InputSystem.EnhancedTouch.Touch;
        using TouchPhase = UnityEngine.InputSystem.TouchPhase;

        // Umístění modelu klepnutím na detekovanou rovinu (podlaha, stůl).
        // Skript patří na objekt XR Origin, kde je komponenta AR Raycast Manager.
        [RequireComponent(typeof(ARRaycastManager))]
        public class UmisteniModelu : MonoBehaviour
        {
            [SerializeField] GameObject prefabModelu;     // prefab s modelem (např. KostelAR)

            ARRaycastManager raycastManager;
            static readonly List<ARRaycastHit> zasahy = new List<ARRaycastHit>();
            GameObject model;                             // umístěný model (jen jeden)

            void Awake()
            {
                raycastManager = GetComponent<ARRaycastManager>();
            }

            // dotyky čteme přes Input System (EnhancedTouch)
            void OnEnable() => EnhancedTouchSupport.Enable();
            void OnDisable() => EnhancedTouchSupport.Disable();

            void Update()
            {
                if (Touch.activeTouches.Count != 1) return;
                Touch dotyk = Touch.activeTouches[0];

                // reagujeme až na zvednutí prstu po krátkém klepnutí (ne při posunu nebo gestu dvěma prsty)
                if (dotyk.phase != TouchPhase.Ended) return;
                if (dotyk.time - dotyk.startTime > 0.5) return;
                if ((dotyk.screenPosition - dotyk.startScreenPosition).magnitude > 30f) return;
                if (DotykNaUI(dotyk.screenPosition)) return;

                // paprsek z místa dotyku do scény – hledáme průsečík s detekovanou rovinou
                if (raycastManager.Raycast(dotyk.screenPosition, zasahy, TrackableType.PlaneWithinPolygon))
                {
                    Pose poloha = zasahy[0].pose;

                    if (model == null)
                        model = Instantiate(prefabModelu, poloha.position, poloha.rotation);
                    else
                        model.transform.position = poloha.position;

                    NatocitKeKamere(model.transform);
                }
            }

            // natočí model přední stranou (osa +Z) ke kameře, jen kolem svislé osy
            static void NatocitKeKamere(Transform objekt)
            {
                Vector3 smer = Camera.main.transform.position - objekt.position;
                smer.y = 0f;
                if (smer.sqrMagnitude > 0.0001f)
                    objekt.rotation = Quaternion.LookRotation(smer);
            }

            // klepnutí na tlačítko nemá umístit model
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

    === "Zpet.cs – beze změny"

        ``` csharp
        using UnityEngine;
        using UnityEngine.SceneManagement;
        using UnityEngine.XR.ARFoundation;

        // Tlačítko Zpět v AR scénách – ukončí AR a vrátí se do menu.
        public class Zpet : MonoBehaviour
        {
            [SerializeField] string sceneMenu = "Menu";

            public void ZpetDoMenu()
            {
                // ukončí AR, aby se při dalším otevření AR scény spustila čistá AR session
                LoaderUtility.Deinitialize();
                SceneManager.LoadScene(sceneMenu);
            }
        }
        ```


### 8) Ovládání v&nbsp;AR scéně

- do scény přidáme Canvas s&nbsp;tlačítky **Zpět** (skript `Zpet`) a&nbsp;**Roviny** (skript `PrepinacRovin` na XR Origin, funkce `Prepnout`) a&nbsp;text s&nbsp;nápovědou „Pomalu pohybujte telefonem a&nbsp;klepněte na nalezenou plochu“
- `UmisteniModelu` dostane odkaz na text nápovědy a&nbsp;po umístění modelu ho skryje
<!--
<figure markdown>
![](../assets/cviceni11/krok8.png){ width="400" }
    <figcaption>Výsledná markerless AR scéna v&nbsp;telefonu</figcaption>
</figure>
-->
??? note "&nbsp;<span style="color:#448aff">Stav kódu po dokončení kroku 8) Ovládání v AR scéně</span>"

    === "PrepinacRovin.cs"

        ``` csharp
        using UnityEngine;
        using UnityEngine.XR.ARFoundation;

        // Zapnutí a vypnutí detekce a zobrazení rovin (tlačítko v AR scéně).
        // Skript patří na objekt XR Origin, kde je komponenta AR Plane Manager.
        [RequireComponent(typeof(ARPlaneManager))]
        public class PrepinacRovin : MonoBehaviour
        {
            ARPlaneManager planeManager;
            bool zapnuto = true;

            void Awake()
            {
                planeManager = GetComponent<ARPlaneManager>();
            }

            public void Prepnout()
            {
                zapnuto = !zapnuto;
                planeManager.enabled = zapnuto;              // zastaví/spustí hledání nových rovin
                foreach (ARPlane rovina in planeManager.trackables)
                    rovina.gameObject.SetActive(zapnuto);    // skryje/zobrazí již nalezené roviny
            }
        }
        ```

    === "UmisteniModelu.cs"

        ``` csharp
        using System.Collections.Generic;
        using UnityEngine;
        using UnityEngine.EventSystems;
        using UnityEngine.InputSystem.EnhancedTouch;
        using UnityEngine.XR.ARFoundation;
        using UnityEngine.XR.ARSubsystems;
        using Touch = UnityEngine.InputSystem.EnhancedTouch.Touch;
        using TouchPhase = UnityEngine.InputSystem.TouchPhase;

        // Umístění modelu klepnutím na detekovanou rovinu (podlaha, stůl).
        // Skript patří na objekt XR Origin, kde je komponenta AR Raycast Manager.
        [RequireComponent(typeof(ARRaycastManager))]
        public class UmisteniModelu : MonoBehaviour
        {
            [SerializeField] GameObject prefabModelu;     // prefab s modelem (např. KostelAR)
            [SerializeField] GameObject napoveda;         // text s nápovědou, po umístění modelu se skryje

            ARRaycastManager raycastManager;
            static readonly List<ARRaycastHit> zasahy = new List<ARRaycastHit>();
            GameObject model;                             // umístěný model (jen jeden)

            void Awake()
            {
                raycastManager = GetComponent<ARRaycastManager>();
            }

            // dotyky čteme přes Input System (EnhancedTouch)
            void OnEnable() => EnhancedTouchSupport.Enable();
            void OnDisable() => EnhancedTouchSupport.Disable();

            void Update()
            {
                if (Touch.activeTouches.Count != 1) return;
                Touch dotyk = Touch.activeTouches[0];

                // reagujeme až na zvednutí prstu po krátkém klepnutí (ne při posunu nebo gestu dvěma prsty)
                if (dotyk.phase != TouchPhase.Ended) return;
                if (dotyk.time - dotyk.startTime > 0.5) return;
                if ((dotyk.screenPosition - dotyk.startScreenPosition).magnitude > 30f) return;
                if (DotykNaUI(dotyk.screenPosition)) return;

                // paprsek z místa dotyku do scény – hledáme průsečík s detekovanou rovinou
                if (raycastManager.Raycast(dotyk.screenPosition, zasahy, TrackableType.PlaneWithinPolygon))
                {
                    Pose poloha = zasahy[0].pose;

                    if (model == null)
                    {
                        model = Instantiate(prefabModelu, poloha.position, poloha.rotation);
                        if (napoveda != null) napoveda.SetActive(false);
                    }
                    else
                        model.transform.position = poloha.position;

                    NatocitKeKamere(model.transform);
                }
            }

            // natočí model přední stranou (osa +Z) ke kameře, jen kolem svislé osy
            static void NatocitKeKamere(Transform objekt)
            {
                Vector3 smer = Camera.main.transform.position - objekt.position;
                smer.y = 0f;
                if (smer.sqrMagnitude > 0.0001f)
                    objekt.rotation = Quaternion.LookRotation(smer);
            }

            // klepnutí na tlačítko nemá umístit model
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

    === "Menu.cs – beze změny"

        ``` csharp
        using UnityEngine;
        using UnityEngine.SceneManagement;
        using UnityEngine.XR.ARFoundation;

        // Ovládání hlavního menu aplikace.
        // Metody jsou veřejné (public), aby je šlo v Inspectoru přiřadit tlačítkům (On Click).
        public class Menu : MonoBehaviour
        {
            // názvy scén musí odpovídat souborům scén a scény musí být v Build Profiles → Scene List
            [SerializeField] string sceneMarkerless = "MarkerlessAR";
            [SerializeField] string sceneMarker = "MarkerAR";

            public void OtevritMarkerlessAR()
            {
                Debug.Log("Kliknuto na tlačítko Markerless AR");
                OtevritARScenu(sceneMarkerless);
            }

            public void OtevritMarkerAR()
            {
                Debug.Log("Kliknuto na tlačítko Marker AR");
                OtevritARScenu(sceneMarker);
            }

            public void Ukoncit()
            {
                Debug.Log("Ukončení aplikace");   // v editoru se aplikace neukončí
                Application.Quit();
            }

            void OtevritARScenu(string nazev)
            {
                // spustí AR (ARCore/ARKit) – potřebné, když se do AR scény vracíme opakovaně
                LoaderUtility.Initialize();
                SceneManager.LoadScene(nazev);
            }
        }
        ```

    === "Otaceni.cs – beze změny"

        ``` csharp
        using UnityEngine;

        // Otáčení objektu kolem svislé osy + výpis základních metod životního cyklu skriptu.
        public class Otaceni : MonoBehaviour
        {
            [SerializeField] float rychlost = 30f;   // stupně za sekundu, lze měnit v Inspectoru

            void Awake()
            {
                Debug.Log($"{name}: Awake – objekt vznikl");
            }

            void OnEnable()
            {
                Debug.Log($"{name}: OnEnable – objekt/skript byl zapnut");
            }

            void Start()
            {
                Debug.Log($"{name}: Start – těsně před prvním Update");
            }

            void Update()
            {
                // Time.deltaTime = doba od minulého snímku → rychlost nezávisí na počtu snímků za sekundu
                transform.Rotate(0f, rychlost * Time.deltaTime, 0f, Space.World);
            }

            void OnDisable()
            {
                Debug.Log($"{name}: OnDisable – objekt/skript byl vypnut");
            }
        }
        ```

    === "OvladaniDotykem.cs – beze změny"

        ``` csharp
        using UnityEngine;
        using UnityEngine.InputSystem.EnhancedTouch;
        using Touch = UnityEngine.InputSystem.EnhancedTouch.Touch;
        using TouchPhase = UnityEngine.InputSystem.TouchPhase;

        // Gesta dvěma prsty: roztažení/stažení = změna velikosti, otočení prstů = otočení modelu.
        // Skript patří na prefab modelu (KostelAR).
        public class OvladaniDotykem : MonoBehaviour
        {
            [SerializeField] bool zmenaVelikosti = true;
            [SerializeField] bool otaceni = true;
            [SerializeField] float minNasobek = 0.3f;   // nejmenší velikost jako násobek výchozí
            [SerializeField] float maxNasobek = 5f;     // největší velikost jako násobek výchozí

            Vector3 vychoziMeritko;
            float vzdalenostNaZacatku, uhelNaZacatku, rotaceNaZacatku;
            Vector3 meritkoNaZacatku;

            void Awake()
            {
                vychoziMeritko = transform.localScale;
            }

            void OnEnable() => EnhancedTouchSupport.Enable();
            void OnDisable() => EnhancedTouchSupport.Disable();

            void Update()
            {
                if (Touch.activeTouches.Count != 2) return;
                Touch a = Touch.activeTouches[0];
                Touch b = Touch.activeTouches[1];

                Vector2 spojnice = b.screenPosition - a.screenPosition;
                float vzdalenost = spojnice.magnitude;
                float uhel = Mathf.Atan2(spojnice.y, spojnice.x) * Mathf.Rad2Deg;

                // začátek gesta: zapamatujeme si výchozí stav
                if (a.phase == TouchPhase.Began || b.phase == TouchPhase.Began)
                {
                    vzdalenostNaZacatku = vzdalenost;
                    uhelNaZacatku = uhel;
                    meritkoNaZacatku = transform.localScale;
                    rotaceNaZacatku = transform.eulerAngles.y;
                    return;
                }
                if (vzdalenostNaZacatku < 1f) return;

                if (zmenaVelikosti)
                {
                    Vector3 nove = meritkoNaZacatku * (vzdalenost / vzdalenostNaZacatku);
                    float nasobek = nove.x / vychoziMeritko.x;
                    if (nasobek >= minNasobek && nasobek <= maxNasobek)
                        transform.localScale = nove;
                }

                if (otaceni)
                {
                    // otočení prstů proti směru hodinových ručiček otočí model stejným směrem
                    float zmenaUhlu = Mathf.DeltaAngle(uhelNaZacatku, uhel);
                    transform.rotation = Quaternion.Euler(0f, rotaceNaZacatku - zmenaUhlu, 0f);
                }
            }
        }
        ```

    === "Zpet.cs – beze změny"

        ``` csharp
        using UnityEngine;
        using UnityEngine.SceneManagement;
        using UnityEngine.XR.ARFoundation;

        // Tlačítko Zpět v AR scénách – ukončí AR a vrátí se do menu.
        public class Zpet : MonoBehaviour
        {
            [SerializeField] string sceneMenu = "Menu";

            public void ZpetDoMenu()
            {
                // ukončí AR, aby se při dalším otevření AR scény spustila čistá AR session
                LoaderUtility.Deinitialize();
                SceneManager.LoadScene(sceneMenu);
            }
        }
        ```


### 9) Sestavení aplikace do telefonu

- v&nbsp;telefonu zapneme režim pro vývojáře (7× klepnout na *Číslo sestavení* v&nbsp;informacích o&nbsp;telefonu) a&nbsp;v&nbsp;něm *Ladění přes USB*; telefon připojíme kabelem a&nbsp;povolíme ladění z&nbsp;počítače
- *File > Build Profiles* → **Android** → v&nbsp;*Scene List* zkontrolujeme pořadí scén (`Menu`, `MarkerlessAR`)
- *Edit > Project Settings > Player* → *Company Name*, *Product Name* (název aplikace v&nbsp;telefonu) a&nbsp;v&nbsp;*Other Settings* případně *Package Name* (`cz.cvut.fsv.yv3d.prijmeni`)
- v&nbsp;*Build Profiles* vybereme telefon v&nbsp;*Run Device* a&nbsp;klikneme na **Build and Run**; Unity vytvoří soubor `.apk` a&nbsp;nainstaluje ho

!!! tip "&nbsp;<span>Když aplikace nefunguje</span>"
    - černá obrazovka místo kamery → aplikace nemá povolený přístup ke kameře, nebo chybí ARCore (*Google Play Services for AR* z&nbsp;Obchodu Play)
    - model se neobjeví → rovina ještě nebyla nalezena; pomalu pohybujte telefonem nad texturovaným povrchem (stůl s&nbsp;předměty, koberec)
    - výpisy `Debug.Log` z&nbsp;telefonu zobrazí balíček *Android Logcat* (*Window > Analysis > Android Logcat*) – pokud ho v&nbsp;nabídce nemáte, doinstalujte ho v&nbsp;Package Manageru

!!! note "&nbsp;<span>Příště: Immersal VPS</span>"
    Markerless AR umístí model kamkoli, ale neví, *kde* ve skutečném prostoru telefon je. Na cvičení 12 proto zmapujeme konkrétní místo a&nbsp;pomocí **Immersal VPS** do něj umístíme obsah s&nbsp;přesností na centimetry.

## Volitelná úloha – Marker AR

Úloha rozšíří aplikaci o&nbsp;třetí scénu. **Marker AR** (sledování obrázků, *image tracking*) hledá v&nbsp;obraze kamery předem známý obrázek – značku. Obsah je pak umístěn přímo na ní a&nbsp;pohybuje se s&nbsp;ní. Hodí se pro tištěné mapy, plakáty nebo informační tabule. Značka by měla mít hodně kontrastních detailů a&nbsp;neopakující se vzor; jednolité plochy a&nbsp;pravidelné mřížky se sledují špatně.

### V1) Knihovna obrázků a&nbsp;AR Tracked Image Manager

- `znacka_frymburk.png` uložíme do `Assets/Images`; v&nbsp;Inspectoru obrázku nastavíme *Non-Power of 2* = **None**, aby se nezměnil poměr stran
- *Assets > Create > XR > Reference Image Library* → název `Znacky`
- v&nbsp;knihovně **Add Image** → přiřadíme texturu, *Name* = `frymburk`, zaškrtneme **Specify Size** a&nbsp;zadáme skutečnou šířku vytištěné mapy **0,20 m** (výška se dopočte)
- vytvoříme scénu `MarkerAR` a&nbsp;připravíme ji stejně jako v&nbsp;kroku 5 (AR Session, XR Origin (Mobile AR), tlačítko Zpět) – bez AR Plane Manageru
- scénu přidáme do *Build Profiles → Scene List* a&nbsp;do menu přidáme tlačítko **Marker AR** (funkce `Menu → OtevritMarkerAR()`)
- na **XR Origin** přidáme komponentu **AR Tracked Image Manager**: *Serialized Library* = `Znacky`, *Max Number Of Moving Images* = 1
<!--
<figure markdown>
![](../assets/cviceni11/krok9.png){ width="800" }
    <figcaption>Reference Image Library se značkou Frymburku</figcaption>
</figure>
--->
### V2) Obsah na značce

- prefab `KostelZnacka`: prázdný objekt, do něj model kostela (`kostel.fbx`) se *Scale* **0,0015** (mapa má měřítko asi 1 : 1 900, model je pro názornost třikrát převýšený) a&nbsp;3D popisek *GameObject > 3D GameObject > TextMesh Pro - Text* s&nbsp;textem „Kostel sv. Bartoloměje“ nad věží
- kostel je na mapě uprostřed, jen o&nbsp;0,5 cm jižněji; osa Y značky míří kolmo vzhůru z&nbsp;papíru, osa Z&nbsp;k&nbsp;hornímu okraji mapy (na sever)
- na popisek přidáme skript `Popisek` – text se natáčí ke kameře
- skript `ObsahNaZnacce` přidáme na **XR Origin** a&nbsp;do seznamu *Obsahy* přidáme položku: *Nazev Znacky* = `frymburk`, *Prefab* = `KostelZnacka`
- AR Foundation hlásí změny událostí `trackablesChanged`: nově nalezené značky (`added`), aktualizované (`updated`) a&nbsp;odebrané (`removed`)

``` csharp
using System;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.XR.ARFoundation;
using UnityEngine.XR.ARSubsystems;

// Zobrazí obsah (prefab) na rozpoznaném obrázku – značce.
// Skript patří na objekt XR Origin, kde je komponenta AR Tracked Image Manager.
[RequireComponent(typeof(ARTrackedImageManager))]
public class ObsahNaZnacce : MonoBehaviour
{
    [Serializable]
    public class Obsah
    {
        public string nazevZnacky;   // Name obrázku v Reference Image Library
        public GameObject prefab;    // co se na značce zobrazí
    }

    [SerializeField] List<Obsah> obsahy = new List<Obsah>();

    ARTrackedImageManager manager;
    readonly Dictionary<TrackableId, GameObject> zobrazene = new Dictionary<TrackableId, GameObject>();

    void Awake()
    {
        manager = GetComponent<ARTrackedImageManager>();
    }

    void OnEnable() => manager.trackablesChanged.AddListener(PriZmene);
    void OnDisable() => manager.trackablesChanged.RemoveListener(PriZmene);

    // AR Foundation hlásí nově nalezené, aktualizované a odebrané značky
    void PriZmene(ARTrackablesChangedEventArgs<ARTrackedImage> zmeny)
    {
        foreach (ARTrackedImage obrazek in zmeny.added)
            Pridat(obrazek);

        foreach (ARTrackedImage obrazek in zmeny.updated)
            Aktualizovat(obrazek);

        foreach (KeyValuePair<TrackableId, ARTrackedImage> par in zmeny.removed)
        {
            if (zobrazene.TryGetValue(par.Key, out GameObject instance))
            {
                Destroy(instance);
                zobrazene.Remove(par.Key);
            }
        }
    }

    void Pridat(ARTrackedImage obrazek)
    {
        string nazev = obrazek.referenceImage.name;
        Obsah obsah = obsahy.Find(o => o.nazevZnacky == nazev);
        if (obsah == null)
        {
            Debug.LogWarning($"Ke značce {nazev} není přiřazený žádný obsah.");
            return;
        }

        // obsah vložíme jako potomka značky → pohybuje se spolu s ní
        GameObject instance = Instantiate(obsah.prefab, obrazek.transform);
        zobrazene[obrazek.trackableId] = instance;
        Debug.Log($"Rozpoznána značka {nazev} ({obrazek.size.x:F2} × {obrazek.size.y:F2} m)");
    }

    void Aktualizovat(ARTrackedImage obrazek)
    {
        // obsah zobrazíme, jen když je značka právě vidět
        if (zobrazene.TryGetValue(obrazek.trackableId, out GameObject instance))
            instance.SetActive(obrazek.trackingState == TrackingState.Tracking);
    }
}
```
<!--
<figure markdown>
![](../assets/cviceni11/krok10.png){ width="400" }
    <figcaption>Kostel na vytištěné mapě Frymburku</figcaption>
</figure>
-->
??? note "&nbsp;<span style="color:#448aff">Stav kódu po dokončení kroku V2) Obsah na značce</span>"

    === "ObsahNaZnacce.cs"

        ``` csharp
        using System;
        using System.Collections.Generic;
        using UnityEngine;
        using UnityEngine.XR.ARFoundation;
        using UnityEngine.XR.ARSubsystems;

        // Zobrazí obsah (prefab) na rozpoznaném obrázku – značce.
        // Skript patří na objekt XR Origin, kde je komponenta AR Tracked Image Manager.
        [RequireComponent(typeof(ARTrackedImageManager))]
        public class ObsahNaZnacce : MonoBehaviour
        {
            [Serializable]
            public class Obsah
            {
                public string nazevZnacky;   // Name obrázku v Reference Image Library
                public GameObject prefab;    // co se na značce zobrazí
            }

            [SerializeField] List<Obsah> obsahy = new List<Obsah>();

            ARTrackedImageManager manager;
            readonly Dictionary<TrackableId, GameObject> zobrazene = new Dictionary<TrackableId, GameObject>();

            void Awake()
            {
                manager = GetComponent<ARTrackedImageManager>();
            }

            void OnEnable() => manager.trackablesChanged.AddListener(PriZmene);
            void OnDisable() => manager.trackablesChanged.RemoveListener(PriZmene);

            // AR Foundation hlásí nově nalezené, aktualizované a odebrané značky
            void PriZmene(ARTrackablesChangedEventArgs<ARTrackedImage> zmeny)
            {
                foreach (ARTrackedImage obrazek in zmeny.added)
                    Pridat(obrazek);

                foreach (ARTrackedImage obrazek in zmeny.updated)
                    Aktualizovat(obrazek);

                foreach (KeyValuePair<TrackableId, ARTrackedImage> par in zmeny.removed)
                {
                    if (zobrazene.TryGetValue(par.Key, out GameObject instance))
                    {
                        Destroy(instance);
                        zobrazene.Remove(par.Key);
                    }
                }
            }

            void Pridat(ARTrackedImage obrazek)
            {
                string nazev = obrazek.referenceImage.name;
                Obsah obsah = obsahy.Find(o => o.nazevZnacky == nazev);
                if (obsah == null)
                {
                    Debug.LogWarning($"Ke značce {nazev} není přiřazený žádný obsah.");
                    return;
                }

                // obsah vložíme jako potomka značky → pohybuje se spolu s ní
                GameObject instance = Instantiate(obsah.prefab, obrazek.transform);
                zobrazene[obrazek.trackableId] = instance;
                Debug.Log($"Rozpoznána značka {nazev} ({obrazek.size.x:F2} × {obrazek.size.y:F2} m)");
            }

            void Aktualizovat(ARTrackedImage obrazek)
            {
                // obsah zobrazíme, jen když je značka právě vidět
                if (zobrazene.TryGetValue(obrazek.trackableId, out GameObject instance))
                    instance.SetActive(obrazek.trackingState == TrackingState.Tracking);
            }
        }
        ```

    === "Popisek.cs"

        ``` csharp
        using UnityEngine;

        // Popisek (3D text) se stále natáčí ke kameře, aby byl čitelný z každé strany.
        public class Popisek : MonoBehaviour
        {
            void LateUpdate()
            {
                Camera kamera = Camera.main;
                if (kamera == null) return;
                transform.rotation = Quaternion.LookRotation(transform.position - kamera.transform.position);
            }
        }
        ```

    === "Menu.cs – beze změny"

        ``` csharp
        using UnityEngine;
        using UnityEngine.SceneManagement;
        using UnityEngine.XR.ARFoundation;

        // Ovládání hlavního menu aplikace.
        // Metody jsou veřejné (public), aby je šlo v Inspectoru přiřadit tlačítkům (On Click).
        public class Menu : MonoBehaviour
        {
            // názvy scén musí odpovídat souborům scén a scény musí být v Build Profiles → Scene List
            [SerializeField] string sceneMarkerless = "MarkerlessAR";
            [SerializeField] string sceneMarker = "MarkerAR";

            public void OtevritMarkerlessAR()
            {
                Debug.Log("Kliknuto na tlačítko Markerless AR");
                OtevritARScenu(sceneMarkerless);
            }

            public void OtevritMarkerAR()
            {
                Debug.Log("Kliknuto na tlačítko Marker AR");
                OtevritARScenu(sceneMarker);
            }

            public void Ukoncit()
            {
                Debug.Log("Ukončení aplikace");   // v editoru se aplikace neukončí
                Application.Quit();
            }

            void OtevritARScenu(string nazev)
            {
                // spustí AR (ARCore/ARKit) – potřebné, když se do AR scény vracíme opakovaně
                LoaderUtility.Initialize();
                SceneManager.LoadScene(nazev);
            }
        }
        ```

    === "Otaceni.cs – beze změny"

        ``` csharp
        using UnityEngine;

        // Otáčení objektu kolem svislé osy + výpis základních metod životního cyklu skriptu.
        public class Otaceni : MonoBehaviour
        {
            [SerializeField] float rychlost = 30f;   // stupně za sekundu, lze měnit v Inspectoru

            void Awake()
            {
                Debug.Log($"{name}: Awake – objekt vznikl");
            }

            void OnEnable()
            {
                Debug.Log($"{name}: OnEnable – objekt/skript byl zapnut");
            }

            void Start()
            {
                Debug.Log($"{name}: Start – těsně před prvním Update");
            }

            void Update()
            {
                // Time.deltaTime = doba od minulého snímku → rychlost nezávisí na počtu snímků za sekundu
                transform.Rotate(0f, rychlost * Time.deltaTime, 0f, Space.World);
            }

            void OnDisable()
            {
                Debug.Log($"{name}: OnDisable – objekt/skript byl vypnut");
            }
        }
        ```

    === "OvladaniDotykem.cs – beze změny"

        ``` csharp
        using UnityEngine;
        using UnityEngine.InputSystem.EnhancedTouch;
        using Touch = UnityEngine.InputSystem.EnhancedTouch.Touch;
        using TouchPhase = UnityEngine.InputSystem.TouchPhase;

        // Gesta dvěma prsty: roztažení/stažení = změna velikosti, otočení prstů = otočení modelu.
        // Skript patří na prefab modelu (KostelAR).
        public class OvladaniDotykem : MonoBehaviour
        {
            [SerializeField] bool zmenaVelikosti = true;
            [SerializeField] bool otaceni = true;
            [SerializeField] float minNasobek = 0.3f;   // nejmenší velikost jako násobek výchozí
            [SerializeField] float maxNasobek = 5f;     // největší velikost jako násobek výchozí

            Vector3 vychoziMeritko;
            float vzdalenostNaZacatku, uhelNaZacatku, rotaceNaZacatku;
            Vector3 meritkoNaZacatku;

            void Awake()
            {
                vychoziMeritko = transform.localScale;
            }

            void OnEnable() => EnhancedTouchSupport.Enable();
            void OnDisable() => EnhancedTouchSupport.Disable();

            void Update()
            {
                if (Touch.activeTouches.Count != 2) return;
                Touch a = Touch.activeTouches[0];
                Touch b = Touch.activeTouches[1];

                Vector2 spojnice = b.screenPosition - a.screenPosition;
                float vzdalenost = spojnice.magnitude;
                float uhel = Mathf.Atan2(spojnice.y, spojnice.x) * Mathf.Rad2Deg;

                // začátek gesta: zapamatujeme si výchozí stav
                if (a.phase == TouchPhase.Began || b.phase == TouchPhase.Began)
                {
                    vzdalenostNaZacatku = vzdalenost;
                    uhelNaZacatku = uhel;
                    meritkoNaZacatku = transform.localScale;
                    rotaceNaZacatku = transform.eulerAngles.y;
                    return;
                }
                if (vzdalenostNaZacatku < 1f) return;

                if (zmenaVelikosti)
                {
                    Vector3 nove = meritkoNaZacatku * (vzdalenost / vzdalenostNaZacatku);
                    float nasobek = nove.x / vychoziMeritko.x;
                    if (nasobek >= minNasobek && nasobek <= maxNasobek)
                        transform.localScale = nove;
                }

                if (otaceni)
                {
                    // otočení prstů proti směru hodinových ručiček otočí model stejným směrem
                    float zmenaUhlu = Mathf.DeltaAngle(uhelNaZacatku, uhel);
                    transform.rotation = Quaternion.Euler(0f, rotaceNaZacatku - zmenaUhlu, 0f);
                }
            }
        }
        ```

    === "PrepinacRovin.cs – beze změny"

        ``` csharp
        using UnityEngine;
        using UnityEngine.XR.ARFoundation;

        // Zapnutí a vypnutí detekce a zobrazení rovin (tlačítko v AR scéně).
        // Skript patří na objekt XR Origin, kde je komponenta AR Plane Manager.
        [RequireComponent(typeof(ARPlaneManager))]
        public class PrepinacRovin : MonoBehaviour
        {
            ARPlaneManager planeManager;
            bool zapnuto = true;

            void Awake()
            {
                planeManager = GetComponent<ARPlaneManager>();
            }

            public void Prepnout()
            {
                zapnuto = !zapnuto;
                planeManager.enabled = zapnuto;              // zastaví/spustí hledání nových rovin
                foreach (ARPlane rovina in planeManager.trackables)
                    rovina.gameObject.SetActive(zapnuto);    // skryje/zobrazí již nalezené roviny
            }
        }
        ```

    === "UmisteniModelu.cs – beze změny"

        ``` csharp
        using System.Collections.Generic;
        using UnityEngine;
        using UnityEngine.EventSystems;
        using UnityEngine.InputSystem.EnhancedTouch;
        using UnityEngine.XR.ARFoundation;
        using UnityEngine.XR.ARSubsystems;
        using Touch = UnityEngine.InputSystem.EnhancedTouch.Touch;
        using TouchPhase = UnityEngine.InputSystem.TouchPhase;

        // Umístění modelu klepnutím na detekovanou rovinu (podlaha, stůl).
        // Skript patří na objekt XR Origin, kde je komponenta AR Raycast Manager.
        [RequireComponent(typeof(ARRaycastManager))]
        public class UmisteniModelu : MonoBehaviour
        {
            [SerializeField] GameObject prefabModelu;     // prefab s modelem (např. KostelAR)
            [SerializeField] GameObject napoveda;         // text s nápovědou, po umístění modelu se skryje

            ARRaycastManager raycastManager;
            static readonly List<ARRaycastHit> zasahy = new List<ARRaycastHit>();
            GameObject model;                             // umístěný model (jen jeden)

            void Awake()
            {
                raycastManager = GetComponent<ARRaycastManager>();
            }

            // dotyky čteme přes Input System (EnhancedTouch)
            void OnEnable() => EnhancedTouchSupport.Enable();
            void OnDisable() => EnhancedTouchSupport.Disable();

            void Update()
            {
                if (Touch.activeTouches.Count != 1) return;
                Touch dotyk = Touch.activeTouches[0];

                // reagujeme až na zvednutí prstu po krátkém klepnutí (ne při posunu nebo gestu dvěma prsty)
                if (dotyk.phase != TouchPhase.Ended) return;
                if (dotyk.time - dotyk.startTime > 0.5) return;
                if ((dotyk.screenPosition - dotyk.startScreenPosition).magnitude > 30f) return;
                if (DotykNaUI(dotyk.screenPosition)) return;

                // paprsek z místa dotyku do scény – hledáme průsečík s detekovanou rovinou
                if (raycastManager.Raycast(dotyk.screenPosition, zasahy, TrackableType.PlaneWithinPolygon))
                {
                    Pose poloha = zasahy[0].pose;

                    if (model == null)
                    {
                        model = Instantiate(prefabModelu, poloha.position, poloha.rotation);
                        if (napoveda != null) napoveda.SetActive(false);
                    }
                    else
                        model.transform.position = poloha.position;

                    NatocitKeKamere(model.transform);
                }
            }

            // natočí model přední stranou (osa +Z) ke kameře, jen kolem svislé osy
            static void NatocitKeKamere(Transform objekt)
            {
                Vector3 smer = Camera.main.transform.position - objekt.position;
                smer.y = 0f;
                if (smer.sqrMagnitude > 0.0001f)
                    objekt.rotation = Quaternion.LookRotation(smer);
            }

            // klepnutí na tlačítko nemá umístit model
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

    === "Zpet.cs – beze změny"

        ``` csharp
        using UnityEngine;
        using UnityEngine.SceneManagement;
        using UnityEngine.XR.ARFoundation;

        // Tlačítko Zpět v AR scénách – ukončí AR a vrátí se do menu.
        public class Zpet : MonoBehaviour
        {
            [SerializeField] string sceneMenu = "Menu";

            public void ZpetDoMenu()
            {
                // ukončí AR, aby se při dalším otevření AR scény spustila čistá AR session
                LoaderUtility.Deinitialize();
                SceneManager.LoadScene(sceneMenu);
            }
        }
        ```


Aplikaci znovu sestavíme (*Build and Run*) a&nbsp;vyzkoušíme nad vytištěnou mapou. Když se značka nenajde, zkontrolujeme *Specify Size* a&nbsp;velikost tisku, osvětlení a&nbsp;odlesky papíru.


???+ note "&nbsp;<span style="color:#448aff">Užitečné odkazy</span>"
    - AR Foundation – dokumentace: <https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.4/manual/index.html>
    - AR Foundation – ukázkové projekty: <https://github.com/Unity-Technologies/arfoundation-samples>
    - Zařízení podporující ARCore: <https://developers.google.com/ar/devices>
    - Unity Learn (výukové kurzy zdarma): <https://learn.unity.com/>