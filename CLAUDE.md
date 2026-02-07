# CLAUDE.md

Guide for AI assistants working in the NodeTool repository.

## Project Overview

NodeTool is a node-based AI workflow platform. It is a **monorepo** with three frontend targets (web, desktop, mobile) that connect to a separate Python backend (`nodetool-core`, not in this repo).

```
nodetool/
├── web/          # React 18 + TypeScript + Vite (primary UI)
├── electron/     # Electron 35 desktop wrapper (bundles Python env via micromamba)
├── mobile/       # React Native + Expo mobile app
├── docs/         # Jekyll documentation site
├── scripts/      # Build and release scripts
├── workflow_runner/  # Standalone workflow runner
└── .github/workflows/  # CI/CD (GitHub Actions)
```

The backend API runs at `http://localhost:7777`. The web dev server (port 3000) proxies `/api`, `/ws`, and `/storage` to it.

## Build, Lint & Test Commands

Use `make` targets from the repo root. All three checks **must pass** before any task is complete.

```bash
# Installation
make install            # Install all dependencies (web, electron, mobile)
make install-web        # Install web only

# Quality checks (run all three after every change)
make typecheck          # TypeScript type check (all packages)
make lint               # ESLint (all packages)
make test               # Jest tests (all packages)

# Combined
make check              # typecheck + lint + test
make all                # install + typecheck + lint + test + build

# Build
make build              # Build web + electron
make build-web          # Build web only

# Development
cd web && npm start     # Dev server at http://localhost:3000
make electron           # Build web, then start electron app

# Package-specific (from within the package directory)
cd web && npm run lint:fix       # Auto-fix lint issues
cd web && npm run test:watch     # Jest watch mode
cd web && npm run test:coverage  # Coverage report
cd web && npm run test:e2e       # Playwright E2E (requires backend)
cd web && npm run openapi        # Regenerate API types from running backend
```

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Web framework | React 18.2 + TypeScript 5.7 |
| Bundler | Vite 6 |
| UI library | MUI v7 + Emotion CSS-in-JS |
| State management | Zustand 4.5 |
| Server state | TanStack Query v5 |
| Routing | React Router v7 |
| Workflow editor | XYFlow (ReactFlow) 12 |
| Code editor | Monaco Editor |
| Rich text | Lexical |
| 3D | Three.js + React-Three Fiber |
| Data viz | Plotly.js |
| Desktop | Electron 35 |
| Mobile | React Native 0.81 + Expo 54 |
| Unit tests | Jest 29 + React Testing Library 16 |
| E2E tests | Playwright 1.57 |
| API types | openapi-typescript + openapi-fetch |
| Real-time | WebSocket + msgpack |
| Auth | Supabase |

## Repository Architecture

```
Web UI (React) ─── HTTP/WebSocket ───→ Python Backend (localhost:7777)
     ↑                                       ↓
Electron wrapper                      WebSocket Worker
     ↑                                       ↓
Mobile app (Expo)                    External APIs (OpenAI, etc.)
```

### Key directories in `web/src/`

```
src/
├── api.ts               # Auto-generated OpenAPI types (DO NOT edit manually)
├── index.tsx             # App entry point
├── components/           # React components (~40 subdirectories)
│   ├── node_editor/      # Workflow node editor
│   ├── chat/             # Chat interfaces
│   ├── editor/           # Code/text editors
│   ├── assets/           # Asset management
│   └── themes/           # MUI theme configuration
├── stores/               # Zustand state stores (~20 stores)
│   ├── NodeStore.ts      # Node/graph state
│   ├── WorkflowManagerStore.ts
│   ├── LayoutStore.ts
│   └── ...
├── serverState/          # TanStack Query hooks for API data
├── core/                 # Business logic (workflow, chat, graph)
├── hooks/                # Custom React hooks
├── lib/                  # Library integrations (websocket, drag-drop, supabase)
├── contexts/             # React contexts
├── config/               # App configuration
└── utils/                # Utility functions
```

## Code Style & Conventions

