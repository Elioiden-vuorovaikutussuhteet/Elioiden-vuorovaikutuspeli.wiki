# Architecture

## Tech Stack

- **Frontend & UI Host**: React 19 + Vite 8 + TypeScript 6 (`src/main.tsx`, `src/App.tsx`, `src/components/PhaserGame.tsx`)
- **Routing & Admin UI**: `react-router-dom` 7, Material UI 9 (`@mui/material`, `@emotion/react`, `@emotion/styled`) for the `/login` and `/admin` dashboard
- **Game Engine**: Phaser 4 (2D WebGL/Canvas rendering, scenes, dual cameras, particles, tweens, spritesheet animations, glow filters)
- **Force Layout**: `d3-force` (dynamic force-directed node positioning managed by `ForceLayoutManager`)
- **Backend API**: Express 5 (`server/index.ts`, executed via `tsx`)
- **Database**: PostgreSQL 17 (`pg` connection pool with configurable SSL/CA verification and query/statement timeouts) storing configuration profiles, JSONB overrides, and uploaded organism images (`BYTEA`)
- **Validation & Schemas**: Zod 4 (shared runtime validation schemas between frontend configs, admin `DynamicForm`, and backend API routes)
- **Image Uploads**: `multer` (in-memory multipart uploads, 5 MB limit) + `file-type` (magic-byte MIME verification for PNG/JPEG/WebP)
- **Authentication & Security**: `express-session` (HTTP-only `sameSite: "strict"` `admin.sid` cookie), `bcrypt`, `helmet`, `express-rate-limit`, `dotenv`, production startup secret validation
- **Testing & Quality**: Vitest 5 (`jsdom`, `@testing-library/react`, `vitest-canvas-mock`, `vitest-mock-extended`, `@vitest/coverage-v8`), Playwright (E2E browser tests), ESLint 10
- **Infrastructure & CI/CD**: Docker (`Dockerfile.frontend`, `Dockerfile.dev`, `Dockerfile.server`, `compose.yml` running `eliopeli`, `server`, and `db`), GitHub Actions (`.github/workflows/`), OpenShift Kubernetes (`manifests/staging`, `manifests/prod` for both frontend and backend services)

---

## Project Structure

```text
├── server/
│   ├── index.ts                 # Express 5 app setup, env hardening, middleware, route mounting, DB init
│   ├── env.ts                   # Loads server/.env via dotenv
│   ├── db.ts                    # PostgreSQL pool (SSL/timeouts) & schema initialization/migrations
│   ├── auth.ts                  # Admin login/logout/session middleware & rate limiting
│   ├── configRoutes.ts          # /api/configs CRUD with Zod validation, default merging & image pruning
│   ├── profileRoutes.ts         # /api/profiles CRUD, config/image cloning & active profile switching
│   ├── imageRoutes.ts           # /api/images upload (multer + file-type), serving & orphan pruning
│   └── utils/deepMerge.ts       # Deep-merge utility for server-side config overrides
├── src/
│   ├── main.tsx                 # Bootstraps runtime configs from /api/configs, mounts React
│   ├── App.tsx                  # React Router routes (/, /login, /admin)
│   ├── api.ts                   # Auth & server health API client helpers
│   ├── admin/
│   │   ├── LoginPage.tsx        # Admin authentication page
│   │   └── AdminPage.tsx        # Profile selector, unsaved-change guard & tabbed config/ecosystem editor
│   ├── components/
│   │   ├── PhaserGame.tsx       # React wrapper mounting/destroying the Phaser instance
│   │   ├── ProtectedRoute.tsx   # Auth guard for /admin routes
│   │   ├── DynamicForm.tsx      # Recursive MUI form generator driven by Zod schemas
│   │   ├── BuildDefaults.tsx    # Generates empty default objects from Zod object schemas
│   │   ├── OrganismEditor.tsx   # Editor for organisms, relations, descriptions & wikilinks
│   │   ├── AddOrganismForm.tsx  # Form for creating new organisms in a profile
│   │   ├── AddRelation.tsx      # Form for adding ecological relations and popup texts
│   │   └── admin/               # Admin subviews (ProfileBar, ConfigTab, OrganismsTab, OrganismImageUpload)
│   └── game/
│       ├── Game.ts              # Phaser.Game configuration and scene registration
│       ├── animations/          # Phaser spritesheet animation definitions (gazelleAnimations)
│       ├── config/              # Zod-validated config modules, configRegistry, loadConfigs, configApi
│       ├── scenes/              # Phaser scenes (Game, Menu, Options, Tutorial, Settings, Popup, OrganismInfo, Lightning, Squirrel, Gazelle, GameOver, End)
│       ├── managers/            # Core game logic, layout, rendering, cursor, glow & random events
│       ├── entities/            # Interactive Phaser GameObjects (Organism, PermanentArrow, UI Buttons)
│       ├── services/            # Stateless/shared helpers (DrawArrow, Relations, PulseSpeed)
│       ├── data/                # Default domain data (organisms, organismRegistry, relations, popupTexts, RandomEvents)
│       ├── types/               # Shared TypeScript types (Connection)
│       └── utils/               # Client helpers (deepMerge for config hydration, overlayResize for viewport fitting)
├── public/assets/               # Organism sprites, broken sprites, storm clouds, squirrel, gazelle spritesheets, UI icons, particles
├── tests/                       # Vitest unit/component/server tests & Playwright E2E tests
└── manifests/                   # OpenShift deployment configs (staging & prod, frontend & server)
```

