# Getting Started

<cite>
**Referenced Files in This Document**
- [package.json](file://package.json)
- [README.md](file://README.md)
- [vite.config.ts](file://vite.config.ts)
- [tsconfig.json](file://tsconfig.json)
- [tsconfig.app.json](file://tsconfig.app.json)
- [tsconfig.node.json](file://tsconfig.node.json)
- [eslint.config.js](file://eslint.config.js)
- [index.html](file://index.html)
- [src/main.tsx](file://src/main.tsx)
- [src/App.tsx](file://src/App.tsx)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx)
- [src/types.ts](file://src/types.ts)
- [src/data/mock.ts](file://src/data/mock.ts)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx)
- [src/index.css](file://src/index.css)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Prerequisites](#prerequisites)
3. [Installation](#installation)
4. [Development Environment Setup](#development-environment-setup)
5. [First Run](#first-run)
6. [Project Structure](#project-structure)
7. [Available Scripts](#available-scripts)
8. [Architecture Overview](#architecture-overview)
9. [Browser Compatibility](#browser-compatibility)
10. [Recommended Development Tools](#recommended-development-tools)
11. [Troubleshooting](#troubleshooting)
12. [Conclusion](#conclusion)

## Introduction
This guide helps you quickly set up and run the NUEXA Financial Dashboard, a React and TypeScript application powered by Vite. It covers prerequisites, installation, development workflow, project structure, and common troubleshooting steps. Whether you're new to React/Vite or an experienced developer, you can get productive right away.

## Prerequisites
- Node.js: Use a current LTS version compatible with the project’s toolchain. The project specifies modern tooling and targets ES2022/ES2023 environments via TypeScript and Vite configuration.
- Package manager: npm is used by the project scripts and lock file.

Key indicators from the repository:
- TypeScript compiler targets align with ES2022/ES2023.
- Vite is configured for modern bundler mode.
- React 19 is used for the UI runtime.

**Section sources**
- [tsconfig.app.json](file://tsconfig.app.json#L2-L25)
- [tsconfig.node.json](file://tsconfig.node.json#L2-L23)
- [vite.config.ts](file://vite.config.ts#L1-L11)
- [package.json](file://package.json#L12-L28)

## Installation
Follow these steps to prepare your local environment:

1. Install dependencies
   - From the repository root, run:
     ```
     npm ci
     ```
   - This installs all dependencies defined in the manifest and lock file.

2. Verify your environment
   - Confirm Node.js and npm versions meet the project’s expectations (modern LTS recommended).
   - Ensure your shell supports ES modules and the Vite dev server.

3. Optional: Configure TypeScript and ESLint
   - The project includes TypeScript configurations and ESLint flat config. You can run:
     - Lint checks: `npm run lint`
     - Build verification: `npm run build`

**Section sources**
- [package.json](file://package.json#L6-L11)
- [eslint.config.js](file://eslint.config.js#L1-L24)
- [tsconfig.json](file://tsconfig.json#L1-L8)

## Development Environment Setup
- IDE/editor: Use a TypeScript-friendly editor with React and ESLint integrations.
- Recommended extensions:
  - TypeScript and React TypeScript completions
  - ESLint extension for real-time feedback
- Environment variables: The Vite config supports an optional base path override via an environment variable. If you need a custom base path, set the variable accordingly before running the dev server.

What the setup provides:
- Hot Module Replacement (HMR) via Vite
- React Fast Refresh
- TypeScript type checking in editor and build pipeline
- ESLint with recommended rules for React and TypeScript

**Section sources**
- [vite.config.ts](file://vite.config.ts#L5-L10)
- [eslint.config.js](file://eslint.config.js#L1-L24)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)

## First Run
Launch the development server:

- Start the dev server:
  ```
  npm run dev
  ```
- Open the URL shown in the terminal (typically http://localhost:5173).

What happens:
- Vite builds the app in memory with HMR enabled.
- The React app renders inside the root element defined in the HTML file.
- The sidebar navigation controls which page component is displayed.

**Section sources**
- [package.json](file://package.json#L7-L7)
- [index.html](file://index.html#L15-L17)
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L11-L47)

## Project Structure
High-level layout and responsibilities:
- src/main.tsx: Application entry point that mounts the root React component.
- src/App.tsx: Root component orchestrating navigation and page rendering.
- src/components/: Shared UI components (e.g., Sidebar, TopBar).
- src/pages/: Page-level components (e.g., DashboardPage, RevenuePage).
- src/data/mock.ts: Mock datasets used by pages for charts and KPIs.
- src/types.ts: Type definitions for navigation and transaction data.
- vite.config.ts: Vite configuration enabling the React plugin and optional base path.
- tsconfig.*.json: Separate configurations for app and node tooling.
- eslint.config.js: ESLint flat configuration with recommended rules.
- index.html: Minimal HTML shell with preconnected fonts and root mount point.

```mermaid
graph TB
A["index.html<br/>Root mount point"] --> B["src/main.tsx<br/>Entry point"]
B --> C["src/App.tsx<br/>Root component"]
C --> D["src/components/Sidebar.tsx<br/>Navigation"]
C --> E["src/pages/DashboardPage.tsx<br/>Dashboard content"]
E --> F["src/data/mock.ts<br/>Mock datasets"]
C --> G["src/types.ts<br/>Type definitions"]
H["vite.config.ts<br/>Vite config"] --> B
I["tsconfig.app.json<br/>App TS config"] -.-> B
J["tsconfig.node.json<br/>Node TS config"] -.-> H
K["eslint.config.js<br/>Lint rules"] -.-> B
```

**Diagram sources**
- [index.html](file://index.html#L15-L17)
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L11-L47)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L614)
- [src/data/mock.ts](file://src/data/mock.ts#L1-L118)
- [src/types.ts](file://src/types.ts#L1-L24)
- [vite.config.ts](file://vite.config.ts#L5-L10)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)
- [eslint.config.js](file://eslint.config.js#L1-L24)

**Section sources**
- [index.html](file://index.html#L1-L20)
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [src/data/mock.ts](file://src/data/mock.ts#L1-L118)
- [src/types.ts](file://src/types.ts#L1-L24)
- [vite.config.ts](file://vite.config.ts#L1-L11)
- [tsconfig.json](file://tsconfig.json#L1-L8)

## Available Scripts
The project defines the following npm scripts:

- dev: Starts the Vite development server with HMR.
- build: Runs TypeScript project references build followed by Vite production build.
- lint: Executes ESLint across the project.
- preview: Serves the production build locally for testing.

Usage examples:
- Start development: `npm run dev`
- Build for production: `npm run build`
- Run linter: `npm run lint`
- Preview production bundle: `npm run preview`

**Section sources**
- [package.json](file://package.json#L6-L11)

## Architecture Overview
The runtime architecture ties together the HTML shell, React root, routing via state, and page components:

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant HTML as "index.html"
participant Main as "src/main.tsx"
participant App as "src/App.tsx"
participant Sidebar as "src/components/Sidebar.tsx"
participant Page as "src/pages/DashboardPage.tsx"
Browser->>HTML : Load page
HTML->>Main : Import module script
Main->>App : Render root component
App->>Sidebar : Pass navigation items and handlers
Sidebar-->>App : Emit navigation change
App->>Page : Render selected page content
Page-->>Browser : Interactive charts and data
```

How navigation works:
- App maintains active navigation state.
- Sidebar renders items and invokes callbacks to update active item.
- App conditionally renders the matching page component.

**Diagram sources**
- [index.html](file://index.html#L15-L17)
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L11-L47)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L614)

**Section sources**
- [src/App.tsx](file://src/App.tsx#L11-L47)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L614)

## Browser Compatibility
- The project targets modern JavaScript environments aligned with ES2022/ES2023 via TypeScript configuration.
- Vite serves modern JS by default; ensure your supported browsers match the target settings.
- The UI relies on CSS features and SVG graphics commonly available in modern browsers.

Recommendation:
- Test on recent versions of Chrome, Firefox, Safari, and Edge.
- If you need legacy browser support, adjust TypeScript targets and polyfills accordingly.

**Section sources**
- [tsconfig.app.json](file://tsconfig.app.json#L2-L25)
- [tsconfig.node.json](file://tsconfig.node.json#L2-L23)
- [vite.config.ts](file://vite.config.ts#L7-L7)

## Recommended Development Tools
- Editor/IDE: VS Code with extensions for TypeScript, React, and ESLint.
- Terminal: A modern terminal with npm integration.
- Optional: Browser devtools for inspecting React components and network requests.

## Troubleshooting
Common setup and runtime issues:

- Port already in use
  - Symptom: Dev server fails to start with a port conflict.
  - Resolution: Stop the conflicting process or configure Vite to use another port.

- Missing dependencies after clone
  - Symptom: Errors when running dev/build/lint.
  - Resolution: Reinstall dependencies using the project’s lock file to ensure deterministic installs.

- TypeScript errors in editor or build
  - Symptom: Type errors during development or build.
  - Resolution: Ensure your editor is using the project’s TypeScript version and configurations. Run the build to surface type issues.

- ESLint warnings or errors
  - Symptom: Lint failures.
  - Resolution: Fix reported issues or run the linter to review suggestions.

- Unexpected base path in production builds
  - Symptom: Assets not loading correctly when hosted under a sub-path.
  - Resolution: Set the environment variable for base path as configured in the Vite config before building.

- Fonts not loading
  - Symptom: UI text appears unstyled or fallback fonts render.
  - Resolution: Confirm network accessibility of the preconnected font URLs.

- React version mismatch
  - Symptom: Runtime errors related to hooks or React internals.
  - Resolution: Align installed React packages with the versions declared in the project.

**Section sources**
- [vite.config.ts](file://vite.config.ts#L7-L7)
- [package.json](file://package.json#L12-L28)
- [eslint.config.js](file://eslint.config.js#L1-L24)
- [README.md](file://README.md#L1-L74)

## Conclusion
You now have everything needed to install dependencies, start the development server, and explore the NUEXA Financial Dashboard. Use the provided scripts, understand the project structure, and leverage the included TypeScript and ESLint configurations for a smooth development experience. If you encounter issues, refer to the troubleshooting section or adjust your environment to match the project’s modern toolchain.