# Build and Development

<cite>
**Referenced Files in This Document**
- [vite.config.ts](file://vite.config.ts)
- [package.json](file://package.json)
- [eslint.config.js](file://eslint.config.js)
- [tsconfig.json](file://tsconfig.json)
- [tsconfig.app.json](file://tsconfig.app.json)
- [tsconfig.node.json](file://tsconfig.node.json)
- [src/main.tsx](file://src/main.tsx)
- [src/App.tsx](file://src/App.tsx)
- [index.html](file://index.html)
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml)
- [src/index.css](file://src/index.css)
- [src/types.ts](file://src/types.ts)
- [src/data/mock.ts](file://src/data/mock.ts)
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
This document explains how to build and develop the NUEXA Financial Dashboard using Vite, TypeScript, and ESLint. It covers configuration files, development server behavior, build pipeline, preview, linting, and deployment preparation via GitHub Pages. It also provides guidance on performance optimization, bundle analysis, and troubleshooting common issues.

## Project Structure
The project follows a conventional React + TypeScript + Vite setup with:
- A single-page application entry rendered into a root element in the HTML document
- A modular component structure under src
- TypeScript configurations split into app and node contexts
- ESLint flat config for React and TypeScript linting
- Vite configuration enabling React fast refresh and optional base path customization

```mermaid
graph TB
A["index.html<br/>HTML entrypoint"] --> B["src/main.tsx<br/>React root"]
B --> C["src/App.tsx<br/>Application shell"]
C --> D["src/components/*<br/>UI components"]
C --> E["src/pages/*<br/>Page views"]
F["vite.config.ts<br/>Vite config"] --> G["Development server<br/>HMR enabled"]
H["package.json<br/>Scripts and deps"] --> G
H --> I["tsc -b<br/>TypeScript pre-build"]
J["eslint.config.js<br/>Lint rules"] --> K["ESLint checks"]
L["tsconfig.json<br/>References"] --> M["tsconfig.app.json<br/>App compiler options"]
L --> N["tsconfig.node.json<br/>Node/compiler options"]
```

**Diagram sources**
- [index.html](file://index.html#L1-L20)
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [vite.config.ts](file://vite.config.ts#L1-L11)
- [package.json](file://package.json#L1-L31)
- [eslint.config.js](file://eslint.config.js#L1-L24)
- [tsconfig.json](file://tsconfig.json#L1-L8)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)

**Section sources**
- [index.html](file://index.html#L1-L20)
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [vite.config.ts](file://vite.config.ts#L1-L11)
- [package.json](file://package.json#L1-L31)
- [eslint.config.js](file://eslint.config.js#L1-L24)
- [tsconfig.json](file://tsconfig.json#L1-L8)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)

## Core Components
- Vite configuration
  - Enables the React plugin for fast refresh
  - Supports a configurable base path for deployments
- TypeScript configuration
  - Root references app and node configs
  - App config targets modern JS environments and JSX transform
  - Node config targets Node APIs for Vite config consumption
- ESLint configuration
  - Uses flat config with recommended sets for TS, React hooks, and React refresh
  - Ignores the dist folder during linting
- Package scripts
  - dev: starts the Vite dev server
  - build: runs TypeScript pre-build then Vite build
  - lint: runs ESLint across the project
  - preview: serves the built artifacts locally

**Section sources**
- [vite.config.ts](file://vite.config.ts#L1-L11)
- [tsconfig.json](file://tsconfig.json#L1-L8)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)
- [eslint.config.js](file://eslint.config.js#L1-L24)
- [package.json](file://package.json#L1-L31)

## Architecture Overview
The development and build pipeline integrates TypeScript compilation, Vite’s bundling and HMR, and ESLint checks.

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant NPM as "npm scripts"
participant TSC as "TypeScript (tsc)"
participant Vite as "Vite CLI"
participant Browser as "Browser"
Dev->>NPM : "npm run dev"
NPM->>Vite : "vite"
Vite->>Browser : "Serve dev server with HMR"
Dev->>NPM : "npm run build"
NPM->>TSC : "tsc -b"
TSC-->>NPM : "Type-check and emit (if configured)"
NPM->>Vite : "vite build"
Vite-->>Dev : "Emit dist/ assets"
Dev->>NPM : "npm run preview"
NPM->>Vite : "vite preview"
Vite->>Browser : "Serve dist/ locally"
```

**Diagram sources**
- [package.json](file://package.json#L6-L10)
- [vite.config.ts](file://vite.config.ts#L1-L11)

## Detailed Component Analysis

### Vite Configuration
- Purpose: Configure Vite for React development with fast refresh and optional base path for hosting.
- Key behaviors:
  - Loads the React plugin for fast refresh
  - Reads a base path from an environment variable for deployment scenarios
- Optimization considerations:
  - Keep plugins minimal for performance
  - Use environment-driven base path for GitHub Pages or subpath deployments

```mermaid
flowchart TD
Start(["Load vite.config.ts"]) --> CheckEnv["Read BASE_PATH from environment"]
CheckEnv --> SetBase["Set config.base accordingly"]
SetBase --> LoadPlugin["Load @vitejs/plugin-react"]
LoadPlugin --> ExportCfg["Export Vite config"]
ExportCfg --> End(["Ready"])
```

**Diagram sources**
- [vite.config.ts](file://vite.config.ts#L5-L10)

**Section sources**
- [vite.config.ts](file://vite.config.ts#L1-L11)

### TypeScript Configuration
- Root tsconfig references app and node configs for separation of concerns.
- App config:
  - Targets modern environments and JSX transform
  - Uses bundler module resolution and verbatim module syntax
  - Enforces strictness and unused symbol checks
- Node config:
  - Targets Node APIs for Vite config consumption
  - Uses bundler module resolution and verbatim module syntax
  - Enforces strictness and unused symbol checks

```mermaid
graph LR
Root["tsconfig.json"] --> App["tsconfig.app.json"]
Root --> Node["tsconfig.node.json"]
App --> AppOpts["App compiler options"]
Node --> NodeOpts["Node compiler options"]
```

**Diagram sources**
- [tsconfig.json](file://tsconfig.json#L1-L8)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)

**Section sources**
- [tsconfig.json](file://tsconfig.json#L1-L8)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)

### ESLint Configuration
- Flat config extends recommended sets for JavaScript, TypeScript, React Hooks, and React Refresh.
- Applies to TS/TSX files and sets browser globals.
- Ignores the dist directory to avoid linting generated artifacts.

```mermaid
flowchart TD
ESL["eslint.config.js"] --> ExtJS["Extend JS recommended"]
ESL --> ExtTS["Extend TS ESLint recommended"]
ESL --> ExtHooks["Extend React Hooks recommended"]
ESL --> ExtRefresh["Extend React Refresh for Vite"]
ESL --> Globals["Set browser globals"]
ESL --> IgnoreDist["Ignore dist folder"]
```

**Diagram sources**
- [eslint.config.js](file://eslint.config.js#L8-L23)

**Section sources**
- [eslint.config.js](file://eslint.config.js#L1-L24)

### Development Workflow
- Development server
  - Starts Vite with HMR enabled via the React plugin
  - Entry script mounts the React root into the HTML root element
- Build process
  - Runs TypeScript pre-build then Vite build
  - Emits optimized assets into dist/
- Preview
  - Serves the built artifacts locally for verification

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant HTML as "index.html"
participant Main as "src/main.tsx"
participant App as "src/App.tsx"
participant Vite as "Vite dev server"
Dev->>Vite : "npm run dev"
Vite-->>Dev : "HMR server ready"
HTML->>Main : "Load module script"
Main->>App : "Render App"
App-->>Dev : "UI updates with HMR"
```

**Diagram sources**
- [index.html](file://index.html#L15-L18)
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [package.json](file://package.json#L7-L7)

**Section sources**
- [index.html](file://index.html#L1-L20)
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [package.json](file://package.json#L6-L10)

### Production Deployment Preparation (GitHub Pages)
- Workflow computes a base path depending on the repository name and passes it to the build via an environment variable
- Builds the project with the computed base path
- Uploads the dist directory as the Pages artifact and deploys to GitHub Pages

```mermaid
sequenceDiagram
participant GH as "GitHub Actions"
participant Node as "Setup Node"
participant NPM as "npm ci"
participant Base as "Compute BASE_PATH"
participant Build as "npm run build"
participant Pages as "Upload artifact"
GH->>Node : "Setup Node 20"
GH->>NPM : "Install dependencies"
GH->>Base : "Derive base path"
GH->>Build : "Build with BASE_PATH"
GH->>Pages : "Upload dist/"
```

**Diagram sources**
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml#L17-L56)

**Section sources**
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml#L1-L67)

## Dependency Analysis
- Runtime dependencies
  - React and ReactDOM for UI rendering
- Dev dependencies
  - Vite and @vitejs/plugin-react for dev/build
  - TypeScript and related type packages for type checking
  - ESLint and related plugins for linting
- Scripts
  - dev: starts Vite dev server
  - build: runs TypeScript pre-build then Vite build
  - lint: runs ESLint across the project
  - preview: serves dist/

```mermaid
graph TB
P["package.json"] --> R["react, react-dom"]
P --> V["vite"]
P --> VR["@vitejs/plugin-react"]
P --> TS["typescript, @types/*"]
P --> E["eslint, eslint-plugin-*"]
P --> SC["npm scripts"]
```

**Diagram sources**
- [package.json](file://package.json#L12-L29)

**Section sources**
- [package.json](file://package.json#L1-L31)

## Performance Considerations
- Keep plugins minimal to reduce dev server overhead
- Prefer bundler module resolution and verbatim module syntax for accurate tree-shaking
- Use strict TypeScript settings to catch inefficiencies early
- Leverage Vite’s built-in code splitting and asset optimization in production builds
- For bundle analysis, use Vite’s built-in preview and inspect dist/ contents; external tools can be integrated if needed
- Ensure CSS-in-JS or heavy styles are scoped to avoid unnecessary repaints; the project’s CSS is centralized and responsive

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Vite dev server does not start
  - Verify Node.js version and installed dependencies
  - Confirm the dev script exists and points to Vite
- Hot Module Replacement not working
  - Ensure the React plugin is loaded and the entry script mounts the root correctly
  - Check that the HTML entry script points to the TSX entry module
- Build fails or emits empty dist
  - Run the build script which executes TypeScript pre-build then Vite build
  - Inspect Vite logs for missing modules or incorrect paths
- Preview shows blank page
  - Confirm dist was generated and preview serves the correct directory
- Lint errors
  - Run the lint script and fix reported issues; ensure ESLint config applies to TS/TSX files
- GitHub Pages deployment issues
  - Verify the computed base path matches the Pages subpath
  - Ensure dist is uploaded and the Pages site is configured to serve from the dist directory

**Section sources**
- [package.json](file://package.json#L6-L10)
- [index.html](file://index.html#L15-L18)
- [vite.config.ts](file://vite.config.ts#L5-L10)
- [.github/workflows/pages.yml](file://.github/workflows/pages.yml#L33-L56)

## Conclusion
The NUEXA Financial Dashboard uses a streamlined build and development setup with Vite, TypeScript, and ESLint. The configuration emphasizes simplicity and performance, with clear separation between app and node TypeScript contexts, a minimal Vite setup, and a robust GitHub Pages deployment workflow. Following the scripts and configurations outlined here ensures efficient development, reliable builds, and smooth production deployments.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Appendix A: Key Paths and Responsibilities
- HTML entrypoint: mounts the React root and loads the TSX entry script
- Application shell: orchestrates navigation and page rendering
- Styles: centralized dark theme and responsive layout
- Types and mocks: shared types and sample data for components

**Section sources**
- [index.html](file://index.html#L1-L20)
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [src/index.css](file://src/index.css#L1-L745)
- [src/types.ts](file://src/types.ts#L1-L24)
- [src/data/mock.ts](file://src/data/mock.ts#L1-L118)