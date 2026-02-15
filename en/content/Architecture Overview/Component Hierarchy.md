# Component Hierarchy

<cite>
**Referenced Files in This Document**
- [App.tsx](file://src/App.tsx)
- [Sidebar.tsx](file://src/components/Sidebar.tsx)
- [TopBar.tsx](file://src/components/TopBar.tsx)
- [Icon.tsx](file://src/components/Icon.tsx)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx)
- [types.ts](file://src/types.ts)
- [main.tsx](file://src/main.tsx)
- [index.css](file://src/index.css)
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
This document explains the NUEXA component hierarchy and composition patterns. The App component acts as the central orchestrator, managing navigation state and rendering page components. The layout is composed of Sidebar, TopBar, and page components that collaborate to present a cohesive application interface. We detail prop relationships, state management patterns, and how the active navigation state controls content rendering. We also analyze the Icon component’s factory pattern for dynamic SVG generation and provide diagrams illustrating the component tree and data flow.

## Project Structure
The application follows a feature-based organization:
- Root orchestration: App component
- Layout components: Sidebar, TopBar
- Page components: DashboardPage, HistoryPage, ProfitsPage, RevenuePage, TransactionsPage
- Shared utilities: Icon component and typed navigation identifiers
- Global styles: Tailwind-like CSS variables and responsive layout

```mermaid
graph TB
subgraph "Entry Point"
MAIN["main.tsx"]
end
subgraph "Orchestrator"
APP["App.tsx"]
end
subgraph "Layout"
SIDEBAR["Sidebar.tsx"]
TOPBAR["TopBar.tsx"]
end
subgraph "Pages"
DASH["DashboardPage.tsx"]
REVENUE["RevenuePage.tsx"]
HISTORY["HistoryPage.tsx"]
PROFITS["ProfitsPage.tsx"]
TX["TransactionsPage.tsx"]
end
subgraph "Shared"
ICON["Icon.tsx"]
TYPES["types.ts"]
end
MAIN --> APP
APP --> SIDEBAR
APP --> TOPBAR
APP --> DASH
APP --> REVENUE
APP --> HISTORY
APP --> PROFITS
APP --> TX
SIDEBAR --> ICON
TOPBAR --> ICON
DASH --> ICON
HISTORY --> ICON
TX --> ICON
APP -. uses .-> TYPES
```

**Diagram sources**
- [main.tsx](file://src/main.tsx#L1-L11)
- [App.tsx](file://src/App.tsx#L1-L48)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [Icon.tsx](file://src/components/Icon.tsx#L1-L209)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [types.ts](file://src/types.ts#L1-L24)

**Section sources**
- [main.tsx](file://src/main.tsx#L1-L11)
- [index.css](file://src/index.css#L1-L745)

## Core Components
- App orchestrates navigation state and renders the active page based on the selected NavItemId.
- Sidebar displays navigation items, reflects the active item, and triggers navigation changes.
- TopBar shows the current page title and action buttons.
- Icon implements a factory pattern to render SVGs dynamically based on the icon name.
- Page components encapsulate page-specific UI and interactions.

Key prop relationships:
- App passes nav items, active NavItemId, and a change handler to Sidebar.
- App passes the active NavItemId to TopBar.
- App conditionally renders the active page component based on active NavItemId.
- Sidebar and TopBar consume the shared NavItemId type.

State management patterns:
- App maintains active NavItemId in local state and updates it via a callback prop.
- Pages manage their own internal state for interactive charts and UI elements.

**Section sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L4-L8)
- [TopBar.tsx](file://src/components/TopBar.tsx#L4-L6)
- [types.ts](file://src/types.ts#L1-L6)

## Architecture Overview
The App component is the central orchestrator. It defines the navigation items and active state, then delegates layout responsibilities to Sidebar and TopBar while rendering the appropriate page component.

```mermaid
graph TB
APP["App.tsx<br/>- Defines nav items<br/>- Manages active NavItemId<br/>- Renders Sidebar, TopBar, and active page"]
NAV["NavItems[]<br/>- id: NavItemId<br/>- label: string"]
ACTIVE["active: NavItemId"]
SIDEBAR["Sidebar.tsx<br/>- Receives items, active, onChange<br/>- Renders brand, nav items, logout"]
TOPBAR["TopBar.tsx<br/>- Receives active<br/>- Renders title and actions"]
PAGE_DASH["DashboardPage.tsx"]
PAGE_REV["RevenuePage.tsx"]
PAGE_HIST["HistoryPage.tsx"]
PAGE_PROF["ProfitsPage.tsx"]
PAGE_TX["TransactionsPage.tsx"]
APP --> NAV
APP --> ACTIVE
APP --> SIDEBAR
APP --> TOPBAR
APP --> PAGE_DASH
APP --> PAGE_REV
APP --> PAGE_HIST
APP --> PAGE_PROF
APP --> PAGE_TX
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L56)
- [TopBar.tsx](file://src/components/TopBar.tsx#L16-L32)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L614)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L272-L322)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L15-L78)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L123-L225)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L28-L166)

## Detailed Component Analysis

### App Component
Responsibilities:
- Defines the navigation structure as a memoized array of NavItem objects.
- Maintains active NavItemId state.
- Renders Sidebar with items, active state, and change handler.
- Renders TopBar with the active NavItemId.
- Conditionally renders the active page component.

Lifecycle considerations:
- Uses useMemo to memoize the nav array to prevent unnecessary re-renders of Sidebar.
- Uses useState to manage active NavItemId; updates propagate down to children.

Prop relationships:
- Items: NavItem[] from App to Sidebar.
- Active: NavItemId from App to Sidebar and TopBar.
- onChange: Setter from App to Sidebar.

Data flow:
- User clicks a Sidebar item -> onChange invoked with NavItemId -> App state updates -> App re-renders -> TopBar receives new active -> App conditionally renders the new page.

```mermaid
sequenceDiagram
participant U as "User"
participant SB as "Sidebar.tsx"
participant APP as "App.tsx"
participant TB as "TopBar.tsx"
participant PG as "Active Page"
U->>SB : Click navigation item
SB->>APP : onChange(id)
APP->>APP : setState(id)
APP->>TB : Render with active=id
APP->>PG : Render page matching id
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L24-L46)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L34-L46)
- [TopBar.tsx](file://src/components/TopBar.tsx#L16-L32)

**Section sources**
- [App.tsx](file://src/App.tsx#L11-L47)

### Sidebar Component
Responsibilities:
- Renders brand identity with an Icon.
- Renders a navigation list from NavItem[], highlighting the active item.
- Invokes the onChange callback with the clicked item’s NavItemId.
- Renders a logout button with an Icon.

Prop relationships:
- items: NavItem[] from App.
- active: NavItemId from App.
- onChange: (id: NavItemId) => void from App.

Icon mapping:
- Uses a mapping from NavItemId to icon name to render appropriate icons alongside labels.

```mermaid
flowchart TD
Start(["Render Sidebar"]) --> Brand["Render brand with Icon('spark')"]
Brand --> NavList["Map NavItem[] to buttons"]
NavList --> IsActive{"Is item active?"}
IsActive --> |Yes| ActiveClass["Apply active class"]
IsActive --> |No| InactiveClass["Apply inactive class"]
ActiveClass --> Click["onClick -> onChange(item.id)"]
InactiveClass --> Click
Click --> End(["Re-render App with new active"])
```

**Diagram sources**
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L56)
- [Icon.tsx](file://src/components/Icon.tsx#L23-L208)

**Section sources**
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)

### TopBar Component
Responsibilities:
- Displays the current page title derived from the active NavItemId.
- Provides action buttons with Icons for filtering and sorting.

Prop relationships:
- active: NavItemId from App.

Title mapping:
- Uses a mapping from NavItemId to a human-readable title string.

```mermaid
flowchart TD
Start(["Render TopBar"]) --> GetTitle["Get title from titleById[active]"]
GetTitle --> RenderTitle["Render topBarTitle"]
RenderTitle --> Actions["Render filter and sort buttons with Icons"]
Actions --> End(["Done"])
```

**Diagram sources**
- [TopBar.tsx](file://src/components/TopBar.tsx#L16-L32)
- [Icon.tsx](file://src/components/Icon.tsx#L23-L208)

**Section sources**
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)

### Icon Component (Factory Pattern)
Responsibilities:
- Implements a factory pattern to render SVGs based on the icon name.
- Supports common props: size, className, style, title.
- Centralizes SVG definitions for reuse across the app.

Pattern:
- A union type defines supported icon names.
- A switch statement maps each name to a specific SVG element with consistent attributes.

```mermaid
classDiagram
class IconProps {
+name : IconName
+size : number
+className : string
+style : CSSProperties
+title : string
}
class Icon {
+render(props : IconProps) ReactElement
}
class IconName {
<<enumeration>>
"spark","grid","revenue","history","profits","transactions","logout","filter","chevDown","pencil"
}
Icon --> IconProps : "consumes"
Icon --> IconName : "switches on"
```

**Diagram sources**
- [Icon.tsx](file://src/components/Icon.tsx#L3-L21)
- [Icon.tsx](file://src/components/Icon.tsx#L23-L208)

**Section sources**
- [Icon.tsx](file://src/components/Icon.tsx#L1-L209)

### Page Components
Each page component is self-contained and renders page-specific content. They demonstrate:
- Local state for interactive UI elements (e.g., hover points, active indices).
- Reuse of shared components (e.g., Icon).
- Consistent use of global styles and layout constraints.

Representative patterns:
- DashboardPage: KPI cards, charts, and lists.
- RevenuePage: Revenue breakdown donut and bar charts.
- HistoryPage: Transaction history table with status badges.
- ProfitsPage: Net profit chart and notes.
- TransactionsPage: Filtering and status breakdown.

```mermaid
graph TB
DASH["DashboardPage.tsx"]
REV["RevenuePage.tsx"]
HIST["HistoryPage.tsx"]
PROF["ProfitsPage.tsx"]
TX["TransactionsPage.tsx"]
ICON["Icon.tsx"]
DASH --> ICON
REV --> ICON
HIST --> ICON
TX --> ICON
```

**Diagram sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L614)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L272-L322)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L15-L78)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L123-L225)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L28-L166)
- [Icon.tsx](file://src/components/Icon.tsx#L23-L208)

**Section sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)

## Dependency Analysis
Component dependencies and relationships:
- App depends on Sidebar, TopBar, and all page components.
- Sidebar depends on Icon and types.
- TopBar depends on Icon and types.
- Pages depend on Icon and mock data.
- Types define NavItemId and NavItem shapes used across components.

```mermaid
graph TB
APP["App.tsx"]
SIDEBAR["Sidebar.tsx"]
TOPBAR["TopBar.tsx"]
ICON["Icon.tsx"]
TYPES["types.ts"]
PAGES["Page Components"]
APP --> SIDEBAR
APP --> TOPBAR
APP --> PAGES
SIDEBAR --> ICON
SIDEBAR --> TYPES
TOPBAR --> ICON
TOPBAR --> TYPES
PAGES --> ICON
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L1-L9)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L2)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L2)
- [Icon.tsx](file://src/components/Icon.tsx#L1-L1)
- [types.ts](file://src/types.ts#L1-L6)

**Section sources**
- [App.tsx](file://src/App.tsx#L1-L9)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L2)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L2)
- [Icon.tsx](file://src/components/Icon.tsx#L1-L1)
- [types.ts](file://src/types.ts#L1-L6)

## Performance Considerations
- Memoization: App uses useMemo for the nav array to avoid re-creating the array on every render, reducing unnecessary re-renders of Sidebar.
- Conditional rendering: App conditionally renders only the active page component, minimizing DOM and computation overhead.
- Local state scoping: Each page component manages its own internal state, keeping App state minimal and predictable.
- Icon reuse: Centralized Icon component avoids duplicating SVG markup and improves maintainability.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Navigation not updating: Ensure onChange is passed correctly from App to Sidebar and that the setter updates the active NavItemId state.
- Incorrect page rendering: Verify the active NavItemId matches the expected NavItemId and that the conditional rendering logic in App matches the NavItemId values.
- Icon not displaying: Confirm the icon name is part of the IconName union and that the switch statement handles the name.
- Styles not applying: Check that global CSS variables and layout classes are loaded and that responsive breakpoints are respected.

**Section sources**
- [App.tsx](file://src/App.tsx#L24-L46)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L34-L46)
- [Icon.tsx](file://src/components/Icon.tsx#L3-L21)

## Conclusion
NUEXA employs a clean, composable component hierarchy centered around the App orchestrator. Sidebar and TopBar handle layout concerns, while the Icon component provides a flexible factory for dynamic SVG rendering. The active navigation state drives content rendering, ensuring a responsive and maintainable UI. This structure supports easy extension with new pages and navigation items while preserving consistent styling and behavior.