---

## System Architecture

At startup, `main.tsx` fetches the active profile's configuration from the Express backend (`/api/configs`) and hydrates the live TypeScript config objects and ecosystem data in-place before mounting React. React hosts both the Phaser game (`/`) and the MUI Admin Dashboard (`/admin`), which shares the same Zod schemas (`configRegistry.ts`) to edit and persist overrides and custom organism images to PostgreSQL. During `GameScene.preload()`, any custom `/api/images/<id>` textures referenced by the profile's organisms are loaded dynamically from the backend.

```mermaid
flowchart TB
    subgraph Backend["Express 5 Backend (server/)"]
        direction LR
        API["index.ts (Express + Helmet + Session)"]
        Auth["auth.ts (/api/auth)"]
        CfgRoutes["configRoutes.ts (/api/configs)"]
        ProfRoutes["profileRoutes.ts (/api/profiles)"]
        ImgRoutes["imageRoutes.ts (/api/images)"]
        DB[("PostgreSQL (profiles, game_configs, profile_images)")]
        API --> Auth & CfgRoutes & ProfRoutes & ImgRoutes
        CfgRoutes & ProfRoutes & ImgRoutes --> DB
    end

    subgraph React["React Host & Admin Layer (src/)"]
        direction LR
        Main["main.tsx (loadConfigsFromServer)"] --> App["App.tsx (React Router)"]
        App -->|"/"| PG["PhaserGame.tsx"]
        App -->|"/login, /admin"| Admin["AdminPage (ConfigTab, OrganismsTab, ProfileBar, ImageUpload)"]
        PG -->|mounts| Game["Game.ts (Phaser.Game)"]
    end

    Main -->|"GET /api/configs"| CfgRoutes
    Game -->|"GET /api/images/:id"| ImgRoutes
    Admin -->|"CRUD /api/configs, /api/profiles, /api/images, /api/auth"| API

    subgraph Scenes["Phaser Scenes (src/game/scenes/)"]
        direction LR
        Game --> GS["GameScene (Main)"]
        Game -.->|overlays / states| OtherScenes["Menu | Options | Tutorial | Settings | Popup | OrganismInfo | Lightning | Squirrel | Gazelle | GameOver | End"]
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

- **`profiles`**: Stores configuration profiles (`id`, `name`, `is_active`, `created_at`). A unique partial index enforces that at most one profile is active at a time. A read-only `default` profile is seeded automatically on startup and its DB overrides are cleared on boot so it always reflects the TypeScript defaults.
- **`game_configs`**: Stores per-profile JSONB overrides keyed by `(profile_id, domain)` with `ON DELETE CASCADE` referencing `profiles(id)`.
- **`profile_images`**: Stores uploaded custom organism images (`id`, `profile_id`, `mime_type`, `data BYTEA`, `created_at`) indexed by `profile_id` with `ON DELETE CASCADE` referencing `profiles(id)`.

### Security & Runtime Hardening (`server/index.ts`, `server/db.ts`, `server/auth.ts`)

- Production startup requires `DATABASE_URL`, `ADMIN_PASSWORD_HASH`, and a `SESSION_SECRET` of at least 32 characters (local dev falls back to generated/dev defaults).
- PostgreSQL connections parse `sslmode` (`require`, `verify-ca`, `verify-full`) with optional `PGSSLROOTCERT` CA validation, bounded pool size (`max: 10`), and connection/statement/query timeouts.
- Sessions use `httpOnly`, `sameSite: "strict"`, and `secure` (in production) cookies behind `trust proxy`, with rate limiting on `/api/auth/login`.
- The `default` profile is read-only across config, profile rename/delete, and image upload routes (`403` / `400`).

### REST API Endpoints

| Route | Auth | Purpose |
| :--- | :--- | :--- |
| `GET /api/health` | Public | Server health check |
| `GET /api/hello` | Admin | Verifies admin session status |
| `POST /api/auth/login` | Public (rate-limited) | Verifies admin password with `bcrypt`, regenerates session, and sets HTTP-only `admin.sid` cookie |
| `POST /api/auth/logout` | Public | Destroys session and clears `admin.sid` cookie |
| `GET /api/auth/me` | Public | Returns `{ authenticated: boolean }` (`Cache-Control: no-store`) |
| `GET /api/configs[?profile=<id>]` | Public | Returns all config sections + `ecosystem` merged with DB overrides for the requested or active profile |
| `GET /api/configs/:domain[?profile=<id>]` | Public | Returns a single validated config section |
| `PUT /api/configs/:profileId/:domain` | Admin | Validates payload against Zod schema and upserts override into `game_configs` (rejects `default`; prunes unused `profile_images` when updating `ecosystem`) |
| `DELETE /api/configs/:profileId/:domain` | Admin | Deletes DB override and resets section back to TypeScript defaults (rejects `default`; prunes unused `profile_images` when resetting `ecosystem`) |
| `GET /api/profiles` | Admin | Lists all profiles |
| `POST /api/profiles` | Admin | Creates a new profile; when `cloneFrom` is provided, clones both `game_configs` and `profile_images` (minting new UUIDs and rewriting `/api/images/<uuid>` URLs) |
| `PATCH /api/profiles/:profileId` | Admin | Renames a non-default profile and/or activates a profile in a transaction |
| `DELETE /api/profiles/:profileId` | Admin | Deletes an inactive, non-default profile (cascades configs and images) |
| `POST /api/images/:profileId` | Admin | Uploads a custom organism image (PNG/JPEG/WebP, ≤ 5 MB, verified via `file-type` magic bytes) into `profile_images` and returns `{ id, url }` (rejects `default`) |
| `GET /api/images/:id` | Public | Serves an uploaded image by UUID with immutable `Cache-Control`, `X-Content-Type-Options: nosniff`, and sandboxed CSP |

### Shared Config Registry (`src/game/config/`)

- `configRegistry.ts` registers all Zod schemas and default objects across categories: `game`, `camera`, `force`, `glow`, `pulseSpeed`, `spawnOrder`, `randomEvents`, `interaction`, `organism`, `scene` (`game`, `menu`, `tutorial`, `gameOver`, `end`, `popup`, `organismInfo`, `lightning`, `squirrel`, `gazelle`), `score`, and `ui`.
- Both `server/configRoutes.ts` (API validation/merging) and `src/components/admin/ConfigTab.tsx` (auto-generated `DynamicForm` UI) consume `configRegistry.ts`.
- `loadConfigs.ts` hydrates live config objects and mutable ecosystem arrays (`organisms`, `organismDataMap`, `relations`, `popupTexts`) on startup via `loadConfigsFromServer()`, supporting `?profile=<id>` query overrides.

---

## Scene Lifecycle & Navigation

`GameScene` runs the main game world (with responsive HUD layout on viewport resize) while other Phaser scenes are launched as parallel modal overlays or state transitions. Overlay scenes use `bindOverlayResize()` (`src/game/utils/overlayResize.ts`) to fit within smaller or resized viewports.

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

    GS_Play -->|Random event triggered| EventScenes["LightningScene / SquirrelScene / GazelleScene (Pauses GameScene)"]
    EventScenes -->|Animation complete| GS_Play

    GS_Play -->|All organisms & connections found| End["EndScene (Pauses GameScene)"]
    End -->|Continue / Back| GS_Play
    End -->|Restart| GS_Init

    GS_Play -->|Money reaches 0| GameOver["GameOverScene"]
    GameOver -->|"Try again" clicked| GS_Init
```

