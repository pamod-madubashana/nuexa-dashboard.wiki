# TypeScript Setup

<cite>
**Referenced Files in This Document**
- [tsconfig.json](file://tsconfig.json)
- [tsconfig.app.json](file://tsconfig.app.json)
- [tsconfig.node.json](file://tsconfig.node.json)
- [package.json](file://package.json)
- [vite.config.ts](file://vite.config.ts)
- [src/types.ts](file://src/types.ts)
- [src/App.tsx](file://src/App.tsx)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx)
- [src/components/TopBar.tsx](file://src/components/TopBar.tsx)
- [src/components/Icon.tsx](file://src/components/Icon.tsx)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx)
- [src/data/mock.ts](file://src/data/mock.ts)
- [eslint.config.js](file://eslint.config.js)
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
This document explains the multi-environment TypeScript configuration used in this React project, covering application and Node configurations, compiler options, module resolution, strictness settings, and type safety patterns. It also provides guidance on extending shared types, adding new interfaces, and maintaining consistency across components, along with common compilation issues and best practices for React + TypeScript development.

## Project Structure
The project uses a dual TypeScript configuration model:
- A root composite configuration that references two environment-specific configurations.
- An application configuration for browser/runtime code.
- A Node configuration for Vite config and tooling.

```mermaid
graph TB
Root["tsconfig.json<br/>Composite config"] --> AppCfg["tsconfig.app.json<br/>App config"]
Root --> NodeCfg["tsconfig.node.json<br/>Node/Vite config"]
AppCfg --> Src["src/**/*<br/>React app code"]
NodeCfg --> ViteCfg["vite.config.ts<br/>Tooling config"]
Dev["package.json<br/>Scripts & deps"] --> Vite["Vite dev server"]
Build["package.json<br/>Scripts & deps"] --> TSC["tsc -b<br/>TypeScript build"]
Build --> ViteBuild["Vite build"]
Vite --> AppCfg
ViteBuild --> AppCfg
```

**Diagram sources**
- [tsconfig.json](file://tsconfig.json#L1-L8)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)
- [package.json](file://package.json#L6-L11)
- [vite.config.ts](file://vite.config.ts#L1-L11)

**Section sources**
- [tsconfig.json](file://tsconfig.json#L1-L8)
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)
- [package.json](file://package.json#L6-L11)
- [vite.config.ts](file://vite.config.ts#L1-L11)

## Core Components
- Composite configuration: Delegates to app and Node configs via references.
- Application configuration:
  - Targets modern environments and enables bundler module resolution.
  - Uses JSX with React pragma and strict linting flags.
  - Skips library checks for faster builds.
- Node configuration:
  - Targets Node runtime and enables bundler module resolution.
  - Skips library checks and enforces strict linting.
- Tooling integration:
  - Vite runs with React plugin and respects TS configs.
  - Scripts orchestrate dev, build, and preview flows.

Key configuration highlights:
- Module resolution: Bundler mode with verbatim module syntax and explicit TS extension importing.
- Strictness: Full strict mode enabled with unused/local/switch checks.
- Types: Explicitly includes Vite client types for app and Node types for tooling.

**Section sources**
- [tsconfig.json](file://tsconfig.json#L1-L8)
- [tsconfig.app.json](file://tsconfig.app.json#L2-L26)
- [tsconfig.node.json](file://tsconfig.node.json#L2-L24)
- [package.json](file://package.json#L6-L11)
- [vite.config.ts](file://vite.config.ts#L1-L11)

## Architecture Overview
The TypeScript architecture separates concerns between application code and tooling:
- Application code (React) is configured under the app TS config and compiled/bundled by Vite.
- Vite’s own configuration is handled by the Node TS config and compiled by tsc in build scripts.

```mermaid
graph TB
subgraph "TypeScript Configurations"
A["tsconfig.app.json<br/>App code: src/**/*"]
N["tsconfig.node.json<br/>Node/Vite: vite.config.ts"]
end
subgraph "Tooling"
V["Vite dev/build"]
ESL["ESLint + TypeScript rules"]
end
subgraph "Runtime"
R["Browser Runtime"]
C["React App"]
end
A --> V
N --> V
V --> R
R --> C
ESL --> A
```

**Diagram sources**
- [tsconfig.app.json](file://tsconfig.app.json#L1-L29)
- [tsconfig.node.json](file://tsconfig.node.json#L1-L27)
- [vite.config.ts](file://vite.config.ts#L1-L11)
- [eslint.config.js](file://eslint.config.js#L1-L24)

## Detailed Component Analysis

### Shared Type Definitions and Usage Patterns
The project centralizes shared types in a single module and reuses them across components and pages. This ensures consistent type safety and reduces duplication.

```mermaid
erDiagram
NAVITEM_ID {
enum value
}
NAVITEM {
enum id
string label
}
TXSTATUS {
enum value
}
TRANSACTION {
string id
object sender
object recipient
number amount
string cardRef
enum status
}
NAVITEM_ID ||--o{ NAVITEM : "used_by"
TXSTATUS ||--o{ TRANSACTION : "status_of"
```

- NavItemId: Discriminated union of navigation identifiers.
- NavItem: Shape for sidebar navigation entries.
- TxStatus: Discriminated union of transaction statuses.
- Transaction: Shape for transaction records.

Usage patterns:
- Components consume NavItemId and NavItem to render navigation and derive icons and labels.
- Pages import mock data typed as Transaction arrays to ensure data contracts remain consistent.

**Diagram sources**
- [src/types.ts](file://src/types.ts#L1-L24)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L2-L8)
- [src/components/TopBar.tsx](file://src/components/TopBar.tsx#L2-L6)
- [src/data/mock.ts](file://src/data/mock.ts#L1-L118)

**Section sources**
- [src/types.ts](file://src/types.ts#L1-L24)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L2-L8)
- [src/components/TopBar.tsx](file://src/components/TopBar.tsx#L2-L6)
- [src/data/mock.ts](file://src/data/mock.ts#L1-L118)

### Type Safety Patterns in Components
- Strong prop typing: Components accept typed props and enforce shape correctness at compile time.
- Discriminated unions: Enums and unions (e.g., NavItemId, TxStatus) prevent invalid values and enable exhaustive checks.
- Record-based mappings: Lookup tables keyed by discriminated unions ensure type-safe rendering of icons and labels.
- Local type declarations: Inner types (e.g., hover points, chart segments) encapsulate component-specific shapes.

Example patterns observed:
- Sidebar props typed with NavItem[] and NavItemId, ensuring active item selection matches the union type.
- TopBar uses a record mapping NavItemId to display titles, preventing typos and ensuring completeness.
- Icon component defines a closed set of icon names, enforcing valid icon usage.

**Section sources**
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L4-L16)
- [src/components/TopBar.tsx](file://src/components/TopBar.tsx#L8-L14)
- [src/components/Icon.tsx](file://src/components/Icon.tsx#L3-L21)

### Extending Type Definitions
Guidance for adding new types and maintaining consistency:
- Add new types to the shared types module to keep them centralized.
- Prefer discriminated unions for enums to leverage exhaustiveness checking.
- Use readonly arrays and as const assertions for literal data to preserve precise types.
- Keep component-local types private to avoid leaking implementation details.

Reference locations for extending types:
- Central type definitions: [src/types.ts](file://src/types.ts#L1-L24)
- Component usage sites: [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L2-L8), [src/components/TopBar.tsx](file://src/components/TopBar.tsx#L2-L6), [src/components/Icon.tsx](file://src/components/Icon.tsx#L3-L21)

**Section sources**
- [src/types.ts](file://src/types.ts#L1-L24)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L2-L8)
- [src/components/TopBar.tsx](file://src/components/TopBar.tsx#L2-L6)
- [src/components/Icon.tsx](file://src/components/Icon.tsx#L3-L21)

### Compiler Options and Strict Mode Settings
- Target and libraries: Modern targets with DOM APIs for app code; ESNext for Node/tooling.
- Module resolution: Bundler mode with verbatim module syntax and forced module detection.
- Emit control: No emit for type-checking modes; Vite handles bundling.
- Strictness: Full strict mode plus unused/local/switch/fallthrough checks.
- JSX: React JSX transform with a dedicated pragma.
- Types: Explicit inclusion of Vite client types for app and Node types for tooling.

These settings collectively improve type safety, reduce runtime errors, and streamline bundling.

**Section sources**
- [tsconfig.app.json](file://tsconfig.app.json#L2-L26)
- [tsconfig.node.json](file://tsconfig.node.json#L2-L24)

### Module Resolution Strategies
- Bundler mode: Aligns with Vite’s resolution and emits, minimizing compatibility issues.
- Verbatim module syntax: Preserves original import/export syntax for better interop.
- Forced module detection: Ensures accurate module recognition during type-checking.
- Allow importing TS extensions: Enables seamless TS-to-TS imports without .js suffixes.

**Section sources**
- [tsconfig.app.json](file://tsconfig.app.json#L12-L15)
- [tsconfig.node.json](file://tsconfig.node.json#L10-L14)

### Path Mapping and References
- Path mapping is not explicitly configured in the provided files; the project relies on default resolution.
- Composite configuration uses project references to separate app and Node configs, enabling incremental builds and isolated type-checking.

**Section sources**
- [tsconfig.json](file://tsconfig.json#L2-L6)
- [tsconfig.app.json](file://tsconfig.app.json#L27-L28)
- [tsconfig.node.json](file://tsconfig.node.json#L25-L26)

### Build and Development Scripts
- Dev: Runs Vite dev server with React plugin.
- Build: Performs a build-time compilation pass followed by Vite build.
- Preview: Serves built assets locally.

**Section sources**
- [package.json](file://package.json#L6-L11)
- [vite.config.ts](file://vite.config.ts#L5-L10)

## Dependency Analysis
The TypeScript configuration depends on:
- Vite for module resolution and bundling.
- React plugin for JSX transformation and React Refresh.
- ESLint with TypeScript rules for linting and consistency.

```mermaid
graph LR
Pkg["package.json<br/>Scripts & deps"] --> VCfg["vite.config.ts"]
Pkg --> TSCfg["tsconfig.*.json"]
VCfg --> Vite["Vite"]
TSCfg --> Vite
ESL["eslint.config.js"] --> TSCfg
```

**Diagram sources**
- [package.json](file://package.json#L6-L11)
- [vite.config.ts](file://vite.config.ts#L1-L11)
- [tsconfig.json](file://tsconfig.json#L1-L8)
- [eslint.config.js](file://eslint.config.js#L1-L24)

**Section sources**
- [package.json](file://package.json#L6-L11)
- [vite.config.ts](file://vite.config.ts#L1-L11)
- [tsconfig.json](file://tsconfig.json#L1-L8)
- [eslint.config.js](file://eslint.config.js#L1-L24)

## Performance Considerations
- Skip library checks: Reduces type-checking overhead by skipping DefinitelyTyped packages.
- No emit in type-checking configs: Prevents redundant transpilation; Vite handles bundling.
- Bundler module resolution: Aligns with Vite’s optimized resolution pipeline.
- Strictness: Early detection of potential runtime issues reduces debugging time and improves reliability.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common TypeScript compilation issues and remedies:
- Module not found or incorrect extension:
  - Ensure imports match actual file extensions and use verbatim module syntax.
  - Verify allow importing TS extensions is enabled in configs.
- JSX pragma or React import errors:
  - Confirm JSX option is set to the React pragma and React types are installed.
- Strict mode failures:
  - Review unused locals/parameters and switch fallthrough cases; enable strict mode flags progressively.
- Vite-related type errors:
  - Add explicit types for Vite-specific globals and ensure Vite client types are included.

Validation and linting:
- ESLint is configured with TypeScript recommended rules and React hooks/refresh presets for consistent code quality.

**Section sources**
- [tsconfig.app.json](file://tsconfig.app.json#L12-L15)
- [tsconfig.app.json](file://tsconfig.app.json#L17-L25)
- [eslint.config.js](file://eslint.config.js#L8-L23)

## Conclusion
This project employs a clean, multi-environment TypeScript setup with strict type safety and modern module resolution. The composite configuration isolates app and Node concerns, while shared types and disciplined patterns ensure consistency across components. Following the extension and maintenance guidelines will help sustain type safety as the codebase evolves.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Best Practices for React + TypeScript Development
- Centralize shared types to minimize duplication and improve maintainability.
- Prefer discriminated unions for enums to enable exhaustive checks.
- Use readonly primitives and arrays to prevent accidental mutations.
- Keep component-local types scoped to the file to avoid leaking implementation details.
- Leverage ESLint with TypeScript rules to enforce style and correctness.

[No sources needed since this section provides general guidance]