# Development Workflow

<cite>
**Referenced Files in This Document**
- [package.json](file://package.json)
- [vite.config.ts](file://vite.config.ts)
- [README.md](file://README.md)
- [eslint.config.js](file://eslint.config.js)
- [tsconfig.json](file://tsconfig.json)
- [tsconfig.app.json](file://tsconfig.app.json)
- [tsconfig.node.json](file://tsconfig.node.json)
- [index.html](file://index.html)
- [src/main.tsx](file://src/main.tsx)
- [src/App.tsx](file://src/App.tsx)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx)
- [src/types.ts](file://src/types.ts)
- [src/index.css](file://src/index.css)
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)
10. [Appendices](#appendices)

## Introduction
This document explains the complete development workflow for the project, focusing on npm scripts, the Vite-powered development server, Hot Module Replacement (HMR), project structure, file watching, and automatic reloading. It also covers debugging techniques, integration with development tools, performance profiling, and the end-to-end development lifecycle from setup to building and deploying to GitHub Pages.

## Project Structure
The project follows a conventional React + TypeScript + Vite setup:
- Application entry point initializes React and mounts the root component.
- Source code is organized by feature folders (components, pages, assets).
- Vite handles development server, HMR, and bundling.
- TypeScript configurations split app and node contexts.
- ESLint enforces code quality and React-specific rules.

```mermaid
graph TB
A["index.html<br/>entry script points to /src/main.tsx"] --> B["src/main.tsx<br/>createRoot(App)"]
B --> C["src/App.tsx<br/>navigation and page routing"]
C --> D["src/components/Sidebar.tsx<br/>navigation items"]
C --> E["src/pages/DashboardPage.tsx<br/>main dashboard content"]
F["vite.config.ts<br/>plugins and base path"] --> G["Vite Dev Server<br/>HMR + Live Reload"]
H["tsconfig.app.json<br/>React JSX + strict checks"] --> B
I["tsconfig.node.json<br/>Node tooling config"] --> F
J["eslint.config.js<br/>TypeScript + React hooks + refresh"] --> K["IDE / Editor Linting"]
L[".github/workflows/pages.yml<br/>GitHub Pages build + deploy"] --> M["dist/<br/>built artifacts"]
```

**Diagram sources**
- [index.html](file://index.html#L16-L17)
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [vite.config.ts](file://vite.config.ts#L1-L11)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)
- [eslint.config.js](file://eslint.config.js#L1-L24)
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml#L1-L67)

**Section sources**
- [index.html](file://index.html#L1-L20)
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [vite.config.ts](file://vite.config.ts#L1-L11)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)
- [eslint.config.js](file://eslint.config.js#L1-L24)
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml#L1-L67)

## Core Components
- NPM scripts orchestrate development, building, linting, and previewing.
- Vite configuration enables React plugin and dynamic base path.
- TypeScript configurations separate app and node tooling.
- ESLint configuration integrates recommended rules and React refresh support.
- HTML entry bootstraps the React root element and module script.

Key responsibilities:
- Development server startup and HMR via Vite.
- Type-safe compilation and linting.
- Production build and artifact generation.
- CI-driven deployment to GitHub Pages.

**Section sources**
- [package.json](file://package.json#L6-L11)
- [vite.config.ts](file://vite.config.ts#L5-L10)
- [tsconfig.json](file://tsconfig.json#L1-L8)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)
- [eslint.config.js](file://eslint.config.js#L8-L23)
- [index.html](file://index.html#L16-L17)

## Architecture Overview
The development stack centers on Vite’s dev server, which:
- Serves static assets and the HTML entry.
- Transpiles TypeScript/JSX via the React plugin.
- Enables HMR for instant UI updates without full reloads.
- Watches source files and triggers rebuilds and reloads.

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant NPM as "npm scripts"
participant Vite as "Vite Dev Server"
participant React as "React Plugin"
participant Browser as "Browser"
Dev->>NPM : "npm run dev"
NPM->>Vite : "Start dev server"
Vite->>React : "Load @vitejs/plugin-react"
Vite->>Browser : "Serve index.html and assets"
Browser->>Vite : "GET /src/main.tsx"
Vite-->>Browser : "Compiled module with HMR hooks"
Dev->>Browser : "Edit src/*.tsx/css"
Browser->>Vite : "HMR update request"
Vite-->>Browser : "Hot update payload"
Browser->>React : "Apply HMR without reload"
Browser-->>Dev : "UI reflects changes instantly"
```

**Diagram sources**
- [package.json](file://package.json#L7-L7)
- [vite.config.ts](file://vite.config.ts#L8-L8)
- [index.html](file://index.html#L16-L17)

## Detailed Component Analysis

### Development Server and HMR
- The development command starts Vite, which serves the app and enables HMR.
- The React plugin supports Fast Refresh, allowing stateless components to update without losing state.
- The base path can be customized via an environment variable for hosting scenarios.

```mermaid
flowchart TD
Start(["Run 'npm run dev'"]) --> ViteStart["Vite loads vite.config.ts"]
ViteStart --> Plugins["Initialize @vitejs/plugin-react"]
Plugins --> Serve["Serve index.html and modules"]
Serve --> HMRInit["Establish WebSocket for HMR"]
HMRInit --> EditCode{"Source changed?"}
EditCode --> |Yes| Compile["Recompile affected modules"]
Compile --> HMRUpdate["Send HMR update to browser"]
HMRUpdate --> Apply["React Fast Refresh applies update"]
Apply --> EditCode
EditCode --> |No| Idle["Wait for changes"]
```

**Diagram sources**
- [package.json](file://package.json#L7-L7)
- [vite.config.ts](file://vite.config.ts#L5-L10)
- [README.md](file://README.md#L7-L8)

**Section sources**
- [package.json](file://package.json#L7-L7)
- [vite.config.ts](file://vite.config.ts#L5-L10)
- [README.md](file://README.md#L7-L12)

### Project Entry and Root Rendering
- The HTML entry defines the root container and loads the TypeScript module script.
- The main entry creates the React root and renders the App component.

```mermaid
sequenceDiagram
participant HTML as "index.html"
participant Main as "src/main.tsx"
participant App as "src/App.tsx"
HTML->>Main : "Execute module script"
Main->>App : "Render App inside root"
App-->>Main : "Component tree ready"
```

**Diagram sources**
- [index.html](file://index.html#L16-L17)
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L11-L11)

**Section sources**
- [index.html](file://index.html#L16-L17)
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L11-L48)

### Navigation and Page Routing
- App composes navigation items and switches pages based on the active item.
- Sidebar maps nav items to icons and triggers page changes.
- DashboardPage demonstrates interactive charts and data rendering.

```mermaid
classDiagram
class App {
+nav : NavItem[]
+active : NavItemId
+setActive(id)
}
class Sidebar {
+items : NavItem[]
+active : NavItemId
+onChange(id)
}
class DashboardPage {
+render()
}
App --> Sidebar : "renders"
App --> DashboardPage : "conditionally renders"
```

**Diagram sources**
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L615)

**Section sources**
- [src/App.tsx](file://src/App.tsx#L11-L48)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L58)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L615)

### TypeScript Configuration
- App configuration enables bundler mode, JSX transform, and strictness for client-side code.
- Node configuration sets up tooling for Vite config and Node APIs.
- Root tsconfig aggregates app and node references.

```mermaid
graph LR
Root["tsconfig.json"] --> App["tsconfig.app.json"]
Root --> Node["tsconfig.node.json"]
App --> Flags["Bundler mode, JSX transform, strict checks"]
Node --> Tools["Node tooling types"]
```

**Diagram sources**
- [tsconfig.json](file://tsconfig.json#L1-L8)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)

**Section sources**
- [tsconfig.json](file://tsconfig.json#L1-L8)
- [tsconfig.app.json](file://tsconfig.app.json#L2-L25)
- [tsconfig.node.json](file://tsconfig.node.json#L2-L23)

### Linting and Formatting
- ESLint configuration extends recommended TypeScript and React rules, plus Fast Refresh support for Vite.
- Recommended approach includes type-aware linting and optional React-specific plugins.

```mermaid
flowchart TD
Config["eslint.config.js"] --> Extends["Extends recommended configs"]
Extends --> Typescript["TypeScript + strict checks"]
Extends --> Hooks["React Hooks rules"]
Extends --> Refresh["React Refresh for Vite"]
Typescript --> IDE["IDE / Editor feedback"]
Hooks --> IDE
Refresh --> IDE
```

**Diagram sources**
- [eslint.config.js](file://eslint.config.js#L8-L23)
- [README.md](file://README.md#L14-L73)

**Section sources**
- [eslint.config.js](file://eslint.config.js#L1-L24)
- [README.md](file://README.md#L14-L73)

### Building and Preview
- The build script compiles TypeScript and then runs Vite to produce optimized production assets.
- The preview script serves the built assets locally for verification.

```mermaid
flowchart TD
BuildStart["npm run build"] --> TSC["tsc -b (TypeScript emit)"]
TSC --> ViteBuild["vite build (prod bundle)"]
ViteBuild --> Dist["dist/ with assets and index.html"]
Preview["npm run preview"] --> ServeDist["Serve dist/ locally"]
```

**Diagram sources**
- [package.json](file://package.json#L8-L10)

**Section sources**
- [package.json](file://package.json#L8-L10)

### GitHub Pages Deployment
- The workflow installs dependencies, computes a base path, builds the project, and uploads artifacts to GitHub Pages.
- Environment variables drive the base path for proper asset resolution.

```mermaid
sequenceDiagram
participant GH as "Git Push / Dispatch"
participant WF as ".github/workflows/pages.yml"
participant Node as "actions/setup-node"
participant NPM as "npm ci/build"
participant Pages as "GitHub Pages"
GH->>WF : "Trigger workflow"
WF->>Node : "Setup Node.js"
WF->>NPM : "Install deps and build"
WF->>Pages : "Upload dist/ artifact"
Pages-->>GH : "Publish site URL"
```

**Diagram sources**
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml#L1-L67)

**Section sources**
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml#L1-L67)

## Dependency Analysis
- NPM scripts depend on Vite for dev/preview and TypeScript for type checking.
- Vite depends on the React plugin for JSX transform and Fast Refresh.
- ESLint depends on TypeScript and React-related plugins.
- GitHub Pages workflow depends on the built artifacts in dist/.

```mermaid
graph TB
Scripts["package.json scripts"] --> Vite["Vite CLI"]
Scripts --> TSC["tsc -b"]
Vite --> ReactPlugin["@vitejs/plugin-react"]
Vite --> BasePath["BASE_PATH env"]
Lint["eslint.config.js"] --> TS["TypeScript ESLint"]
Lint --> ReactHooks["eslint-plugin-react-hooks"]
Lint --> ReactRefresh["eslint-plugin-react-refresh"]
Build["pages.yml"] --> Dist["dist/"]
```

**Diagram sources**
- [package.json](file://package.json#L6-L11)
- [vite.config.ts](file://vite.config.ts#L8-L8)
- [eslint.config.js](file://eslint.config.js#L1-L24)
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml#L44-L55)

**Section sources**
- [package.json](file://package.json#L6-L11)
- [vite.config.ts](file://vite.config.ts#L5-L10)
- [eslint.config.js](file://eslint.config.js#L1-L24)
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml#L44-L55)

## Performance Considerations
- Prefer SWC or oxc-based transforms if performance becomes a concern; the template notes compiler choice impacts dev/build performance.
- Keep dependencies lean and avoid unnecessary re-renders by memoizing heavy computations.
- Use CSS-in-JS or scoped styles judiciously; ensure critical CSS is inlined or extracted appropriately.
- Monitor bundle size and split code using dynamic imports for non-critical routes.
- Disable experimental features during development to reduce overhead.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common development environment issues and resolutions:
- HMR not applying or full reload occurs:
  - Verify the React plugin is loaded and environment supports WebSocket.
  - Check for syntax errors that halt HMR propagation.
- Incorrect base path in hosted environments:
  - Set the BASE_PATH environment variable to match repository path.
- TypeScript errors in editor but build passes:
  - Ensure IDE uses the project’s TypeScript server and tsconfig references.
- ESLint warnings in editor:
  - Confirm the editor is configured to use the project’s ESLint config and plugins.
- Preview shows blank page:
  - Ensure dist was generated and preview serves the correct directory.

**Section sources**
- [vite.config.ts](file://vite.config.ts#L7-L8)
- [README.md](file://README.md#L7-L12)
- [tsconfig.json](file://tsconfig.json#L3-L5)
- [eslint.config.js](file://eslint.config.js#L12-L16)
- [package.json](file://package.json#L10-L10)

## Conclusion
This project leverages Vite for a fast development experience with HMR, TypeScript for type safety, and ESLint for code quality. The GitHub Pages workflow automates production builds and deployment. Following the outlined scripts, configurations, and troubleshooting tips ensures a smooth development lifecycle from setup to production.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Development Lifecycle Checklist
- Initial setup: install dependencies.
- Start dev server: run the development script.
- Iterate: edit source files to trigger HMR.
- Lint and type-check: run linting and TypeScript checks.
- Build for production: compile TypeScript and run the Vite build.
- Preview locally: serve the built artifacts.
- Deploy: push to trigger the GitHub Pages workflow.

**Section sources**
- [package.json](file://package.json#L6-L10)
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml#L30-L55)