### Formatting (Prettier)

- 2-space indentation, no tabs
- No trailing commas
- LF line endings
- No final newline

### TypeScript

- Strict mode enabled. Use explicit types, avoid `any`.
- `const` by default, `let` only when needed. Never `var`.
- Strict equality (`===`/`!==`). Exception: `== null` for null/undefined.
- Always use curly braces for control statements.
- Throw `Error` objects, not strings.

### React

- Functional components only. No class components.
- Define TypeScript interfaces for all component props.
- Never mutate state directly.
- Only use `useMemo`/`useCallback`/`React.memo` when there's a measured need.

### Zustand

- One store per domain. Keep stores focused.
- Always use selectors: `useStore(state => state.value)`.
- Define actions within the store alongside state.

### MUI / Styling

- Use MUI components over raw HTML elements.
- `sx` prop for one-off styles, `styled()` for reusable styles.
- Use theme values (spacing, colors, typography), not hardcoded values.

### TanStack Query

- Hierarchical query keys: `['workflows', workflowId]`.
- Use `enabled` for conditional queries.
- Invalidate related queries after mutations.

### Import Order

1. React and core libraries
2. Third-party libraries (MUI, TanStack Query, etc.)
3. Internal stores and contexts
4. Internal components
5. Internal utilities and types
6. Styles

### Naming Conventions

| Item | Convention | Example |
|------|-----------|---------|
| Components | PascalCase file | `MyComponent.tsx` |
| Hooks | camelCase with `use` prefix | `useMyHook.ts` |
| Stores | PascalCase file, `use` prefix hook | `NodeStore.ts` / `useNodeStore` |
| Utilities | camelCase | `formatDate.ts` |
| Constants | UPPER_SNAKE_CASE | `MAX_NODES` |
| Types/Interfaces | PascalCase | `NodeData` |
| Tests | Co-located in `__tests__/` dirs | `MyComponent.test.tsx` |

## Testing

### Unit tests (Jest)

- Tests live in `__tests__/` directories next to source files.
- Use React Testing Library queries (`getByRole`, `getByLabelText`).
- Use `userEvent` for interactions, not `fireEvent`.
- Use `waitFor` for async assertions.
- Mock external dependencies and API calls.
- Test user-facing behavior, not implementation details.
- Test timeout: 10 seconds. Max workers: 50%.

### E2E tests (Playwright)

- Located in `web/tests/e2e/` and `electron/tests/e2e/`.
- Require a running backend and frontend.

```bash
cd web
npx playwright install chromium
npm run test:e2e                  # Auto-starts servers
```

## Environment Variables

Copy `web/.env.example` to `web/.env`:

```
VITE_API_URL=http://localhost:7777
VITE_SUPABASE_URL=https://your-supabase-url.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
```

## Pre-commit Hooks

Husky + pre-commit run on staged files:
- ESLint + TypeScript type check for staged `web/` and `electron/` files
- Ruff (Python linting/formatting) for Python files
- Trailing whitespace, end-of-file, large file checks, private key detection

## CI/CD

GitHub Actions run on push to `main` and PRs:
- TypeScript type check, ESLint, Jest tests for web, electron, and mobile
- Playwright E2E tests
- Quality guard checks

## Important Files

| File | Note |
|------|------|
| `web/src/api.ts` | Auto-generated from OpenAPI schema. Never edit manually. Regenerate with `npm run openapi`. |
| `AGENTS.md` | Detailed coding rules. Sub-directories have their own AGENTS.md files. |
| `web/jest.config.ts` | Extensive module mocking setup (40+ mappings). |
| `web/vite.config.ts` | Dev proxy config and chunking strategy. |
| `.pre-commit-config.yaml` | Pre-commit hook definitions. |

## Security

- Use `DOMPurify.sanitize()` for user input rendered as HTML.
- Never use `dangerouslySetInnerHTML` with unsanitized input.
- In Electron: use `contextBridge` for IPC, never expose `nodeIntegration`.
- Validate all IPC inputs.
