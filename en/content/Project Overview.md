# Project Overview

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [package.json](file://package.json)
- [vite.config.ts](file://vite.config.ts)
- [src/main.tsx](file://src/main.tsx)
- [src/App.tsx](file://src/App.tsx)
- [src/types.ts](file://src/types.ts)
- [src/components/Icon.tsx](file://src/components/Icon.tsx)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx)
- [src/components/TopBar.tsx](file://src/components/TopBar.tsx)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx)
- [src/pages/RevenuePage.tsx](file://src/pages/RevenuePage.tsx)
- [src/pages/TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx)
- [src/pages/HistoryPage.tsx](file://src/pages/HistoryPage.tsx)
- [src/pages/ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx)
- [src/data/mock.ts](file://src/data/mock.ts)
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
NUEXA Financial Dashboard is a React-based financial analytics dashboard designed to present key financial metrics, interactive visualizations, and transaction monitoring in a modern, glass-morphism UI. It targets financial analysts and business owners who need at-a-glance insights into revenue trends, profit movements, recent activity, and transaction statuses. The dashboard emphasizes:
- Interactive charts built with SVG for precise control and performance
- Mock-driven data to demonstrate analytics flows without external dependencies
- A cohesive design system with a dark theme, glass-like cards, and consistent spacing
- Responsive layouts optimized for desktop and tablet viewing

## Project Structure
The project follows a component-centric structure with clear separation of concerns:
- Application bootstrap and routing via a single App container
- Feature pages for distinct analytics domains (Dashboard, Revenue, Transactions, History, Profits)
- Shared UI primitives (Icon, Sidebar, TopBar)
- Centralized design tokens and layout styles
- Mock data module supplying KPIs, charts series, and transaction histories

```mermaid
graph TB
A["src/main.tsx<br/>Entry Point"] --> B["src/App.tsx<br/>Routing Container"]
B --> C["src/components/Sidebar.tsx<br/>Navigation"]
B --> D["src/components/TopBar.tsx<br/>Header Controls"]
B --> E["src/pages/DashboardPage.tsx<br/>Dashboard View"]
B --> F["src/pages/RevenuePage.tsx<br/>Revenue Analytics"]
B --> G["src/pages/TransactionsPage.tsx<br/>Transaction Monitor"]
B --> H["src/pages/HistoryPage.tsx<br/>Transaction History"]
B --> I["src/pages/ProfitsPage.tsx<br/>Profit Trends"]
E --> J["src/data/mock.ts<br/>Mock Data"]
F --> J
G --> J
H --> J
I --> J
A --> K["src/index.css<br/>Design Tokens & Layout"]
C --> L["src/components/Icon.tsx<br/>SVG Icons"]
D --> L
```

**Diagram sources**
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [src/components/TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [src/pages/RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [src/pages/TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [src/pages/HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [src/pages/ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)
- [src/data/mock.ts](file://src/data/mock.ts#L1-L118)
- [src/index.css](file://src/index.css#L1-L745)
- [src/components/Icon.tsx](file://src/components/Icon.tsx#L1-L209)

**Section sources**
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [src/index.css](file://src/index.css#L1-L745)

## Core Components
- App container manages navigation items, active route, and renders the selected page
- Sidebar provides brand identity, navigation items mapped to page routes, and logout affordance
- TopBar displays the current page title and action controls (filter/sort)
- Pages implement domain-specific analytics:
  - Dashboard: KPIs, recent transactions, top spender, net profit trend, revenue breakdown, daily volume
  - Revenue: Total revenue KPI, revenue breakdown donut, daily revenue bars
  - Transactions: Filterable transaction table with status counts and breakdown
  - History: Paginated transaction table view
  - Profits: Net profit KPI and interactive profit trend chart
- Icon component centralizes SVG icons used across the UI
- Design system: CSS variables define theme tokens; cards, grids, and typography classes provide consistent layout and spacing

Key value propositions:
- Real-time interactive charts with hover tooltips and keyboard accessibility
- Transaction monitoring with filtering and status visualization
- Revenue analysis with category breakdown and daily trends
- Consistent design language with responsive layouts and glass-like cards

**Section sources**
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [src/components/TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [src/components/Icon.tsx](file://src/components/Icon.tsx#L1-L209)
- [src/index.css](file://src/index.css#L1-L745)

## Architecture Overview
The dashboard uses a component-based architecture with a single-page application pattern:
- Entry point initializes React root and mounts App
- App composes Sidebar and TopBar, then renders the active page
- Pages consume mock data to render KPIs, charts, and tables
- Charts are implemented as pure SVG components with programmatic path generation and interactive overlays

```mermaid
sequenceDiagram
participant U as "User"
participant SB as "Sidebar"
participant APP as "App"
participant TB as "TopBar"
participant PG as "Selected Page"
U->>SB : Click navigation item
SB->>APP : onChange(id)
APP->>APP : setState(active=id)
APP->>TB : Render with active=id
APP->>PG : Render page content
PG-->>U : Display KPIs, charts, tables
```

**Diagram sources**
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [src/components/TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)

## Detailed Component Analysis

### DashboardPage
DashboardPage orchestrates the primary analytics view:
- Renders KPI cards for total revenue, net profit, total transactions, and active accounts
- Shows recent transactions grouped by date with avatars and delta indicators
- Highlights the top spender with avatar and monetary summary
- Displays an interactive net profit line chart with tooltip and date labeling
- Presents a revenue breakdown donut chart and a daily transaction volume bar chart

```mermaid
flowchart TD
Start(["Render Dashboard"]) --> KPIs["Render KPI Cards"]
KPIs --> Recent["Render Recent Transactions"]
Recent --> TopSpender["Render Top Spender"]
TopSpender --> ProfitChart["Render Net Profit Line Chart"]
ProfitChart --> RevenueDonut["Render Revenue Donut"]
RevenueDonut --> DailyBars["Render Daily Volume Bars"]
DailyBars --> End(["Complete"])
```

**Diagram sources**
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L615)

**Section sources**
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [src/data/mock.ts](file://src/data/mock.ts#L1-L118)

### RevenuePage
Focuses on revenue analytics:
- Displays total revenue KPI and daily volume
- Renders a revenue breakdown donut with category tooltips
- Shows daily revenue bars with date tooltips

```mermaid
sequenceDiagram
participant R as "RevenuePage"
participant D as "Donut Chart"
participant B as "Bar Chart"
R->>D : Render with category data
D-->>R : Tooltip on hover
R->>B : Render with daily volumes
B-->>R : Tooltip on hover
```

**Diagram sources**
- [src/pages/RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L272-L323)

**Section sources**
- [src/pages/RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [src/data/mock.ts](file://src/data/mock.ts#L1-L118)

### TransactionsPage
Provides transaction monitoring:
- Counts and displays transaction statuses
- Filters transactions by status with pill buttons
- Renders a responsive table with sender/recipient, value, status, and edit actions

```mermaid
flowchart TD
TStart(["Open Transactions"]) --> Counts["Compute Status Counts"]
Counts --> Filter["Apply Filter"]
Filter --> Render["Render Table Rows"]
Render --> Empty{"Any rows?"}
Empty --> |No| NoData["Show empty message"]
Empty --> |Yes| Done(["Done"])
```

**Diagram sources**
- [src/pages/TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L28-L167)

**Section sources**
- [src/pages/TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [src/data/mock.ts](file://src/data/mock.ts#L44-L118)

### HistoryPage
Displays paginated transaction history:
- Renders a responsive table with sender/recipient/value/status/edit
- Includes pagination controls for browsing history

**Section sources**
- [src/pages/HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [src/data/mock.ts](file://src/data/mock.ts#L44-L118)

### ProfitsPage
Visualizes profit trends:
- Shows net profit KPI and delta
- Renders an interactive net profit line chart with hover tooltip and date labels
- Provides a notes panel placeholder for explanatory insights

**Section sources**
- [src/pages/ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)
- [src/data/mock.ts](file://src/data/mock.ts#L1-L118)

### Icon Component
Centralizes SVG icons used across the UI:
- Supports named icons for sidebar, header, and table actions
- Renders scalable SVGs with consistent sizing and styling

**Section sources**
- [src/components/Icon.tsx](file://src/components/Icon.tsx#L1-L209)

### Design System and Theming
The design system is defined via CSS variables and reusable class patterns:
- Theme tokens for backgrounds, strokes, text, and semantic colors
- Card, grid, and typography utilities for consistent spacing and layout
- Responsive breakpoints adjust layout for smaller screens

**Section sources**
- [src/index.css](file://src/index.css#L1-L745)

## Dependency Analysis
Technology stack and configuration:
- Runtime: React 19.2.0, React DOM 19.2.0
- Build tool: Vite with @vitejs/plugin-react
- Language: TypeScript 5.9.x
- Linting: ESLint with TypeScript and React-specific configurations
- Package scripts: dev, build, lint, preview

```mermaid
graph LR
P["package.json"] --> R["react@^19.2.0"]
P --> RD["react-dom@^19.2.0"]
P --> V["vite@^7.3.1"]
P --> TS["typescript~5.9.3"]
P --> ESL["eslint & plugins"]
V --> VR["@vitejs/plugin-react"]
```

**Diagram sources**
- [package.json](file://package.json#L1-L31)
- [vite.config.ts](file://vite.config.ts#L1-L11)

**Section sources**
- [package.json](file://package.json#L1-L31)
- [vite.config.ts](file://vite.config.ts#L1-L11)
- [README.md](file://README.md#L1-L74)

## Performance Considerations
- SVG charts avoid heavy canvas libraries and render efficiently with declarative paths
- Pure function components minimize re-renders; memoization patterns can further optimize expensive computations
- CSS-based animations and shadows are lightweight compared to JavaScript-driven effects
- Responsive grid layouts reduce layout thrashing on small screens

## Troubleshooting Guide
Common issues and resolutions:
- Missing mock data: Ensure mock.ts exports all required datasets for active pages
- Chart hover not responding: Verify pointer event handlers and overlay rectangles are present in SVG charts
- Navigation not switching pages: Confirm App state updates active and conditional rendering matches NavItemId
- Styling inconsistencies: Check CSS variable usage and class names against index.css

**Section sources**
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [src/data/mock.ts](file://src/data/mock.ts#L1-L118)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [src/pages/RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [src/pages/TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [src/pages/ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)
- [src/index.css](file://src/index.css#L1-L745)

## Conclusion
NUEXA Financial Dashboard delivers a cohesive, interactive financial analytics experience with a strong emphasis on visual clarity and usability. Its component-based architecture, SVG-driven charts, and mock data approach provide a solid foundation for extending analytics capabilities while maintaining a consistent design language suitable for financial analysts and business owners.