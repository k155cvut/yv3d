---
icon: custom/vc-numeric-11-box
title: Cvičení 11
---

# Úvod do Unity. Markerless AR

## [Prezentace](https://drive.google.com/file/d/1xuyMgOikq9qFt2BQKSkunLMV3rC6Awv0/view?usp=sharing){ .md-button .md-button--primary target="_blank" }

## Doporučená literatura

- Mužík, F. (2025): [Augmented Reality as a 3D Land Cover Visualisation Technique](https://doi.org/10.14311/CEJ.2025.01.0003). Stavební Obzor - Civil Engineering Journal, 34(1), 29-41.

- AR Foundation dokumentace: <https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.4/manual/index.html>


``` Použitá verze: Unity 6000.4.0f1 (Unity 6.4), AR Foundation 6.4, Google ARCore XR Plug-in ```

| Část | Obsah | Orientační čas |
|---|---|---|
| Základy Unity | projekt, rozhraní, ukázková scéna, menu, přepínání scén, skripty v&nbsp;C# | 60 min |
| Markerless AR | detekce rovin, umístění a&nbsp;posun krychle a&nbsp;kostela, gesta (Lean Touch) | 50 min |
| Sestavení | aplikace v&nbsp;telefonu | 20 min |

## Co bude potřeba?

- **Unity Hub** a&nbsp;editor **6000.4.0f1** s&nbsp;modulem **Android Build Support** (včetně *OpenJDK* a&nbsp;*Android SDK & NDK Tools*). Modul se doinstaluje v&nbsp;Unity Hub: *Installs* → ⚙ u&nbsp;verze editoru → *Add modules*.
- **Telefon s&nbsp;Androidem**, který podporuje ARCore (seznam: <https://developers.google.com/ar/devices>), USB kabel a&nbsp;zapnuté *Ladění přes USB* v&nbsp;nastavení pro vývojáře.

[kostel.fbx](../assets/cviceni11/kostel.fbx){ .md-button .md-button--primary download="kostel.fbx" }

!!! tip "&nbsp;<span>Testování bez telefonu – XR Simulation</span>"
    AR scény jde vyzkoušet i&nbsp;v&nbsp;editoru. Šablona AR Mobile má zapnutého poskytovatele **XR Simulation** (*Edit > Project Settings > XR Plug-in Management*, záložka pro Windows/Mac/Linux). Po spuštění (*Play*) se kamera pohybuje simulovaným pokojem: pravé tlačítko myši + pohyb = rozhlížení, <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> = chůze, <kbd>Q</kbd> / <kbd>E</kbd> = dolů / nahoru. Prostředí se vybírá v&nbsp;okně *Window > XR > AR Foundation > XR Environment*.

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
- šablona obsahuje balíčky AR Foundation, ARCore XR Plug-in, ARKit XR Plug-in, XR Interaction Toolkit (XRI) a&nbsp;nastavený Universal Render Pipeline (URP) a&nbsp;ukázkovou scénu `Assets/Scenes/SampleScene`
- přepnutí platformy: *File > Build Profiles* → **Android** → *Switch Platform*
- v&nbsp;okně *Project* vytvoříme ve složce `Assets` složky `Models`, `Prefabs` a `Scripts` a&nbsp;do `Models` přetáhneme `kostel.fbx`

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

### 2) Ukázková scéna šablony

- otevřeme `Assets/Scenes/SampleScene`, spustíme *Play* a&nbsp;v&nbsp;simulovaném pokoji si prohlédneme, jak AR scéna vypadá: kamera se pohybuje prostorem a&nbsp;na podlaze a&nbsp;stolech se postupně objevují nalezené **roviny**
- v&nbsp;*Hierarchy* si všimneme dvou objektů, které má každá AR scéna: **AR Session** (spouští AR) a&nbsp;**XR Origin** (počátek AR souřadnic s&nbsp;kamerou) – stejné objekty si v&nbsp;kroku 6 vytvoříme ve vlastní scéně

<figure markdown>
![](../assets/cviceni11/krok2.png){ width="800" }
    <figcaption>Ukázková scéna šablony AR Mobile</figcaption>
</figure>

### 3) Menu s&nbsp;tlačítky

- *File > New Scene* → šablona **Basic (URP)** → uložit jako `Assets/Scenes/Menu`
- tlačítko: *GameObject > UI (Canvas) > Button - TextMeshPro* (při prvním použití Unity nabídne *Import TMP Essentials* → potvrdíme); spolu s&nbsp;tlačítkem vznikne **Canvas** a&nbsp;**EventSystem**
- vytvoříme tlačítko **Markerless AR** a&nbsp;nadpis *GameObject > UI (Canvas) > Text - TextMeshPro*
- na Canvasu v&nbsp;komponentě *Canvas Scaler* nastavíme *UI Scale Mode* = **Scale With Screen Size** (referenční rozlišení např. 1080 × 1920), aby menu vypadalo stejně na všech telefonech
- v `Assets/Scripts` vytvoříme skript *Create > Scripting > MonoBehaviour Script* s&nbsp;názvem `Menu` (název souboru = název třídy)
- prázdný objekt *GameObject > Create Empty* pojmenujeme `MenuComponent` a&nbsp;přetáhneme na něj skript
- u&nbsp;tlačítka v&nbsp;komponentě *Button* → *On Click ()* → **+** → přetáhneme `MenuComponent` → vybereme funkci `Menu → OtevritMarkerlessAR()`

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
    }
    ```

Po spuštění (*Play*) a&nbsp;kliknutí na tlačítko se v&nbsp;okně *Console* objeví zpráva.

<figure markdown>
![](../assets/cviceni11/krok3.png){ width="800" }
    <figcaption>Menu a&nbsp;přiřazení funkce tlačítku (On Click)</figcaption>
</figure>

??? note "&nbsp;<span style="color:#448aff">Stav kódu po dokončení kroku 3) Menu s tlačítky</span>"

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
        }
        ```


### 4) Přepínání scén

- vytvoříme druhou scénu *File > New Scene* → **Basic (URP)** → uložit jako `Assets/Scenes/MarkerlessAR`
- scény přidáme do sestavení: *File > Build Profiles* → *Scene List* → **Add Open Scenes** nebo přetažením scén `Menu` a `MarkerlessAR` z&nbsp;okna *Project*; **scéna `Menu` musí být první** (index 0), spouští se jako první; `SampleScene` ze seznamu odebereme
- funkce `SceneManager.LoadScene` načte scénu podle názvu; `LoaderUtility` spustí a&nbsp;ukončí AR – bez toho by se AR po návratu do menu a&nbsp;opětovném otevření AR scény nemusela znovu rozběhnout
- do menu přidáme tlačítko **Ukončit** (funkce `Menu → Ukoncit()`) – v&nbsp;editoru se aplikace neukončí, funguje až v&nbsp;telefonu
- ve scéně `MarkerlessAR` přidáme tlačítko **Zpět** (*GameObject > UI (Canvas) > Button - TextMeshPro*) a&nbsp;umístíme ho do levého horního rohu (*Rect Transform* → *Anchor Presets* → vlevo nahoře); na Canvasu nastavíme *Canvas Scaler* stejně jako v&nbsp;menu
- na tlačítko přidáme skript `Zpet` a&nbsp;v&nbsp;*On Click ()* vybereme samotné tlačítko → `Zpet → ZpetDoMenu()`

Upravený skript `Menu` – nové řádky jsou zvýrazněné:

=== "Menu.cs"

    ``` csharp hl_lines="2-3 9-10 15 18-22 24-29"
    using UnityEngine;
    using UnityEngine.SceneManagement;
    using UnityEngine.XR.ARFoundation;

    // Ovládání hlavního menu aplikace.
    // Metody jsou veřejné (public), aby je šlo v Inspectoru přiřadit tlačítkům (On Click).
    public class Menu : MonoBehaviour
    {
        // názvy scén musí odpovídat souborům scén a scény musí být v Build Profiles → Scene List
        [SerializeField] string sceneMarkerless = "MarkerlessAR";

        public void OtevritMarkerlessAR()
        {
            Debug.Log("Kliknuto na tlačítko Markerless AR");
            OtevritARScenu(sceneMarkerless);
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

Nový skript `Zpet`:

=== "Zpet.cs"

    ``` csharp
    using UnityEngine;
    using UnityEngine.SceneManagement;
    using UnityEngine.XR.ARFoundation;

    // Tlačítko Zpět v AR scéně – ukončí AR a vrátí se do menu.
    // Skript dáme přímo na tlačítko a v On Click vybereme Zpet → ZpetDoMenu().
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

??? note "&nbsp;<span style="color:#448aff">Stav kódu po dokončení kroku 4) Přepínání scén</span>"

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

            public void OtevritMarkerlessAR()
            {
                Debug.Log("Kliknuto na tlačítko Markerless AR");
                OtevritARScenu(sceneMarkerless);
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

        // Tlačítko Zpět v AR scéně – ukončí AR a vrátí se do menu.
        // Skript dáme přímo na tlačítko a v On Click vybereme Zpet → ZpetDoMenu().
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


### 5) Skripty v&nbsp;C# – životní cyklus

Každý skript odvozený od `MonoBehaviour` může obsahovat metody, které Unity volá samo v&nbsp;určitém okamžiku:

| Metoda | Kdy se volá | Typické použití |
|---|---|---|
| `Awake()` | jako první, hned po vytvoření objektu | získání odkazů na vlastní komponenty |
| `OnEnable()` | při každém zapnutí objektu nebo skriptu | přihlášení k&nbsp;událostem |
| `Start()` | jednou, před prvním `Update()`, po všech `Awake()` | nastavení závislé na jiných objektech |
| `Update()` | každý snímek (30–60× za sekundu) | vstupy uživatele, pohyb |
| `OnDisable()` | při vypnutí objektu nebo skriptu | odhlášení od událostí |

Proměnné označené `[SerializeField]` (nebo `public`) se zobrazí v&nbsp;Inspectoru a&nbsp;lze je měnit bez úpravy kódu.

- do scény `MarkerlessAR` přetáhneme `kostel.fbx` z `Assets/Models`, nastavíme *Scale* **0,1** (kostel bude vysoký asi 4,5 m) a&nbsp;umístíme ho tak, aby byl vidět v&nbsp;okně *Game*
- vytvoříme skript `Otaceni` a&nbsp;přidáme ho kostelu (*Add Component* nebo přetažením)
- po spuštění se kostel otáčí a&nbsp;v&nbsp;*Console* vidíme pořadí volání metod; při vypnutí objektu v&nbsp;Inspectoru (zaškrtávátko u&nbsp;názvu) se zavolá `OnDisable`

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

??? note "&nbsp;<span style="color:#448aff">Stav kódu po dokončení kroku 5) Skripty v C# – životní cyklus</span>"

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

            public void OtevritMarkerlessAR()
            {
                Debug.Log("Kliknuto na tlačítko Markerless AR");
                OtevritARScenu(sceneMarkerless);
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

        // Tlačítko Zpět v AR scéně – ukončí AR a vrátí se do menu.
        // Skript dáme přímo na tlačítko a v On Click vybereme Zpet → ZpetDoMenu().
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

**Markerless AR** nepotřebuje žádnou značku. Telefon z&nbsp;obrazu kamery a&nbsp;pohybových senzorů průběžně počítá svou polohu a&nbsp;hledá v&nbsp;okolí vodorovné a&nbsp;svislé **roviny**. Na ně pak klepnutím postavíme objekt.

### 6) Detekce rovin

- ve scéně `MarkerlessAR` smažeme **Main Camera** (AR má vlastní kameru) a&nbsp;kostel z&nbsp;kroku 5
- pravým tlačítkem v&nbsp;*Hierarchy*: **XR > AR Session** a&nbsp;**XR > XR Origin (Mobile AR)**
- na **XR Origin** přidáme komponenty **AR Plane Manager** (hledání rovin) a&nbsp;**AR Raycast Manager** (průsečík paprsku z&nbsp;místa dotyku s&nbsp;rovinou)
- vzhled rovin: *GameObject > XR > AR Default Plane* → objekt přetáhneme do složky `Prefabs` (vznikne prefab) a&nbsp;ze scény ho smažeme → prefab přiřadíme do *AR Plane Manager → Plane Prefab*
- *Play*: v&nbsp;simulovaném pokoji se po chvíli rozhlížení (pravé tlačítko myši + <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd>) zobrazí nalezené roviny

<figure markdown>
![](../assets/cviceni11/krok6.png){ width="800" }
    <figcaption>Scéna MarkerlessAR: AR Session a&nbsp;XR Origin s&nbsp;AR Plane Managerem a&nbsp;AR Raycast Managerem</figcaption>
</figure>

### 7) Krychle na rovině

- krychle: *GameObject > 3D Object > Cube*, *Scale* **0,1** (hrana 10 cm), přetáhneme do `Prefabs` a&nbsp;ze scény smažeme
- skript `UmisteniObjektu` přidáme na **XR Origin** a&nbsp;do pole *Prefab* přetáhneme prefab `Cube`
- první dotyk na rovinu postaví krychli, tažením jedním prstem ji posouváme po rovině; ve scéně je vždy jen jedna krychle
- v&nbsp;editoru klikneme levým tlačítkem myši do roviny v&nbsp;okně *Game* a&nbsp;tažením se stisknutým tlačítkem krychli posouváme (pravé tlačítko myši slouží k&nbsp;rozhlížení)

=== "UmisteniObjektu.cs"

    ``` csharp
    using System.Collections.Generic;
    using UnityEngine;
    using UnityEngine.InputSystem;
    using UnityEngine.InputSystem.EnhancedTouch;
    using UnityEngine.XR.ARFoundation;
    using UnityEngine.XR.ARSubsystems;
    using Touch = UnityEngine.InputSystem.EnhancedTouch.Touch;

    // Prvním dotykem na rovinu vytvoří objekt z prefabu, tažením jedním prstem ho posouvá po rovině.
    // Skript patří na XR Origin (tam je komponenta AR Raycast Manager).
    public class UmisteniObjektu : MonoBehaviour
    {
        [SerializeField] GameObject prefab;   // co se má vytvořit (krychle, později kostel)

        ARRaycastManager raycastManager;
        List<ARRaycastHit> zasahy = new List<ARRaycastHit>();
        GameObject objekt;   // jediná kopie objektu ve scéně

        void Awake()
        {
            raycastManager = GetComponent<ARRaycastManager>();
        }

        void OnEnable()
        {
            EnhancedTouchSupport.Enable();
        }

        void OnDisable()
        {
            EnhancedTouchSupport.Disable();
        }

        void Update()
        {
            if (!Dotyk(out Vector2 bod)) return;

            // paprsek z místa dotyku – průsečík s nalezenou rovinou
            if (!raycastManager.Raycast(bod, zasahy, TrackableType.PlaneWithinPolygon)) return;
            Pose poloha = zasahy[0].pose;

            if (objekt == null)
                objekt = Instantiate(prefab, poloha.position, poloha.rotation);   // první dotyk: posadit
            else
                objekt.transform.position = poloha.position;                      // další dotyky: posunout
        }

        // Vrátí true, když se obrazovky dotýká právě jeden prst (v editoru je stisknuté levé tlačítko myši).
        bool Dotyk(out Vector2 bod)
        {
            bod = Vector2.zero;

            // telefon: právě jeden prst
            if (Touch.activeTouches.Count == 1)
            {
                bod = Touch.activeTouches[0].screenPosition;
                return true;
            }

            // editor: držené levé tlačítko myši
            if (Mouse.current != null && Mouse.current.leftButton.isPressed)
            {
                bod = Mouse.current.position.ReadValue();
                return true;
            }
            return false;
        }
    }
    ```

??? note "&nbsp;<span style="color:#448aff">Stav kódu po dokončení kroku 7) Krychle na rovině</span>"

    === "UmisteniObjektu.cs"

        ``` csharp
        using System.Collections.Generic;
        using UnityEngine;
        using UnityEngine.InputSystem;
        using UnityEngine.InputSystem.EnhancedTouch;
        using UnityEngine.XR.ARFoundation;
        using UnityEngine.XR.ARSubsystems;
        using Touch = UnityEngine.InputSystem.EnhancedTouch.Touch;

        // Prvním dotykem na rovinu vytvoří objekt z prefabu, tažením jedním prstem ho posouvá po rovině.
        // Skript patří na XR Origin (tam je komponenta AR Raycast Manager).
        public class UmisteniObjektu : MonoBehaviour
        {
            [SerializeField] GameObject prefab;   // co se má vytvořit (krychle, později kostel)

            ARRaycastManager raycastManager;
            List<ARRaycastHit> zasahy = new List<ARRaycastHit>();
            GameObject objekt;   // jediná kopie objektu ve scéně

            void Awake()
            {
                raycastManager = GetComponent<ARRaycastManager>();
            }

            void OnEnable()
            {
                EnhancedTouchSupport.Enable();
            }

            void OnDisable()
            {
                EnhancedTouchSupport.Disable();
            }

            void Update()
            {
                if (!Dotyk(out Vector2 bod)) return;

                // paprsek z místa dotyku – průsečík s nalezenou rovinou
                if (!raycastManager.Raycast(bod, zasahy, TrackableType.PlaneWithinPolygon)) return;
                Pose poloha = zasahy[0].pose;

                if (objekt == null)
                    objekt = Instantiate(prefab, poloha.position, poloha.rotation);   // první dotyk: posadit
                else
                    objekt.transform.position = poloha.position;                      // další dotyky: posunout
            }

            // Vrátí true, když se obrazovky dotýká právě jeden prst (v editoru je stisknuté levé tlačítko myši).
            bool Dotyk(out Vector2 bod)
            {
                bod = Vector2.zero;

                // telefon: právě jeden prst
                if (Touch.activeTouches.Count == 1)
                {
                    bod = Touch.activeTouches[0].screenPosition;
                    return true;
                }

                // editor: držené levé tlačítko myši
                if (Mouse.current != null && Mouse.current.leftButton.isPressed)
                {
                    bod = Mouse.current.position.ReadValue();
                    return true;
                }
                return false;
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

            public void OtevritMarkerlessAR()
            {
                Debug.Log("Kliknuto na tlačítko Markerless AR");
                OtevritARScenu(sceneMarkerless);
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

        // Tlačítko Zpět v AR scéně – ukončí AR a vrátí se do menu.
        // Skript dáme přímo na tlačítko a v On Click vybereme Zpet → ZpetDoMenu().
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


### 8) Kostel místo krychle

- `kostel.fbx` přetáhneme do scény, nastavíme *Scale* **0,01** (kostel bude vysoký asi 45 cm), přetáhneme ho do `Prefabs` jako `KostelAR` a&nbsp;ze scény smažeme
- na **XR Origin** v&nbsp;komponentě *Umisteni Objektu* vyměníme v&nbsp;poli *Prefab* krychli za `KostelAR` – skript se nemění

<figure markdown>
![](../assets/cviceni11/krok8.png){ width="800" }
    <figcaption>Zobrazení kostela</figcaption>
</figure>

### 9) Velikost a&nbsp;otočení gesty (Lean Touch)

Gesta dvěma prsty přidáme bezplatným doplňkem **Lean Touch** z&nbsp;Asset Storu.

- na stránce <https://assetstore.unity.com/packages/tools/input-management/lean-touch-30111> klikneme na **Add to My Assets**, v&nbsp;Unity *Window > Package Manager* → *My Assets* → **Lean Touch** → *Download* a&nbsp;*Import*
- do scény přidáme *GameObject > Lean > Touch* (objekt `LeanTouch` zpracovává dotyky)
- otevřeme prefab `KostelAR` (dvojklik) a&nbsp;přidáme mu komponenty:
    - **Lean Pinch Scale** – roztažení a&nbsp;stažení dvou prstů mění velikost
    - **Lean Twist Rotate Axis** – otočení dvou prstů otáčí kostel; *Axis* nastavíme na **0; -1; 0** (svislá osa)
- v&nbsp;obou komponentách v&nbsp;části *Use* nastavíme *Required Finger Count* na **2**, aby gesto reagovalo jen na dva prsty
- gesta dvěma prsty v&nbsp;editoru nejdou vyzkoušet – zkusíme je až v&nbsp;telefonu (krok 10)

<figure markdown>
![](../assets/cviceni11/krok9.png){ width="800" }
    <figcaption>Prefab KostelAR s&nbsp;komponentami Lean Pinch Scale a&nbsp;Lean Twist Rotate Axis</figcaption>
</figure>

### 10) Sestavení aplikace do telefonu

- v&nbsp;telefonu zapneme režim pro vývojáře (7× klepnout na *Číslo sestavení* v&nbsp;informacích o&nbsp;telefonu) a&nbsp;v&nbsp;něm *Ladění přes USB*; telefon připojíme kabelem a&nbsp;povolíme ladění z&nbsp;počítače
- *File > Build Profiles* → **Android** → v&nbsp;*Scene List* zkontrolujeme pořadí scén (`Menu`, `MarkerlessAR`)
- *Edit > Project Settings > Player* → *Company Name*, *Product Name* (název aplikace v&nbsp;telefonu)
- v&nbsp;*Build Profiles* vybereme telefon v&nbsp;*Run Device* a&nbsp;klikneme na **Build and Run**; Unity vytvoří soubor `.apk` a&nbsp;nainstaluje ho 

<figure markdown>
![](../assets/cviceni11/krok10.jpg){ width="400" }
    <figcaption>Zobrazení kostela ve vytvořené aplikaci.</figcaption>
</figure>

!!! tip "&nbsp;<span>Když aplikace nefunguje</span>"
    - černá obrazovka místo kamery → aplikace nemá povolený přístup ke kameře, nebo chybí ARCore (*Google Play Services for AR* z&nbsp;Obchodu Play)
    - objekt se nepostaví → rovina ještě nebyla nalezena; pomalu pohybujte telefonem nad texturovaným povrchem (stůl s&nbsp;předměty, koberec)
    - gesta nereagují → ve scéně chybí objekt `LeanTouch` (*GameObject > Lean > Touch*)
    - chyby v&nbsp;nastavení AR (verze Androidu, grafické API) ukáže *Edit > Project Settings > XR Plug-in Management > Project Validation* – tlačítkem **Fix All** je opravíme
    - výpisy `Debug.Log` z&nbsp;telefonu zobrazí balíček *Android Logcat* (*Window > Analysis > Android Logcat*)


???+ note "&nbsp;<span style="color:#448aff">Užitečné odkazy</span>"
    - AR Foundation – ukázkové projekty: <https://github.com/Unity-Technologies/arfoundation-samples>
    - Zařízení podporující ARCore: <https://developers.google.com/ar/devices>
    - Unity Learn (výukové kurzy zdarma): <https://learn.unity.com/>