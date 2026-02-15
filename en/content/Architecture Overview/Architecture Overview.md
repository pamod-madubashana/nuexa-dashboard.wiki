# Architecture Overview

<cite>
**Referenced Files in This Document**
- [src/App.tsx](file://src/App.tsx)
- [src/main.tsx](file://src/main.tsx)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx)
- [src/components/TopBar.tsx](file://src/components/TopBar.tsx)
- [src/components/Icon.tsx](file://src/components/Icon.tsx)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx)
- [src/pages/HistoryPage.tsx](file://src/pages/HistoryPage.tsx)
- [src/pages/TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx)
- [src/data/mock.ts](file://src/data/mock.ts)
- [src/types.ts](file://src/types.ts)
- [src/index.css](file://src/index.css)
- [vite.config.ts](file://vite.config.ts)
- [package.json](file://package.json)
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
This document describes the architecture of the NUEXA Financial Dashboard. It focuses on the component-based design centered around the App component, the routing and layout composition, the design system built with CSS custom properties and responsive patterns, the data flow from mock generators to page components and UI rendering, the TypeScript type system and its role in type safety, and the build system powered by Vite. Architectural patterns such as composition, a factory-like icon system, and observer-like navigation state updates are highlighted.

## Project Structure
The project follows a feature-based and layer-based organization:
- Entry point initializes React and mounts the root App.
- App composes the sidebar, top bar, and content area, managing active navigation state.
- Pages implement domain-specific dashboards and lists.
- Shared components encapsulate UI primitives like icons and navigation.
- Design tokens are centralized in CSS custom properties.
- Mock data generators supply static datasets to pages.
- Vite config integrates React fast refresh and builds the app.

```mermaid
graph TB
A["main.tsx<br/>Mount App"] --> B["App.tsx<br/>Central orchestrator"]
B --> C["Sidebar.tsx<br/>Navigation"]
B --> D["TopBar.tsx<br/>Header actions"]
B --> E["Pages<br/>Dashboard/History/Transactions"]
E --> F["mock.ts<br/>KPIs, transactions, charts"]
G["Icon.tsx<br/>Factory-like icon renderer"] --> C
G --> D
H["index.css<br/>CSS custom properties"] --> B
H --> C
H --> D
H --> E
```

**Diagram sources**
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [src/components/TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [src/components/Icon.tsx](file://src/components/Icon.tsx#L1-L209)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [src/pages/HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [src/pages/TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [src/data/mock.ts](file://src/data/mock.ts#L1-L118)
- [src/index.css](file://src/index.css#L1-L745)

**Section sources**
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [src/components/TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [src/components/Icon.tsx](file://src/components/Icon.tsx#L1-L209)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [src/pages/HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [src/pages/TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [src/data/mock.ts](file://src/data/mock.ts#L1-L118)
- [src/index.css](file://src/index.css#L1-L745)

## Core Components
- App orchestrates navigation items, maintains active state, and renders the selected page.
- Sidebar renders navigation items and maps each item to an icon via a lookup table.
- TopBar displays the current page title and header actions.
- Icon implements a factory-like switch statement to render SVG icons.
- Pages consume mock data and render domain-specific UI.

Key responsibilities and interactions:
- Navigation state is a single source of truth in App, propagated down to Sidebar and TopBar.
- Pages import mock datasets and format data for rendering.
- CSS custom properties unify theming and enable responsive layouts.

**Section sources**
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [src/components/TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [src/components/Icon.tsx](file://src/components/Icon.tsx#L1-L209)
- [src/data/mock.ts](file://src/data/mock.ts#L1-L118)

## Architecture Overview
The system uses a composition-based architecture:
- App composes Sidebar, TopBar, and the active Page.
- Pages compose reusable UI patterns (KPI cards, charts, tables).
- Data flows from mock generators to page components and into UI rendering.

```mermaid
sequenceDiagram
participant U as "User"
participant SB as "Sidebar"
participant APP as "App"
participant TB as "TopBar"
participant PG as "Page"
U->>SB : Click navigation item
SB->>APP : onChange(activeId)
APP->>APP : setState(activeId)
APP->>TB : Render with activeId
APP->>PG : Render active page
PG->>PG : Consume mock data
PG-->>U : Rendered UI
```

**Diagram sources**
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [src/components/TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [src/pages/HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [src/pages/TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [src/data/mock.ts](file://src/data/mock.ts#L1-L118)

## Detailed Component Analysis

### App Component
- Central orchestrator: defines navigation items, holds active state, and renders the layout.
- Composition: renders Sidebar, TopBar, and the active page.
- State management: uses local state for active navigation item.

```mermaid
flowchart TD
Start(["Render App"]) --> BuildNav["Build nav items"]
BuildNav --> InitState["Initialize active state"]
InitState --> RenderLayout["Render app frame"]
RenderLayout --> RenderSidebar["Render Sidebar with items/active/onchange"]
RenderLayout --> RenderMain["Render main content"]
RenderMain --> RenderTopBar["Render TopBar with active"]
RenderMain --> RenderPage["Render active page"]
RenderPage --> End(["UI Mounted"])
```

**Diagram sources**
- [src/App.tsx](file://src/App.tsx#L1-L48)

**Section sources**
- [src/App.tsx](file://src/App.tsx#L1-L48)

### Sidebar Component
- Accepts items, active id, and change handler.
- Uses a mapping from NavItemId to icon name.
- Renders a button for each item and applies active styles.

```mermaid
classDiagram
class Sidebar {
+items : NavItem[]
+active : NavItemId
+onChange(id : NavItemId) void
+render() : JSX.Element
}
class Icon {
+name : IconName
+size : number
+render() : JSX.Element
}
Sidebar --> Icon : "uses"
```

**Diagram sources**
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [src/components/Icon.tsx](file://src/components/Icon.tsx#L1-L209)

**Section sources**
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [src/components/Icon.tsx](file://src/components/Icon.tsx#L1-L209)

### TopBar Component
- Displays the current page title based on active NavItemId.
- Provides header actions (filter/sort) with icons.

```mermaid
classDiagram
class TopBar {
+active : NavItemId
+render() : JSX.Element
}
class Icon {
+name : IconName
+render() : JSX.Element
}
TopBar --> Icon : "uses"
```

**Diagram sources**
- [src/components/TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [src/components/Icon.tsx](file://src/components/Icon.tsx#L1-L209)

**Section sources**
- [src/components/TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [src/components/Icon.tsx](file://src/components/Icon.tsx#L1-L209)

### Icon Factory Pattern
- A discriminated union of icon names drives a switch statement.
- Returns SVG elements with shared attributes and per-icon paths.
- Enables centralized icon maintenance and consistent sizing.

```mermaid
flowchart TD
A["Icon(name)"] --> B{"Switch name"}
B --> |spark| C["Render spark SVG"]
B --> |grid| D["Render grid SVG"]
B --> |revenue| E["Render revenue SVG"]
B --> |history| F["Render history SVG"]
B --> |profits| G["Render profits SVG"]
B --> |transactions| H["Render transactions SVG"]
B --> |logout| I["Render logout SVG"]
B --> |filter| J["Render filter SVG"]
B --> |chevDown| K["Render chevDown SVG"]
B --> |pencil| L["Render pencil SVG"]
C --> M["Return SVG element"]
D --> M
E --> M
F --> M
G --> M
H --> M
I --> M
J --> M
K --> M
L --> M
```

**Diagram sources**
- [src/components/Icon.tsx](file://src/components/Icon.tsx#L1-L209)

**Section sources**
- [src/components/Icon.tsx](file://src/components/Icon.tsx#L1-L209)

### Data Flow: Mock Generators to UI
- Mock data includes KPIs, recent transactions, top spender, series for charts, and typed transaction arrays.
- Pages import these datasets and format values for display.
- Charts compute geometry and hover interactions locally within page components.

```mermaid
sequenceDiagram
participant MG as "mock.ts"
participant DP as "DashboardPage"
participant HP as "HistoryPage"
participant TP as "TransactionsPage"
MG-->>DP : Export datasets
MG-->>HP : Export transactions
MG-->>TP : Export transactions
DP-->>DP : Format money, compute gradients
HP-->>HP : Format money, status classes
TP-->>TP : Filter by status, compute counts
```

**Diagram sources**
- [src/data/mock.ts](file://src/data/mock.ts#L1-L118)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [src/pages/HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [src/pages/TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)

**Section sources**
- [src/data/mock.ts](file://src/data/mock.ts#L1-L118)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [src/pages/HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [src/pages/TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)

### TypeScript Type System
- NavItemId and NavItem define navigation identifiers and labels.
- TxStatus and Transaction define typed transaction records.
- Pages use these types to ensure type-safe props and state.

```mermaid
classDiagram
class NavItemId {
<<union>>
+"dashboard"
+"revenue"
+"history"
+"profits"
+"transactions"
}
class NavItem {
+id : NavItemId
+label : string
}
class TxStatus {
<<union>>
+"Success"
+"Failed"
+"Processing"
}
class Transaction {
+id : string
+sender : Sender
+recipient : Recipient
+amount : number
+cardRef : string
+status : TxStatus
}
class Sender {
+name : string
+handle : string
}
class Recipient {
+name : string
+handle : string
}
Transaction --> Sender : "has"
Transaction --> Recipient : "has"
```

**Diagram sources**
- [src/types.ts](file://src/types.ts#L1-L24)

**Section sources**
- [src/types.ts](file://src/types.ts#L1-L24)

### Design System: CSS Custom Properties, Dark Theme, Responsive Patterns
- CSS custom properties in :root define colors, shadows, strokes, and typography.
- Dark theme is achieved through dark backgrounds, subtle panels, and strong contrast via custom properties.
- Responsive patterns use CSS Grid, clamp, and media queries to adapt layouts across breakpoints.

```mermaid
flowchart TD
Root[":root custom properties"] --> Theme["Dark theme tokens"]
Theme --> Layout["Grid-based layout"]
Layout --> Responsive["Media queries & clamp()"]
Responsive --> Components["Components use var(--tokens)"]
```

**Diagram sources**
- [src/index.css](file://src/index.css#L1-L745)

**Section sources**
- [src/index.css](file://src/index.css#L1-L745)

### Page Components: Composition and Rendering
- DashboardPage composes KPIs, charts, and transaction lists.
- HistoryPage and TransactionsPage render tabular data with status badges and filtering.

```mermaid
graph LR
DP["DashboardPage"] --> KPI["KPI Cards"]
DP --> Chart1["LineChart"]
DP --> Chart2["RevenueDonut"]
DP --> Chart3["BarChart"]
HP["HistoryPage"] --> Table["History Table"]
TP["TransactionsPage"] --> Filters["Status Filters"]
TP --> Table2["Transactions Table"]
```

**Diagram sources**
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [src/pages/HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [src/pages/TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)

**Section sources**
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [src/pages/HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [src/pages/TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)

## Dependency Analysis
- Runtime dependencies: React and React DOM.
- Dev dependencies: Vite, React plugin, TypeScript, ESLint.
- Build pipeline: TypeScript compiles, Vite bundles and serves.

```mermaid
graph TB
Pkg["package.json"] --> Vite["vite.config.ts"]
Pkg --> Types["TypeScript"]
Pkg --> ESLint["ESLint"]
Vite --> ReactPlugin["@vitejs/plugin-react"]
Pkg --> React["react"]
Pkg --> ReactDOM["react-dom"]
```

**Diagram sources**
- [package.json](file://package.json#L1-L31)
- [vite.config.ts](file://vite.config.ts#L1-L11)

**Section sources**
- [package.json](file://package.json#L1-L31)
- [vite.config.ts](file://vite.config.ts#L1-L11)

## Performance Considerations
- Local state management in App keeps navigation updates efficient.
- Pages compute chart geometry and hover states internally, minimizing prop drilling.
- CSS custom properties reduce style recalculation overhead and enable smooth dark theme transitions.
- Media queries and clamp improve responsiveness without heavy JavaScript.

## Troubleshooting Guide
- Navigation not updating: verify active state propagation from App to Sidebar and TopBar.
- Icons missing: ensure the icon name exists in the IconName union and switch branch.
- Styles not applying: check CSS custom property names and media query breakpoints.
- Build errors: confirm TypeScript configuration and Vite plugin setup.

## Conclusion
The NUEXA Financial Dashboard employs a clean, composition-based architecture with a central App orchestrator, a factory-like icon system, and a robust design system grounded in CSS custom properties. Data flows from mock generators into typed page components, which render responsive, theme-consistent UI. The Vite-powered build system supports a fast development workflow with hot module replacement and optimized production builds.