---

## Modules

### 1. Managers (`src/game/managers/`)

| Manager | Responsibility |
| :--- | :--- |
| **`ArrowManager`** | Coordinates player arrow selection/drawing, validates connections via `RelationsService`, spawns organisms according to `spawnOrder` when all current relations are found, invokes `onGameComplete` to launch `EndScene` when the ecosystem is complete, plays random event pulses, and delegates rendering to `ArrowRenderer` and layout to `ForceLayoutManager`. |
| **`ArrowRenderer`** | Manages shared/preview arrow `Graphics` and `PermanentArrow` instances, including bidirectional lane offsets, dirty-state redraws, and pulse animations. |
| **`ForceLayoutManager`** | Encapsulates the **`d3-force` simulation** for dynamic node positioning, spawn coordinates, and viewport padding bounds. |
| **`OrganismManager`** | Spawns and deletes `Organism` entities on the canvas, maintains the active organism map, and computes expected valid connections (`rightConnections`). |
| **`InteractionManager`** | Runs a Breadth-First Search (BFS) `interactionPulse` across connected organisms whenever a new arrow is formed (or a random event triggers), propagating health (`hp`) changes wave-by-wave. |
| **`ConnectionManager`** | Compares player-created connections against `rightConnections` to check progression and find missing connections for hints. |
| **`CursorManager`** | Manages inspect/cursor mode, allowing players to click arrows (`PopupScene`) or organisms (`OrganismInfoScene`) to view descriptions and links. |
| **`GlowManager`** | Applies and clears visual glow feedback on organisms when their health changes. |
| **`RandomEventManager`** | Schedules periodic weighted-random ecological events (`lightningStrike`, `squirrel`, `carcass`) with configurable delay, interval, probability, and per-event/per-game caps. Automatically pauses and resumes with browser tab visibility (`Phaser.Core.Events.HIDDEN` / `VISIBLE`) and stops on game over/completion. |
| **`RandomEventEffectsManager`** | Applies direct health damage/heal effects of random events to target organisms. |
| **`ScoreManager`** | Tracks player money/score (defaults: starts at `1000`, `+50` valid, `-100` wrong, `-100` hint; triggers `GameOverScene` at `0`) and adapts its HUD layout for compact viewports (`setLayout` / `resetLayout`). |
| **`CameraManager`** | Manages the dual-camera setup: the **main camera** (pan via arrow keys / right-click drag and zoom) and a fixed **UI camera** (HUD buttons and score). |

