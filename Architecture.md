# Architecture

## Tech Stack

- **Frontend & UI Host**: React 19 + Vite 8 + TypeScript 6 (`src/main.tsx`, `src/App.tsx`, `src/components/PhaserGame.tsx`)
- **Routing & Admin UI**: `react-router-dom` 7, Material UI (`@mui/material`, `@emotion/react`, `@emotion/styled`) for the `/login` and `/admin` dashboard
- **Game Engine**: Phaser 4 (2D WebGL/Canvas rendering, scenes, dual cameras, particles, tweens, glow filters)
- **Force Layout**: `d3-force` (dynamic force-directed node positioning managed by `ForceLayoutManager`)
- **Backend API**: Express 5 (`server/index.ts`, executed via `tsx`)
- **Database**: PostgreSQL 17 (`pg` connection pool) storing configuration profiles and JSONB overrides
- **Validation & Schemas**: Zod 4 (shared runtime validation schemas between frontend configs, admin `DynamicForm`, and backend API routes)
- **Authentication & Security**: `express-session` (HTTP-only `admin.sid` cookie), `bcrypt`, `helmet`, `express-rate-limit`, `dotenv`
- **Testing & Quality**: Vitest 5 (`jsdom`, `@testing-library/react`, `vitest-canvas-mock`, `vitest-mock-extended`, `@vitest/coverage-v8`), Playwright (E2E browser tests), ESLint 10
- **Infrastructure & CI/CD**: Docker (`Dockerfile`, `Dockerfile.dev`, `Dockerfile.server`, `compose.yml` running `eliopeli`, `server`, and `db`), GitHub Actions (`.github/workflows/`), OpenShift Kubernetes (`manifests/staging`, `manifests/prod` for both frontend and backend services)

---

## Project Structure

```text
├── server/
│   ├── index.ts                 # Express 5 app setup, middleware, route mounting, DB init
│   ├── db.ts                    # PostgreSQL pool & schema initialization/migrations
│   ├── auth.ts                  # Admin login/logout/session middleware & rate limiting
│   ├── configRoutes.ts          # /api/configs CRUD with Zod validation & default merging
│   ├── profileRoutes.ts         # /api/profiles CRUD, cloning & active profile switching
│   └── utils/deepMerge.ts       # Deep-merge utility for server-side config overrides
├── src/
│   ├── main.tsx                 # Bootstraps runtime configs from /api/configs, mounts React
│   ├── App.tsx                  # React Router routes (/, /login, /admin)
│   ├── api.ts                   # Auth & server health API client helpers
│   ├── admin/
│   │   ├── LoginPage.tsx        # Admin authentication page
│   │   └── AdminPage.tsx        # Profile selector & tabbed config/ecosystem editor
│   ├── components/
│   │   ├── PhaserGame.tsx       # React wrapper mounting/destroying the Phaser instance
│   │   ├── ProtectedRoute.tsx   # Auth guard for /admin routes
│   │   ├── DynamicForm.tsx      # Recursive MUI form generator driven by Zod schemas
│   │   ├── OrganismEditor.tsx   # Editor for organisms, relations, descriptions & wikilinks
│   │   └── admin/               # Admin subviews (ProfileBar, ConfigTab, OrganismsTab)
│   └── game/
│       ├── Game.ts              # Phaser.Game configuration and scene registration
│       ├── config/              # Zod-validated config modules, configRegistry, loadConfigs, configApi
│       ├── scenes/              # Phaser scenes (Game, Menu, Options, Tutorial, Settings, Popup, OrganismInfo, Lightning, GameOver)
│       ├── managers/            # Core game logic, layout, rendering, cursor, glow & random events
│       ├── entities/            # Interactive Phaser GameObjects (Organism, PermanentArrow, UI Buttons)
│       ├── services/            # Stateless/shared helpers (DrawArrow, Relations, PulseSpeed)
│       ├── data/                # Default domain data (organisms, organismRegistry, relations, popupTexts, RandomEvents)
│       ├── types/               # Shared TypeScript types (Connection)
│       └── utils/deepMerge.ts   # Client-side deep-merge helper for config hydration
├── public/assets/               # Organism sprites, broken tree sprites, storm clouds, UI icons, particles
├── tests/                       # Vitest unit/component/server tests & Playwright E2E tests
└── manifests/                   # OpenShift deployment configs (staging & prod, frontend & server)
```

