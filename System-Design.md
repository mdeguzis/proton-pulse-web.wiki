# System Design

How Proton Pulse works end-to-end: from a user right-clicking a game to launch options being written to Steam.

## The Problem

Getting the right Proton launch options for a game requires:

1. Opening ProtonDB in a browser
2. Manually searching for the game
3. Scrolling through reports - often dozens - to find ones from people with similar hardware
4. Copying the relevant launch string
5. Navigating to Steam -> Library -> right-click -> Properties -> General and pasting it in

Proton Pulse compresses that into: right-click -> select a report -> Apply.

---

## High-Level Flow

```mermaid
flowchart TD
    A([User right-clicks game in library]) --> B[Steam injects context menu\nvia afterPatch on LibraryContextMenu]
    B --> C{ProtonDB Config\nselected?}
    C -- No --> Z([Nothing])
    C -- Yes --> D[pageState updated\ndispatchNavigate fires CustomEvent]
    D --> E[Router.Navigate to /proton-pulse]
    E --> F[ProtonPulsePage mounts or\nreceives navigate event if already mounted]
    F --> G[Manage This Game tab\nactivated with appId + appName]
    G --> H[ConfigureTab starts ProtonDB lookup\nvia fetchNoCors]
    H --> I{Mirror index/year files\nreturn report rows?}
    I -- Yes --> K[Use mirror reports]
    I -- No --> L[Fetch ProtonDB counts.json\nand hashed live detailed report file]
    L --> M{Live detailed reports\nreturn usable rows?}
    M -- Yes --> N[Normalize live reports\ninto CdnReport shape]
    M -- No --> O[Fetch live summary only\nfor diagnostics and truth-check]
    O --> P[Empty state with diagnostics]
    K --> Q[scoreReport called on\neach CdnReport]
    N --> Q
    Q --> R[bucketByGpuTier splits into\nnvidia / amd / other buckets]
    R --> S[Active GPU vendor tab\nshown by default]
    S --> T([User browses ranked\nReportCards])
    T --> U{User selects\na report?}
    U -- No --> T
    U -- Yes --> V[Report highlighted,\nApply button enabled]
    V --> W{Apply clicked?}
    W -- No --> T
    W -- Yes --> X{Game running?}
    X -- Yes --> Y[Toast: Quit your game first]
    X -- No --> AA[SteamClient.Apps.SetAppLaunchOptions\ncalled directly in CEF]
    AA --> AB([Toast: Launch options applied])
```

---

## Entry Points

There are two ways to open the plugin UI:

```mermaid
flowchart LR
    A[Quick Access Sidebar\nManage Configurations button] --> C[ProtonPulsePage\ninitialPage = manage\nno appId]
    B[Game context menu\nProtonDB Config] --> D[ProtonPulsePage\ninitialPage = manage-game\nappId = selected game]
    C --> E[SidebarNavigation\nManage Configurations tab active]
    D --> F[SidebarNavigation\nManage This Game tab active]
```

The sidebar path is for plugin management (reviewing configs, adjusting settings, reading logs). The context menu path is the main user workflow.

---

## Component Ownership

```mermaid
flowchart TD
    subgraph Plugin Entry ["Plugin Entry (index.tsx)"]
        A[routerHook.addRoute\n/proton-pulse -> ProtonPulsePage]
        B[patchGameContextMenu\ninjects ProtonDB Config menu item]
        C[Content component\nManage Configurations sidebar button]
    end

    subgraph UI ["Full-Screen UI (Modal.tsx)"]
        D[ProtonPulsePage\nSidebarNavigation container]
        E[Manage This Game tab\nConfigureTab]
        F[Manage Configurations tab\nManageTab]
        G[Logs / Settings / About tabs]
    end

    subgraph Lib ["Shared Libraries"]
        H[protondb.ts\nmirror + live-detailed + summary fallback]
        I[scoring.ts\nscoreReport + bucketByGpuTier]
        J[settings.ts\nlocalStorage helpers]
        K[pageState.ts\nnavigation state + CustomEvent]
    end

    subgraph Patch ["Context Menu Patch"]
        L[gameContextMenu.tsx\nafterPatch on LibraryContextMenu.render]
    end

    subgraph Python ["Python Backend (main.py)"]
        M[get_system_info\nCPU / GPU / RAM / kernel / distro]
        N[set_log_level\nenables or disables debug log file]
        O[get_log_contents\nreads last 200 lines of plugin.log]
    end

    A --> D
    B --> L
    C --> K
    D --> E & F & G
    E --> H & I
    F --> nothing[ ]
    G --> J & N & O
    L --> K
    D --> M
```