### 2. Entities & Animations (`src/game/entities/`, `src/game/animations/`)

- **`Organism`**: Sprite representing a species in the ecosystem (supporting both built-in assets and custom `/api/images/<id>` textures). Tracks `hp`, reacts visually to health changes based on `growth_types` (`"grow"` scales sprite size; `"multiply"` spawns/destroys surrounding duplicate sprites), supports Shift-click dragging, and displays hover/hint glow filters.
- **`PermanentArrow`**: Renders established directional connections between organisms (with lateral offset when bidirectional) and animates traveling pulse circles during health propagation (speed controlled by `PulseSpeedService`).
- **`GazelleAnimation`** (`src/game/animations/gazelleAnimations.ts`): Registers Phaser spritesheet animations (`run` and `fall`) used by `GazelleScene` during the carcass random event.
- **UI Buttons** (built on `BaseButtonSprite` and `BaseButtonContainer`):
  - `MenuButton`: Toggles `OptionsScene` in the top-left corner.
  - `InfoButton`: Opens `TutorialScene` from `OptionsScene`.
  - `SettingsButton`: Opens `SettingsScene` from `OptionsScene` (which provides `PulseButton` speed selection and a fullscreen toggle button).
  - `PulseButton`: Selects pulse animation speed (`slow`, `normal`, `fast`) inside `SettingsScene`.
  - `ArrowButtons`: Green (`+1`) and Red (`-1`) toggle buttons to select the interaction type to draw.
  - `CursorButton`: Toggles cursor/inspect mode via `CursorManager`.
  - `HintButton`: Deducts hint cost via `ScoreManager` and highlights two organisms missing a valid connection.
  - `CloseButton`: Closes overlay scenes (`TutorialScene`, `SettingsScene`, `PopupScene`, `OrganismInfoScene`, `EndScene`).

