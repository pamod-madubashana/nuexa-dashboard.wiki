# Components

<cite>
**Referenced Files in This Document**
- [App.tsx](file://src/App.tsx)
- [Sidebar.tsx](file://src/components/Sidebar.tsx)
- [TopBar.tsx](file://src/components/TopBar.tsx)
- [Icon.tsx](file://src/components/Icon.tsx)
- [types.ts](file://src/types.ts)
- [index.css](file://src/index.css)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx)
- [mock.ts](file://src/data/mock.ts)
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
This document describes the NUEXA Financial Dashboard UI components with a focus on the Sidebar navigation, TopBar header, Icon component system, and the App orchestrator. It explains props, event handlers, styling, accessibility, and integration patterns. It also covers how components interact within the layout system and provides usage examples and customization guidance.

## Project Structure
The dashboard is a React application with a central App component that composes a Sidebar, a TopBar, and a content area that renders the selected page. Navigation state is managed centrally and passed down to child components. Styling relies on CSS custom properties and a grid-based layout.

```mermaid
graph TB
App["App.tsx<br/>Central orchestrator"] --> Sidebar["Sidebar.tsx<br/>Navigation + Brand"]
App --> TopBar["TopBar.tsx<br/>Header + Actions"]
App --> Content["Content Area<br/>Renders active page"]
Content --> DashboardPage["DashboardPage.tsx"]
Content --> RevenuePage["RevenuePage.tsx"]
Content --> ProfitsPage["ProfitsPage.tsx"]
Content --> HistoryPage["HistoryPage.tsx"]
Content --> TransactionsPage["TransactionsPage.tsx"]
Sidebar --> Icon["Icon.tsx<br/>SVG icons"]
TopBar --> Icon
RevenuePage --> Icon
TransactionsPage --> Icon
HistoryPage --> Icon
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [Icon.tsx](file://src/components/Icon.tsx#L1-L209)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L272-L323)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L123-L226)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L15-L79)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L28-L167)

**Section sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [index.css](file://src/index.css#L70-L211)

## Core Components
- App: Creates navigation items, manages active state, and renders the active page.
- Sidebar: Renders brand, navigation items, and a logout action; updates active state via callback.
- TopBar: Displays current page title and action buttons with icons.
- Icon: A compact SVG icon system supporting 12 named icons.

**Section sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [Icon.tsx](file://src/components/Icon.tsx#L1-L209)

## Architecture Overview
The App component holds the single source of truth for navigation state and passes it down to children. The Sidebar consumes the state to render active indicators and triggers updates. The TopBar reads the active state to display the current page title. The content area conditionally renders the appropriate page component.

```mermaid
sequenceDiagram
participant U as "User"
participant S as "Sidebar.tsx"
participant A as "App.tsx"
participant T as "TopBar.tsx"
participant P as "Active Page"
U->>S : Click navigation item
S->>A : onChange(id)
A->>A : setState(id)
A-->>S : active=id
A-->>T : active=id
A-->>P : Render page for id
Note over S,T,P : UI updates reflect new active state
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L24-L41)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L34-L46)
- [TopBar.tsx](file://src/components/TopBar.tsx#L16-L19)

## Detailed Component Analysis

### App Component
Role:
- Defines navigation items and memoizes them.
- Manages active NavItemId state.
- Passes items, active state, and change handler to Sidebar.
- Passes active state to TopBar.
- Renders the active page component based on active id.

Props and state:
- State: active NavItemId.
- Derived: nav array of NavItem.
- Children receive: items, active, onChange.

Event handling:
- onChange callback updates active state.

Rendering logic:
- Conditional rendering of page components based on active id.

Styling and layout:
- Uses CSS classes for app frame, content container, and inner content wrapper.

Accessibility:
- No explicit ARIA attributes in App itself; rely on children to manage focus and labels.

Integration patterns:
- Centralized state management enables predictable updates across Sidebar, TopBar, and page content.

Usage example:
- Add a new NavItem to the nav array; ensure a corresponding page exists and is rendered in the content area.

Customization options:
- Extend NavItemId union and add a new page component.
- Adjust CSS custom properties for theme.

**Section sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [types.ts](file://src/types.ts#L1-L6)
- [index.css](file://src/index.css#L70-L211)

### Sidebar Component
Role:
- Renders the brand area, navigation items, and a logout action.
- Applies active state styling to the current item.
- Delegates selection to parent via onChange.

Props:
- items: NavItem[]
- active: NavItemId
- onChange: (id: NavItemId) => void

Menu item handling:
- Iterates items and computes isActive per item.
- Renders button for each item with icon and label.
- Calls onChange with item id on click.

Active state management:
- Adds an active class when item matches active id.
- Uses a mapping from NavItemId to Icon name.

Accessibility:
- Buttons use type="button".
- Icons are marked presentational via aria-hidden.
- Active item receives visual emphasis.

Styling:
- CSS grid layout with rows for brand, nav list, and logout.
- Hover and active states defined in global CSS.

Usage example:
- To add a new menu item, extend NavItemId and add a mapping from id to Icon name.

Customization options:
- Adjust spacing, sizing, and colors via CSS custom properties.
- Modify the brand area or logout action placement.

**Section sources**
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [Icon.tsx](file://src/components/Icon.tsx#L1-L209)
- [types.ts](file://src/types.ts#L1-L6)
- [index.css](file://src/index.css#L85-L181)

### TopBar Component
Role:
- Displays the current page title derived from active NavItemId.
- Provides action buttons with icons.

Props:
- active: NavItemId

Title mapping:
- Uses a record to map NavItemId to display text.

Actions:
- Two pill-shaped action buttons with icons.
- One button includes text and an icon.

Accessibility:
- Uses aria-labels for actionable buttons.
- Uses semantic roles and labels where applicable in child pages.

Styling:
- Flex layout with space-between alignment.
- Action buttons styled as pill-shaped controls.

Usage example:
- To localize titles, replace the mapping with localized strings.

Customization options:
- Add more actions or adjust layout via CSS.

**Section sources**
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [types.ts](file://src/types.ts#L1-L6)
- [index.css](file://src/index.css#L212-L246)

### Icon Component System
Overview:
- A single Icon component renders one of 12 named SVG icons.
- Accepts size, className, style, and optional title for accessible labeling.

Props:
- name: IconName (union of 12 variants)
- size: number (default 18)
- className: string
- style: CSSProperties
- title: string (optional)

Icon variants:
- spark, grid, revenue, history, profits, transactions, logout, filter, chevDown, pencil

Implementation pattern:
- Centralized switch statement selects the appropriate SVG element.
- Uses currentColor for strokes/fills to inherit theme colors.
- Supports optional title element for accessible names.

Accessibility:
- When title is provided, the SVG includes a title element and aria-hidden is not set on the SVG.
- Icons used as purely decorative visuals are marked aria-hidden.

Usage patterns:
- Sidebar uses Icon for nav item icons and brand mark.
- TopBar uses Icon for filter and sort actions.
- Pages use Icon for edit buttons and decorative elements.

Customization options:
- Override size via prop.
- Apply className or style for color, spacing, or layout adjustments.
- Provide title for improved screen reader support.

**Section sources**
- [Icon.tsx](file://src/components/Icon.tsx#L1-L209)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L23-L53)
- [TopBar.tsx](file://src/components/TopBar.tsx#L22-L29)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L44-L46)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L150-L152)

### Page Components and Composition Patterns
- DashboardPage: KPIs, charts, recent transactions, and revenue breakdown.
- RevenuePage: Revenue KPIs, donut chart, and daily revenue bar chart.
- ProfitsPage: Net profit KPI, interactive line chart, and notes.
- HistoryPage: Transaction history table with status chips and edit actions.
- TransactionsPage: Filterable transaction table with status counts and edit actions.

Composition patterns:
- Each page is a self-contained module exporting a function component.
- Pages consume shared UI patterns (cards, pills, status chips) and the Icon component.
- Charts demonstrate reusable internal components (e.g., LineChart) with hover interactions.

Accessibility:
- Many interactive elements use aria-labels and roles (e.g., buttons, charts).
- Tables use structural markup and semantic roles.

Styling:
- Pages rely on global CSS classes for cards, grids, and typography.
- Charts embed inline SVGs with gradients and filters.

**Section sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L272-L323)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L123-L226)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L15-L79)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L28-L167)
- [mock.ts](file://src/data/mock.ts#L1-L118)

## Dependency Analysis
High-level dependencies:
- App depends on Sidebar, TopBar, and page components.
- Sidebar depends on Icon and types.
- TopBar depends on Icon and types.
- Pages depend on Icon, types, and mock data.

```mermaid
graph LR
App["App.tsx"] --> Sidebar["Sidebar.tsx"]
App --> TopBar["TopBar.tsx"]
App --> Pages["Pages (Dashboard/Revenue/Profits/History/Transactions)"]
Sidebar --> Icon["Icon.tsx"]
TopBar --> Icon
Pages --> Icon
Pages --> Mock["mock.ts"]
Sidebar --> Types["types.ts"]
TopBar --> Types
App --> Types
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L1-L9)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L2)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L2)
- [Icon.tsx](file://src/components/Icon.tsx#L1-L209)
- [types.ts](file://src/types.ts#L1-L24)
- [mock.ts](file://src/data/mock.ts#L1-L118)

**Section sources**
- [App.tsx](file://src/App.tsx#L1-L9)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L2)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L2)
- [Icon.tsx](file://src/components/Icon.tsx#L1-L209)
- [types.ts](file://src/types.ts#L1-L24)
- [mock.ts](file://src/data/mock.ts#L1-L118)

## Performance Considerations
- Memoization: App memoizes the nav array to prevent unnecessary re-renders of Sidebar.
- Conditional rendering: Pages are only mounted when active, reducing DOM and computation overhead.
- CSS custom properties: Theming and layout leverage CSS variables for efficient updates.
- Chart interactivity: Charts compute minimal state on hover and avoid heavy computations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Active state not updating:
  - Ensure onChange is invoked with a valid NavItemId and that App state updates accordingly.
  - Verify the mapping from NavItemId to page component in the content area.
- Icon not visible or labeled:
  - Confirm the name prop matches one of the supported IconName variants.
  - Provide a title prop for accessible labeling when needed.
- Layout breaks on small screens:
  - Review responsive CSS rules for sidebar collapsing and grid adjustments.
- Accessibility concerns:
  - Ensure interactive elements have aria-labels or proper roles.
  - Use focus management for keyboard navigation in custom controls.

**Section sources**
- [App.tsx](file://src/App.tsx#L24-L41)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L34-L46)
- [Icon.tsx](file://src/components/Icon.tsx#L23-L38)
- [index.css](file://src/index.css#L700-L744)

## Conclusion
The NUEXA Financial Dashboard employs a clean, centralized state management pattern with clear component responsibilities. The Sidebar and TopBar integrate seamlessly with the Icon system, while the App orchestrates navigation and page rendering. The design leverages CSS custom properties and responsive layouts for a cohesive user experience. Extending the dashboard involves adding new NavItemId entries, mapping icons, and implementing corresponding page components.