---

## Data Ownership Split

The boundary between Python and TypeScript is strict and intentional.

| Concern | Owner | Why |
|---|---|---|
| System spec detection | Python | Needs `/proc`, `lspci`, `uname` - unavailable in CEF JS |
| ProtonDB HTTP fetching | TypeScript (`fetchNoCors`) | `fetchNoCors` handles mirror lookup, ProtonDB live detailed fallback, and live summary fallback through Decky's WebSocket proxy |
| Scoring and ranking | TypeScript | Pure function - trivially unit-testable without any Steam runtime |
| Applying launch options | TypeScript | `SteamClient.Apps.SetAppLaunchOptions` is a CEF JavaScript-only API |
| Log file access | Python | Disk I/O, log rotation |
| Settings persistence | TypeScript (`localStorage`) | UI preferences don't need Python round-trips |

---

## ProtonDB Lookup Strategy

The report lookup path is intentionally layered:

1. Proton Pulse mirror
2. ProtonDB live detailed reports
3. ProtonDB live summary

Why this order:

- the mirror is the fastest and already normalized to the plugin's preferred report shape
- live detailed fallback covers valid games that are missing from the mirror
- live summary is the final truth-check when detailed rows still cannot be built

This avoids the old failure mode where a game clearly had reports on ProtonDB but the plugin could only say "No reports found."

For the current operational details, confirmed examples like Horizon `2561580`, and the exact diagnostics fields, see [[ProtonDB Data Resolution]].

---

## Re-navigation While UI is Mounted

Steam's router keeps `ProtonPulsePage` mounted between visits. `useState` initial values freeze after first render, so simply updating `pageState` before `Router.Navigate` would have no effect.

The fix is a `CustomEvent` system:

```mermaid
sequenceDiagram
    participant Menu as Context Menu
    participant State as pageState
    participant Window as window
    participant Page as ProtonPulsePage

    Menu->>State: write initialPage, appId, appName
    Menu->>Window: dispatchEvent('proton-pulse:navigate', payload)
    Menu->>Router: Router.Navigate('/proton-pulse')
    Window-->>Page: handler fires (useEffect listener)
    Page->>Page: setAppId / setAppName / setActivePage
    Page->>Page: re-renders with new game context
```

On first mount, `pageState` provides the initial values. On subsequent visits, the `CustomEvent` updates React state directly.

---

## Scoring Model

Each ProtonDB report is scored against the local system using four factors:

| Factor | Points | Condition |
|---|---|---|
| Base rating | 0-60 | platinum=60, gold=48, silver=36, bronze=24, borked=0 |
| Recency bonus | +15 | Report < 90 days old |
| Recency bonus | +5 | Report 90-365 days old |
| Recency penalty | −5 | Report > 365 days old |
| Custom Proton bonus | +10 | Version contains GE, cachyos, tkg, experimental, etc. |
| GPU multiplier | ×1.0 | Report GPU vendor matches system vendor |
| GPU multiplier | ×0.5 | Vendor mismatch |
| GPU multiplier | ×0.75 | Report has no GPU info |

After scoring, reports are sorted descending within each GPU tier bucket (nvidia / amd / other). The UI defaults to the user's own GPU tier.