---

## System Architecture

At startup, `main.tsx` fetches the active profile's configuration from the Express backend (`/api/configs`) and hydrates the live TypeScript config objects and ecosystem data in-place before mounting React. React hosts both the Phaser game (`/`) and the MUI Admin Dashboard (`/admin`), which shares the same Zod schemas (`configRegistry.ts`) to edit and persist overrides to PostgreSQL.

```mermaid
flowchart TB
    subgraph Backend["Express 5 Backend (server/)"]
        direction LR
        API["index.ts (Express + Helmet + Session)"]
        Auth["auth.ts (/api/auth)"]
        CfgRoutes["configRoutes.ts (/api/configs)"]
        ProfRoutes["profileRoutes.ts (/api/profiles)"]
        DB[("PostgreSQL (profiles, game_configs)")]
        API --> Auth & CfgRoutes & ProfRoutes
        CfgRoutes & ProfRoutes --> DB
    end

    subgraph React["React Host & Admin Layer (src/)"]
        direction LR
        Main["main.tsx (loadConfigsFromServer)"] --> App["App.tsx (React Router)"]
        App -->|"/"| PG["PhaserGame.tsx"]
        App -->|"/login, /admin"| Admin["AdminPage (ConfigTab, OrganismsTab, ProfileBar)"]
        PG -->|mounts| Game["Game.ts (Phaser.Game)"]
    end

    Main -->|"GET /api/configs"| CfgRoutes
    Admin -->|"CRUD /api/configs, /api/profiles, /api/auth"| API

    subgraph Scenes["Phaser Scenes (src/game/scenes/)"]
        direction LR
        Game --> GS["GameScene (Main)"]
        Game -.->|overlays / states| OtherScenes["Menu | Options | Tutorial | Settings | Popup | OrganismInfo | Lightning | GameOver"]
    end

    subgraph Managers["GameScene Managers (src/game/managers/)"]
        GS --> CM["CameraManager"]
        GS --> SM["ScoreManager"]
        GS --> GM["GlowManager"]
        GS --> OM["OrganismManager"]
        GS --> AM["ArrowManager"]
        GS --> IM["InteractionManager"]
        GS --> ConnM["ConnectionManager"]
        GS --> CurM["CursorManager"]
        GS --> REM["RandomEventManager"]
        AM --> AR["ArrowRenderer"]
        AM --> FLM["ForceLayoutManager (d3-force)"]
        REM --> REEM["RandomEventEffectsManager"]
    end

    subgraph Domain["Entities, Configs, Services & Data"]
        OM -->|spawns| Org["Organism"]
        AR -->|renders| PA["PermanentArrow"]
        AM & IM -->|uses| Services["DrawArrow, Relations & PulseSpeed Services"]
        Scenes & Managers -->|reads| Configs[("config/ (Zod-validated live defaults)")]
        OM & AM & IM & REM -->|reads| Data[("data/ (organisms, relations, popupTexts, RandomEvents)")]
    end
```

---

## Backend & Configuration Persistence

### Database Schema (`server/db.ts`)

- **`profiles`**: Stores configuration profiles (`id`, `name`, `is_active`, `created_at`). A unique partial index enforces that at most one profile is active at a time, and a `default` profile is seeded automatically on startup.
- **`game_configs`**: Stores per-profile JSONB overrides keyed by `(profile_id, domain)` with `ON DELETE CASCADE` referencing `profiles(id)`.

### REST API Endpoints

| Route | Auth | Purpose |
| :--- | :--- | :--- |
| `GET /api/health` | Public | Server health check |
| `POST /api/auth/login` | Public (rate-limited) | Verifies admin password with `bcrypt` and creates an HTTP-only `admin.sid` session |
| `POST /api/auth/logout` | Public | Destroys session and clears `admin.sid` cookie |
| `GET /api/auth/me` | Public | Returns `{ authenticated: boolean }` |
| `GET /api/configs[?profile=<id>]` | Public | Returns all config sections + `ecosystem` merged with DB overrides for the requested or active profile |
| `GET /api/configs/:domain[?profile=<id>]` | Public | Returns a single validated config section |
| `PUT /api/configs/:profileId/:domain` | Admin | Validates payload against Zod schema and upserts override into `game_configs` |
| `DELETE /api/configs/:profileId/:domain` | Admin | Deletes DB override and resets section back to TypeScript defaults |
| `GET /api/profiles` | Admin | Lists all profiles |
| `POST /api/profiles` | Admin | Creates a new profile (optionally cloning configs from an existing profile) |
| `PATCH /api/profiles/:profileId` | Admin | Renames a profile and/or activates it in a transaction |
| `DELETE /api/profiles/:profileId` | Admin | Deletes an inactive, non-default profile |