### 3. Services, Data, Utilities & Types

- **`DrawArrowService`**: Calculates unit vectors, perpendicular lane shifts, and triangle arrowhead geometry for Phaser `Graphics`.
- **`RelationsService`**: Looks up the relation `{ value, mult }` between a source and target organism.
- **`PulseSpeedService`**: Stores and exposes the user-selected pulse animation speed (`slow` / `normal` / `fast`) using `pulseSpeedMultipliers`.
- **`data/`**:
  - `organisms.ts` & `organismRegistry.ts`: Default organism metadata (IDs, names, descriptions, wikilinks, sprite keys/image URLs, scales, spawn offsets, `growth_types`) and lookup map hydrated from `/api/configs`.
  - `relations.ts`: Directed graph edges defining positive (`1`) and negative (`-1`) ecological relations.
  - `popupTexts.ts`: Educational titles, relation types, and descriptions shown in `PopupScene`.
  - `RandomEvents.ts`: Zod-validated definitions of random ecological events (`lightningStrike`, `squirrel`, `carcass`).
- **`utils/`**:
  - `deepMerge.ts`: Client-side deep-merge helper for config hydration.
  - `overlayResize.ts`: Responsive camera zoom/centering helper (`bindOverlayResize`) for modal overlay scenes.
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
        AM->>SM: getMoney(+50)
        AM->>AR: Create PermanentArrow & launch PopupScene
        AM->>IM: interactionPulse(target, origin)
        Note over IM: BFS wave propagation updates Organism HP,<br/>scales/multiplies sprites & animates arrow pulses
        IM->>GM: healthChanged(organism, amount, initialHP)
        AM->>CM: checkConnections()
        opt All active connections discovered
            alt More organisms in spawnOrder
                AM->>OM: createOrganism(nextOrganism)
            else All organisms & connections discovered
                AM->>AM: onGameComplete() -> Pause GameScene & launch EndScene
            end
        end
        AM->>FLM: recalculateLayout() (d3-force tick)
    else Invalid relation or wrong arrow color
        AM->>SM: loseMoney(-100)
        opt Money <= 0
            SM->>SM: Stop random events, pause GameScene & launch GameOverScene
        end
    end
```