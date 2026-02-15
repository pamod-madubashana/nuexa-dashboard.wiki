# Code Quality Tools

<cite>
**Referenced Files in This Document**
- [eslint.config.js](file://eslint.config.js)
- [package.json](file://package.json)
- [README.md](file://README.md)
- [tsconfig.json](file://tsconfig.json)
- [tsconfig.app.json](file://tsconfig.app.json)
- [tsconfig.node.json](file://tsconfig.node.json)
- [vite.config.ts](file://vite.config.ts)
- [src/main.tsx](file://src/main.tsx)
- [src/App.tsx](file://src/App.tsx)
- [src/types.ts](file://src/types.ts)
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
This document explains the code quality and linting configuration for the project. It covers the ESLint setup with React-specific plugins and TypeScript-aware rules, the linting configuration and enforcement, automated checks via scripts, editor integration guidance, and troubleshooting tips. It also outlines formatting expectations, import ordering practices, and TypeScript-specific linting behavior derived from the current configuration.

## Project Structure
The code quality toolchain centers on a flat ESLint configuration that targets TypeScript/TSX files, combined with TypeScript compiler options that enforce strictness and unused code detection. Vite is the build tool and integrates with React fast refresh.

```mermaid
graph TB
subgraph "Tooling"
ESL["ESLint config<br/>eslint.config.js"]
PKG["Package scripts<br/>package.json"]
TSC_APP["TypeScript app options<br/>tsconfig.app.json"]
TSC_NODE["TypeScript node options<br/>tsconfig.node.json"]
VITE["Vite config<br/>vite.config.ts"]
end
subgraph "Source"
SRC_MAIN["Entry point<br/>src/main.tsx"]
SRC_APP["App component<br/>src/App.tsx"]
TYPES["Shared types<br/>src/types.ts"]
end
ESL --> PKG
ESL --> TSC_APP
ESL --> TSC_NODE
VITE --> SRC_MAIN
SRC_MAIN --> SRC_APP
SRC_APP --> TYPES
```

**Diagram sources**
- [eslint.config.js](file://eslint.config.js#L8-L23)
- [package.json](file://package.json#L6-L11)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)
- [vite.config.ts](file://vite.config.ts#L1-L11)
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [src/types.ts](file://src/types.ts#L1-L24)

**Section sources**
- [eslint.config.js](file://eslint.config.js#L1-L24)
- [package.json](file://package.json#L1-L31)
- [tsconfig.json](file://tsconfig.json#L1-L8)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)
- [vite.config.ts](file://vite.config.ts#L1-L11)

## Core Components
- ESLint configuration: Flat config targeting TypeScript/TSX files, extending recommended sets for JavaScript, TypeScript, React Hooks, and React Refresh with Vite integration. It defines global ignores and language options.
- Scripts: A dedicated lint script runs ESLint across the repository.
- TypeScript compiler options: Strict mode and unused code diagnostics are enabled in both app and node configurations, aligning with linting rigor.
- Vite integration: React plugin is configured; React Refresh is integrated via ESLint plugin configuration.

Key implementation references:
- ESLint configuration export and extensions: [eslint.config.js](file://eslint.config.js#L8-L23)
- Lint script definition: [package.json](file://package.json#L9)
- TypeScript app strictness and unused diagnostics: [tsconfig.app.json](file://tsconfig.app.json#L19-L25)
- TypeScript node strictness and unused diagnostics: [tsconfig.node.json](file://tsconfig.node.json#L17-L23)
- Vite React plugin: [vite.config.ts](file://vite.config.ts#L8)

**Section sources**
- [eslint.config.js](file://eslint.config.js#L1-L24)
- [package.json](file://package.json#L6-L11)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)
- [vite.config.ts](file://vite.config.ts#L1-L11)

## Architecture Overview
The linting pipeline is orchestrated by ESLint using a flat configuration that:
- Targets TS/TSX files
- Extends recommended rule sets for JS, TypeScript, React Hooks, and React Refresh
- Uses TypeScript project inference via language options
- Integrates with Vite’s React fast refresh

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant CLI as "npm/yarn/pnpm"
participant ESL as "ESLint"
participant CFG as "eslint.config.js"
participant TS as "TypeScript compiler"
participant Vite as "Vite"
Dev->>CLI : Run "npm run lint"
CLI->>ESL : Invoke ESLint with current config
ESL->>CFG : Load flat config and extends
ESL->>TS : Resolve TS project for type-aware rules
ESL-->>Dev : Report lint findings
Note over ESL,Vite : React Refresh rules integrate with Vite's React plugin
```

**Diagram sources**
- [package.json](file://package.json#L9)
- [eslint.config.js](file://eslint.config.js#L8-L23)
- [tsconfig.app.json](file://tsconfig.app.json#L36-L42)
- [vite.config.ts](file://vite.config.ts#L8)

## Detailed Component Analysis

### ESLint Configuration
- Files targeted: TypeScript and TSX files.
- Extensions included:
  - JavaScript recommended rules
  - TypeScript recommended rules
  - React Hooks recommended rules
  - React Refresh recommended rules for Vite
- Global ignores: dist folder.
- Language options:
  - ECMAScript version set to 2020
  - Browser globals enabled
  - Parser options reference TypeScript projects for type-aware linting

```mermaid
flowchart TD
Start(["Load ESLint"]) --> ReadCfg["Read eslint.config.js"]
ReadCfg --> TargetFiles["Target TS/TSX files"]
TargetFiles --> ExtJS["Extend JS recommended"]
TargetFiles --> ExtTS["Extend TS recommended"]
TargetFiles --> ExtHooks["Extend React Hooks recommended"]
TargetFiles --> ExtRefresh["Extend React Refresh (Vite)"]
ExtJS --> LangOpts["Set language options"]
ExtTS --> LangOpts
ExtHooks --> LangOpts
ExtRefresh --> LangOpts
LangOpts --> ProjectInference["Resolve TS projects for type info"]
ProjectInference --> RunRules["Run rules against files"]
RunRules --> Report["Report findings"]
```

**Diagram sources**
- [eslint.config.js](file://eslint.config.js#L8-L23)
- [tsconfig.app.json](file://tsconfig.app.json#L36-L42)
- [tsconfig.node.json](file://tsconfig.node.json#L36-L42)

**Section sources**
- [eslint.config.js](file://eslint.config.js#L1-L24)

### TypeScript Integration and Linting
- Strictness and unused code diagnostics are enabled in both app and node TypeScript configurations.
- Type-aware linting can be enabled by switching to type-checked configurations and adding parser options pointing to the relevant tsconfig files.

```mermaid
flowchart TD
TSConf["TypeScript configs"] --> App["tsconfig.app.json"]
TSConf --> Node["tsconfig.node.json"]
App --> Strict["Strict mode"]
App --> Unused["Unused locals/parameters"]
Node --> Strict
Node --> Unused
Strict --> Lint["Type-aware linting"]
Unused --> Lint
```

**Diagram sources**
- [tsconfig.app.json](file://tsconfig.app.json#L19-L25)
- [tsconfig.node.json](file://tsconfig.node.json#L17-L23)

**Section sources**
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)
- [README.md](file://README.md#L16-L44)

### Editor Integration Guidance
- Install ESLint extension for your editor.
- Configure the editor to use the project’s ESLint binary and flat configuration.
- Ensure TypeScript project resolution is available so type-aware rules can function properly.

[No sources needed since this section provides general guidance]

### Running Linting Commands
- Use the lint script defined in the project to run ESLint across the repository.

Reference:
- [package.json](file://package.json#L9)

**Section sources**
- [package.json](file://package.json#L6-L11)

### Import Ordering and Formatting Standards
- The current ESLint configuration does not include explicit import sorting or stylistic formatting rules. Formatting is typically handled by separate tools (for example, Prettier) or left to editor formatters.
- If import ordering is desired, consider integrating an import sorting plugin and configuring it in the ESLint configuration.

[No sources needed since this section provides general guidance]

### Resolving Common Linting Issues
- Type-aware rule failures: Switch to type-checked configurations and ensure parser options reference the correct tsconfig files.
- React Refresh conflicts: Verify the React Refresh plugin is aligned with the Vite React plugin.
- Global ignores: Confirm ignored folders (for example, dist) are correctly excluded.

References:
- [eslint.config.js](file://eslint.config.js#L9)
- [README.md](file://README.md#L16-L44)

**Section sources**
- [eslint.config.js](file://eslint.config.js#L1-L24)
- [README.md](file://README.md#L14-L73)

## Dependency Analysis
The linting stack depends on ESLint, TypeScript, and related plugins. The configuration extends recommended rule sets and integrates with Vite’s React plugin.

```mermaid
graph LR
ESLINT["eslint (dev)"] --> CFG["eslint.config.js"]
TS["typescript (dev)"] --> CFG
TS_ESL["typescript-eslint (dev)"] --> CFG
REACT_HOOKS["eslint-plugin-react-hooks (dev)"] --> CFG
REACT_REFRESH["eslint-plugin-react-refresh (dev)"] --> CFG
VITE["vite (dev)"] --> VCFG["vite.config.ts"]
REACT_PLUGIN["@vitejs/plugin-react (dev)"] --> VCFG
CFG --> SRC["Source files"]
VCFG --> SRC
```

**Diagram sources**
- [package.json](file://package.json#L16-L29)
- [eslint.config.js](file://eslint.config.js#L1-L6)
- [vite.config.ts](file://vite.config.ts#L1-L11)

**Section sources**
- [package.json](file://package.json#L16-L29)
- [eslint.config.js](file://eslint.config.js#L1-L6)
- [vite.config.ts](file://vite.config.ts#L1-L11)

## Performance Considerations
- Using type-checked configurations increases lint time. Consider using recommended configurations during development and switching to type-checked variants in CI or pre-release checks.
- Keep the ESLint cache enabled and avoid unnecessary file globs to reduce scan time.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Lint command fails with missing parser options:
  - Add parser options to point to the TypeScript project files.
  - Reference: [README.md](file://README.md#L35-L43)
- React Refresh warnings:
  - Ensure the React Refresh plugin aligns with the Vite React plugin.
  - Reference: [eslint.config.js](file://eslint.config.js#L16)
- Ignored files still linted:
  - Verify global ignores exclude expected directories.
  - Reference: [eslint.config.js](file://eslint.config.js#L9)
- TypeScript diagnostics mismatch:
  - Align TypeScript strictness and unused code options with lint expectations.
  - References: [tsconfig.app.json](file://tsconfig.app.json#L19-L25), [tsconfig.node.json](file://tsconfig.node.json#L17-L23)

**Section sources**
- [README.md](file://README.md#L16-L44)
- [eslint.config.js](file://eslint.config.js#L9-L16)
- [tsconfig.app.json](file://tsconfig.app.json#L19-L25)
- [tsconfig.node.json](file://tsconfig.node.json#L17-L23)

## Conclusion
The project uses a modern, flat ESLint configuration that targets TypeScript/TSX files and extends recommended rule sets for JavaScript, TypeScript, React Hooks, and React Refresh with Vite integration. TypeScript configurations enforce strictness and unused code diagnostics. For advanced scenarios, type-aware linting can be enabled by switching to type-checked configurations and configuring parser options. Editors should be configured to use the project’s ESLint binary and flat config, and the provided lint script can be used to automate quality checks.