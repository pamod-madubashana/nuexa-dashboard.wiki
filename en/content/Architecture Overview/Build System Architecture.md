# Build System Architecture

<cite>
**Referenced Files in This Document**
- [vite.config.ts](file://vite.config.ts)
- [package.json](file://package.json)
- [eslint.config.js](file://eslint.config.js)
- [tsconfig.json](file://tsconfig.json)
- [tsconfig.app.json](file://tsconfig.app.json)
- [tsconfig.node.json](file://tsconfig.node.json)
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml)
- [README.md](file://README.md)
- [index.html](file://index.html)
- [src/main.tsx](file://src/main.tsx)
- [src/App.tsx](file://src/App.tsx)
- [src/index.css](file://src/index.css)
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

## Introduction
This document explains the NUEXA build system architecture, focusing on Vite configuration, TypeScript setups for multiple environments, ESLint configuration, npm scripts and development workflow, dependency management, bundling strategies, and deployment preparation. It also covers build performance optimization and development server customization options.

## Project Structure
The project follows a conventional React + TypeScript + Vite setup with a clear separation between application code, configuration files, and deployment automation. Key elements:
- Application entry and root component define the runtime bootstrap.
- Vite handles development server, HMR, and production builds.
- TypeScript configurations split by environment (application vs Node).
- ESLint enforces code quality with React-focused rules.
- GitHub Actions automates building and deploying to GitHub Pages.

```mermaid
graph TB
subgraph "Source"
HTML["index.html"]
MAIN["src/main.tsx"]
APP["src/App.tsx"]
CSS["src/index.css"]
end
subgraph "Tooling"
VITE["vite.config.ts"]
PKG["package.json"]
ESLINT["eslint.config.js"]
TSC_APP["tsconfig.app.json"]
TSC_NODE["tsconfig.node.json"]
TSC_ROOT["tsconfig.json"]
end
subgraph "Output"
DIST["dist/"]
end
subgraph "CI/CD"
GH["GitHub Actions pages.yml"]
end
HTML --> MAIN
MAIN --> APP
APP --> CSS
PKG --> VITE
PKG --> ESLINT
PKG --> TSC_APP
PKG --> TSC_NODE
TSC_ROOT --> TSC_APP
TSC_ROOT --> TSC_NODE
VITE --> DIST
ESLINT --> DIST
GH --> DIST
```

**Diagram sources**
- [index.html](file://index.html#L1-L20)
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [src/index.css](file://src/index.css#L1-L745)
- [vite.config.ts](file://vite.config.ts#L1-L11)
- [package.json](file://package.json#L1-L31)
- [eslint.config.js](file://eslint.config.js#L1-L24)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)
- [tsconfig.json](file://tsconfig.json#L1-L8)
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml#L1-L67)

**Section sources**
- [index.html](file://index.html#L1-L20)
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [src/index.css](file://src/index.css#L1-L745)
- [vite.config.ts](file://vite.config.ts#L1-L11)
- [package.json](file://package.json#L1-L31)
- [eslint.config.js](file://eslint.config.js#L1-L24)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)
- [tsconfig.json](file://tsconfig.json#L1-L8)
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml#L1-L67)

## Core Components
- Vite configuration defines the base path and React plugin usage, enabling fast refresh and optimized bundling.
- TypeScript configurations separate application and Node environments with strict compiler options and bundler-mode resolution.
- ESLint configuration extends recommended rulesets for TypeScript, React hooks, and React Refresh, with browser globals.
- npm scripts orchestrate development, type-checking/build, linting, and preview.
- GitHub Actions workflow computes the base path dynamically and deploys the built artifacts to GitHub Pages.

**Section sources**
- [vite.config.ts](file://vite.config.ts#L1-L11)
- [tsconfig.json](file://tsconfig.json#L1-L8)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)
- [eslint.config.js](file://eslint.config.js#L1-L24)
- [package.json](file://package.json#L1-L31)
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml#L1-L67)

## Architecture Overview
The build system integrates development-time and production-time workflows:
- Development: Vite serves the app with HMR, TypeScript checks occur via tsc, and ESLint runs for code quality.
- Production: Type-checking precedes Vite build, assets are emitted to dist, and CI computes the correct base path for deployment.

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant Vite as "Vite Dev Server"
participant TS as "TypeScript Compiler"
participant ESL as "ESLint"
participant Dist as "dist/"
participant CI as "GitHub Actions"
Dev->>Vite : npm run dev
Vite->>Dev : Serve with HMR
Dev->>TS : npm run build (type-check)
TS-->>Dev : Type-check results
Dev->>ESL : npm run lint
ESL-->>Dev : Lint results
Dev->>Vite : npm run build
Vite->>Dist : Emit optimized assets
CI->>Dist : Deploy to GitHub Pages
```

**Diagram sources**
- [package.json](file://package.json#L6-L11)
- [vite.config.ts](file://vite.config.ts#L1-L11)
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml#L44-L56)

## Detailed Component Analysis

### Vite Configuration
- Base path: Computed from environment variable with fallback to root, ensuring correct asset URLs in GitHub Pages deployments.
- Plugins: React plugin enables Fast Refresh and JSX transformations.
- Development server: Runs via npm script, leveraging Vite’s built-in HMR.
- Production build: Uses Vite’s bundling with TypeScript emit disabled in app config.

```mermaid
flowchart TD
Start(["Load vite.config.ts"]) --> ReadEnv["Read BASE_PATH from environment"]
ReadEnv --> SetBase["Set config.base accordingly"]
SetBase --> LoadPlugin["Load @vitejs/plugin-react"]
LoadPlugin --> ExportCfg["Export Vite config"]
ExportCfg --> DevServer["Serve in dev mode"]
ExportCfg --> ProdBuild["Build for production"]
```

**Diagram sources**
- [vite.config.ts](file://vite.config.ts#L5-L10)

**Section sources**
- [vite.config.ts](file://vite.config.ts#L1-L11)
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml#L33-L47)

### TypeScript Configuration
- Root tsconfig: Orchestrates multiple projects (app and node).
- App tsconfig: Targets modern JS, uses bundler module resolution, JSX with React, strict linting flags, and Vite client types.
- Node tsconfig: Targets Node runtime, uses bundler module resolution, and includes Vite config for type-aware linting.

```mermaid
graph LR
ROOT["tsconfig.json"] --> APP["tsconfig.app.json"]
ROOT --> NODE["tsconfig.node.json"]
APP --> SRC["src/**/*"]
NODE --> VCFG["vite.config.ts"]
```

**Diagram sources**
- [tsconfig.json](file://tsconfig.json#L3-L6)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)

**Section sources**
- [tsconfig.json](file://tsconfig.json#L1-L8)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)

### ESLint Configuration
- Extends recommended sets for JavaScript, TypeScript, React Hooks, and React Refresh.
- Browser globals enabled for DOM APIs.
- Ignores dist folder to avoid linting generated output.
- Recommended enhancements include type-aware rulesets and optional React-specific plugins.

```mermaid
flowchart TD
ESL["eslint.config.js"] --> ExtJS["Extend js.configs.recommended"]
ESL --> ExtTS["Extend tseslint recommended"]
ESL --> ExtHooks["Extend react-hooks recommended"]
ESL --> ExtRefresh["Extend react-refresh vite"]
ESL --> Globals["Enable browser globals"]
ESL --> Ignore["Ignore dist directory"]
```

**Diagram sources**
- [eslint.config.js](file://eslint.config.js#L8-L23)

**Section sources**
- [eslint.config.js](file://eslint.config.js#L1-L24)
- [README.md](file://README.md#L14-L74)

### npm Scripts and Development Workflow
- dev: Starts Vite dev server with HMR.
- build: Runs TypeScript project references, then Vite build.
- lint: Executes ESLint across the project.
- preview: Serves the built dist locally for verification.

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant NPM as "npm scripts"
participant TS as "tsc -b"
participant Vite as "vite build"
participant Dist as "dist/"
Dev->>NPM : npm run build
NPM->>TS : tsc -b
TS-->>NPM : Types OK
NPM->>Vite : vite build
Vite->>Dist : Emit assets
Dist-->>Dev : Preview ready
```

**Diagram sources**
- [package.json](file://package.json#L6-L11)
- [vite.config.ts](file://vite.config.ts#L1-L11)

**Section sources**
- [package.json](file://package.json#L6-L11)

### Asset Handling and Entry Point
- index.html provides the root container and loads the application entry.
- src/main.tsx mounts the root React element and imports styles and the App component.
- CSS is scoped to the application layout and responsive design.

```mermaid
sequenceDiagram
participant HTML as "index.html"
participant Main as "src/main.tsx"
participant App as "src/App.tsx"
participant CSS as "src/index.css"
HTML->>Main : Script tag loads main.tsx
Main->>App : Import and render App
App->>CSS : Apply global styles
```

**Diagram sources**
- [index.html](file://index.html#L16-L17)
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [src/index.css](file://src/index.css#L1-L745)

**Section sources**
- [index.html](file://index.html#L1-L20)
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [src/index.css](file://src/index.css#L1-L745)

### Deployment Preparation and GitHub Pages
- CI job installs dependencies, computes BASE_PATH based on repository name, builds the project, uploads dist as artifact, and deploys to GitHub Pages.
- The computed base path ensures assets resolve correctly under repository subpaths.

```mermaid
flowchart TD
CI["pages.yml"] --> Checkout["actions/checkout"]
CI --> SetupNode["actions/setup-node"]
CI --> Install["npm ci"]
CI --> ComputeBase["Compute BASE_PATH"]
CI --> Build["npm run build"]
CI --> Upload["Upload dist artifact"]
CI --> Deploy["Deploy to GitHub Pages"]
```

**Diagram sources**
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml#L1-L67)

**Section sources**
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml#L1-L67)

## Dependency Analysis
- Runtime dependencies: React and ReactDOM power the UI.
- Dev dependencies: Vite, React plugin, TypeScript, ESLint ecosystem, and related TypeScript packages.
- Coupling: Vite config depends on the React plugin; TypeScript configs depend on bundler module resolution; ESLint depends on TypeScript parser settings; CI depends on npm scripts and environment variables.

```mermaid
graph TB
PKG["package.json"] --> React["react / react-dom"]
PKG --> Vite["vite"]
PKG --> ReactPlugin["@vitejs/plugin-react"]
PKG --> TS["typescript"]
PKG --> ESL["eslint + plugins"]
VCFG["vite.config.ts"] --> ReactPlugin
ESLINT["eslint.config.js"] --> ESL
TSC_APP["tsconfig.app.json"] --> TS
TSC_NODE["tsconfig.node.json"] --> TS
GH[".github/workflows/pages.yml"] --> PKG
```

**Diagram sources**
- [package.json](file://package.json#L12-L29)
- [vite.config.ts](file://vite.config.ts#L1-L11)
- [eslint.config.js](file://eslint.config.js#L1-L24)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml#L1-L67)

**Section sources**
- [package.json](file://package.json#L12-L29)
- [vite.config.ts](file://vite.config.ts#L1-L11)
- [eslint.config.js](file://eslint.config.js#L1-L24)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml#L1-L67)

## Performance Considerations
- Module resolution: Bundler mode and verbatim module syntax reduce overhead and improve tree-shaking.
- Strictness: Enabling strict flags and unused local/parameter checks helps catch issues early and improves dead-code elimination.
- Base path: Using environment-driven base path avoids rewrites and ensures efficient asset loading.
- Fast Refresh: React plugin enables rapid feedback during development.
- CI caching: Node version and npm cache improve build reliability and speed.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- HMR not working: Verify the React plugin is loaded and the dev script runs Vite.
- Incorrect asset paths in production: Ensure BASE_PATH is set correctly in CI and matches repository subpath.
- Type errors after build: Run type-checking separately to surface issues before Vite build.
- Lint failures: Confirm ESLint configuration includes recommended sets and browser globals; adjust rules as needed.
- CSS not applied: Check index.html root container and ensure main.tsx renders App and imports index.css.

**Section sources**
- [vite.config.ts](file://vite.config.ts#L1-L11)
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml#L33-L47)
- [package.json](file://package.json#L6-L11)
- [eslint.config.js](file://eslint.config.js#L1-L24)
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/index.css](file://src/index.css#L1-L745)

## Conclusion
NUEXA’s build system combines Vite’s fast development server and optimized production builds with TypeScript project references and ESLint for code quality. The GitHub Actions workflow automates deployment with dynamic base path computation, ensuring reliable delivery to GitHub Pages. The modular configuration supports maintainability, performance, and scalability across development and production environments.