### Shared Config Registry (`src/game/config/`)

- `configRegistry.ts` registers all Zod schemas and default objects across categories (`camera`, `force`, `glow`, `pulseSpeed`, `interaction`, `organism`, `scene`, `score`, `ui`).
- Both `server/configRoutes.ts` (API validation/merging) and `src/components/admin/ConfigTab.tsx` (auto-generated `DynamicForm` UI) consume `configRegistry.ts`.
- `loadConfigs.ts` hydrates live config objects and mutable ecosystem arrays (`organisms`, `organismDataMap`, `relations`, `popupTexts`) on startup via `loadConfigsFromServer()`, supporting `?profile=<id>` query overrides.

---

## Scene Lifecycle & Navigation

`GameScene` runs the main game world while other Phaser scenes are launched as parallel modal overlays or state transitions.

```mermaid
flowchart LR
    Start([App Start]) --> Hydrate["loadConfigsFromServer()"]
    Hydrate --> GS_Init["GameScene (Paused)"]
    GS_Init -->|launches| Menu["MenuScene"]
    Menu -->|"Start Game" clicked| GS_Play["GameScene (Active)"]

    GS_Play -->|MenuButton clicked| Options["OptionsScene (Top-left Bar)"]
    Options -->|InfoButton clicked| Tutorial["TutorialScene (Overlay)"]
    Options -->|SettingsButton clicked| Settings["SettingsScene (Overlay)"]
    Tutorial & Settings -->|CloseButton| GS_Play

    GS_Play -->|Valid arrow drawn / Arrow clicked in cursor mode| Popup["PopupScene (Overlay)"]
    Popup -->|CloseButton| GS_Play

    GS_Play -->|Organism clicked in cursor mode| OrgInfo["OrganismInfoScene (Overlay)"]
    OrgInfo -->|CloseButton| GS_Play

    GS_Play -->|Lightning random event| Lightning["LightningScene (Pauses GameScene)"]
    Lightning -->|Animation complete| GS_Play

    GS_Play -->|Money reaches 0| GameOver["GameOverScene"]
    GameOver -->|"Try again" clicked| GS_Init
```

---

## Modules

### 1. Managers (`src/game/managers/`)

| Manager | Responsibility |
| :--- | :--- |
| **`ArrowManager`** | Coordinates player arrow selection/drawing, validates connections via `RelationsService`, triggers organism spawning when all current relations are found, and delegates rendering to `ArrowRenderer` and layout to `ForceLayoutManager`. |
| **`ArrowRenderer`** | Manages shared/preview arrow `Graphics` and `PermanentArrow` instances, including bidirectional lane offsets, dirty-state redraws, and pulse animations. |
| **`ForceLayoutManager`** | Encapsulates the **`d3-force` simulation** for dynamic node positioning, spawn coordinates, and viewport padding bounds. |
| **`OrganismManager`** | Spawns and deletes `Organism` entities on the canvas, maintains the active organism map, and computes expected valid connections (`rightConnections`). |
| **`InteractionManager`** | Runs a Breadth-First Search (BFS) `interactionPulse` across connected organisms whenever a new arrow is formed, propagating health (`hp`) changes wave-by-wave. |
| **`ConnectionManager`** | Compares player-created connections against `rightConnections` to check progression and find missing connections for hints. |
| **`CursorManager`** | Manages inspect/cursor mode, allowing players to click arrows (`PopupScene`) or organisms (`OrganismInfoScene`) to view descriptions and links. |
| **`GlowManager`** | Applies and clears visual glow feedback on organisms when their health changes. |
| **`RandomEventManager`** | Schedules periodic random ecological events (e.g., carcass, lightning strike) with configurable delay, interval, probability, and max-per-game cap. |
| **`RandomEventEffectsManager`** | Executes the gameplay effects of triggered random events on organisms and relationships. |
| **`ScoreManager`** | Tracks player money/score (defaults: starts at `1000`, `+10` valid, `-20` wrong, `-100` hint; triggers `GameOverScene` at `0`). |
| **`CameraManager`** | Manages the dual-camera setup: the **main camera** (pan via arrow keys / right-click drag and zoom) and a fixed **UI camera** (HUD buttons and score). |

### 2. Entities (`src/game/entities/`)

- **`Organism`**: Sprite representing a species in the ecosystem. Tracks `hp`, reacts visually to health changes based on `growth_types` (`"grow"` scales sprite size; `"multiply"` spawns/destroys surrounding duplicate sprites), supports Shift-click dragging, and displays hover/hint glow filters.
- **`PermanentArrow`**: Renders established directional connections between organisms (with lateral offset when bidirectional) and animates traveling pulse circles during health propagation (speed controlled by `PulseSpeedService`).
- **UI Buttons** (built on `BaseButtonSprite` and `BaseButtonContainer`):
  - `MenuButton`: Toggles `OptionsScene` in the top-left corner.
  - `InfoButton`: Opens `TutorialScene` from `OptionsScene`.
  - `SettingsButton`: Opens `SettingsScene` from `OptionsScene`.
  - `PulseButton`: Selects pulse animation speed (`slow`, `normal`, `fast`) inside `SettingsScene`.
  - `ArrowButtons`: Green (`+1`) and Red (`-1`) toggle buttons to select the interaction type to draw.
  - `CursorButton`: Toggles cursor/inspect mode via `CursorManager`.
  - `HintButton`: Deducts hint cost via `ScoreManager` and highlights two organisms missing a valid connection.
  - `CloseButton`: Closes overlay scenes (`TutorialScene`, `SettingsScene`, `PopupScene`, `OrganismInfoScene`).

### 3. Services, Data & Types

- **`DrawArrowService`**: Calculates unit vectors, perpendicular lane shifts, and triangle arrowhead geometry for Phaser `Graphics`.
- **`RelationsService`**: Looks up the relation `{ value, mult }` between a source and target organism.
- **`PulseSpeedService`**: Stores and exposes the user-selected pulse animation speed (`slow` / `normal` / `fast`) using `pulseSpeedMultipliers`.
- **`data/`**:
  - `organisms.ts` & `organismRegistry.ts`: Default organism metadata (IDs, names, descriptions, wikilinks, sprite keys, scales, spawn offsets, `growth_types`) and lookup map hydrated from `/api/configs`.
  - `relations.ts`: Directed graph edges defining positive (`1`) and negative (`-1`) ecological relations.
  - `popupTexts.ts`: Educational titles, relation types, and descriptions shown in `PopupScene`.
  - `RandomEvents.ts`: Definitions of random ecological events.
- **`types/Connection.ts`**: Shared `{ from: string, to: string }` type representing directed edges between organisms.

---

## Gameplay (Connecting Two Organisms)

When a player selects an arrow color (green = positive `+1`, red = negative `-1`) and clicks two organisms, the following flow occurs:

```mermaid
sequenceDiagram
    autonumber
    actor Player
    participant AM as ArrowManager
    participant AR as ArrowRenderer
    participant RS as RelationsService
    participant SM as ScoreManager
    participant IM as InteractionManager
    participant GM as GlowManager
    participant CM as ConnectionManager
    participant OM as OrganismManager
    participant FLM as ForceLayoutManager

    Player->>AM: Clicks 1st Organism, then 2nd Organism
    AM->>RS: getRelation(firstId, secondId)

    alt Valid relation & matching arrow color
        AM->>SM: getMoney(+10)
        AM->>AR: Create PermanentArrow & launch PopupScene
        AM->>IM: interactionPulse(target, origin)
        Note over IM: BFS wave propagation updates Organism HP,<br/>scales/multiplies sprites & animates arrow pulses
        IM->>GM: healthChanged(organism, amount, initialHP)
        AM->>CM: checkConnections()
        opt All active connections discovered
            AM->>OM: createOrganism(nextOrganism)
        end
        AM->>FLM: recalculateLayout() (d3-force tick)
    else Invalid relation or wrong arrow color
        AM->>SM: loseMoney(-20)
        opt Money <= 0
            SM->>SM: Pause GameScene & launch GameOverScene
        end
    end
```