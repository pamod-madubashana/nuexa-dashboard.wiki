# Pages

<cite>
**Referenced Files in This Document**
- [App.tsx](file://src/App.tsx)
- [Sidebar.tsx](file://src/components/Sidebar.tsx)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx)
- [mock.ts](file://src/data/mock.ts)
- [types.ts](file://src/types.ts)
- [index.css](file://src/index.css)
- [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx)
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
This document provides comprehensive page component documentation for the NUEXA Financial Dashboard. It covers each page component—DashboardPage, RevenuePage, HistoryPage, ProfitsPage, and TransactionsPage—detailing data consumption patterns, custom SVG chart implementations, state management, and integration with the mock data system. It also explains page-specific features, interactive elements, user workflows, styling approaches, and how pages coordinate with the sidebar system.

## Project Structure
The dashboard is organized around a central App component that manages navigation and renders the active page. Each page is a self-contained module under src/pages, consuming shared mock data from src/data and using shared UI primitives from src/components. Global styles live in src/index.css.

```mermaid
graph TB
App["App.tsx<br/>Navigation state, render active page"] --> Sidebar["Sidebar.tsx<br/>Navigation items, active state"]
App --> Page_Dashboard["DashboardPage.tsx"]
App --> Page_Revenue["RevenuePage.tsx"]
App --> Page_History["HistoryPage.tsx"]
App --> Page_Profits["ProfitsPage.tsx"]
App --> Page_Transactions["TransactionsPage.tsx"]
Page_Dashboard --> Mock["mock.ts<br/>kpis, dailyVolumes, donutBreakdown,<br/>netProfitSeries, recentTransactions, topSpender"]
Page_Revenue --> Mock
Page_History --> Mock
Page_Profits --> Mock
Page_Transactions --> Mock
Page_Dashboard --> Styles["index.css<br/>layout, cards, charts, typography"]
Page_Revenue --> Styles
Page_History --> Styles
Page_Profits --> Styles
Page_Transactions --> Styles
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L614)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L272-L322)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L15-L78)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L123-L225)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L28-L166)
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [index.css](file://src/index.css#L1-L745)

**Section sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [index.css](file://src/index.css#L1-L745)

## Core Components
- Navigation and routing: App.tsx maintains active page state and renders the selected page. Sidebar.tsx displays navigation items and updates the active page via callbacks.
- Data layer: mock.ts exports KPIs, time-series data, and transaction arrays consumed by pages.
- Shared types: types.ts defines NavItemId, NavItem, TxStatus, and Transaction shape.
- Styling: index.css defines layout grids, cards, chart containers, and responsive breakpoints.

**Section sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [types.ts](file://src/types.ts#L1-L24)
- [index.css](file://src/index.css#L1-L745)

## Architecture Overview
The pages consume mock data and render custom SVG charts. Interactive elements update local state to show tooltips and tips. Charts are implemented as pure SVG with pointer and keyboard handlers for accessibility.

```mermaid
sequenceDiagram
participant User as "User"
participant Sidebar as "Sidebar"
participant App as "App"
participant Page as "Active Page"
participant Data as "mock.ts"
participant Chart as "Custom SVG Chart"
User->>Sidebar : Click nav item
Sidebar->>App : onChange(id)
App->>App : setActive(id)
App->>Page : Render page content
Page->>Data : Import datasets (kpis, series, transactions)
Page->>Chart : Pass values and handlers
User->>Chart : Hover/Enter/Click
Chart->>Page : onHover/onLeave callbacks
Page->>Page : Update tooltip state
Page-->>User : Render tooltip overlay
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L24-L40)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L34-L46)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L614)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L272-L322)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L123-L225)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L28-L166)
- [mock.ts](file://src/data/mock.ts#L1-L118)

## Detailed Component Analysis

### DashboardPage
Purpose: Central financial overview with KPIs, recent transactions, top spender, net profit trend, revenue donut, and daily volume bar chart.

Key features:
- KPI cards: total revenue, net profit, total transactions, active accounts.
- Recent transactions grouped by date with avatars generated deterministically from names.
- Top spender highlight with avatar gradient.
- Net profit line chart with hover-tooltips and percentage scaling.
- Revenue donut chart with category tooltips and gradient fills.
- Daily volume bar chart with date tooltips.

State management:
- DashboardPage holds activeProfit state for the net profit chart tooltip.
- Helper functions format money and compute avatar gradients.

Data consumption:
- Imports kpis, netProfitSeries, donutBreakdown, dailyVolumes, recentTransactions, topSpender from mock.ts.

Interactive elements:
- LineChart: pointer move/enter/leave to compute hovered index and x-position; circles act as focusable targets.
- RevenueDonut: pointer enter/move/focus to show category and revenue tooltip; circles act as focusable targets.
- BarChart: pointer enter/move/leave to show date and value tooltip.

Styling:
- Uses grid layouts for responsive cards and chart containers.
- Chart overlays positioned absolutely with backdrop blur and shadows.

User workflows:
- Hovering any data point in charts reveals contextual tooltip.
- Scrolling through recent transactions and reviewing top spender highlights.

```mermaid
flowchart TD
Start(["Render Dashboard"]) --> LoadKPIs["Load KPIs from mock"]
LoadKPIs --> RenderKPIs["Render KPI cards"]
RenderKPIs --> RecentTx["Render recent transactions"]
RecentTx --> TopSpender["Render top spender"]
TopSpender --> NetProfit["Render net profit line chart"]
NetProfit --> RevenueDonut["Render revenue donut"]
RevenueDonut --> DailyVolume["Render daily volume bar chart"]
DailyVolume --> End(["Ready"])
```

**Diagram sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L614)
- [mock.ts](file://src/data/mock.ts#L3-L42)

**Section sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L614)
- [mock.ts](file://src/data/mock.ts#L3-L42)
- [index.css](file://src/index.css#L322-L469)

### RevenuePage
Purpose: Dedicated revenue analytics with KPI, donut breakdown, and daily revenue bars.

Key features:
- Total revenue KPI with delta.
- Daily volume indicator.
- Revenue donut chart with category tooltips.
- Daily revenue bar chart with date tooltips.

State management:
- RevenueDonut maintains activeLabel, activeAmount, and tipX.
- BarChart maintains activeIndex and tipX.

Data consumption:
- Imports kpis, dailyVolumes, donutBreakdown from mock.ts.

Interactive elements:
- RevenueDonut: pointer enter/move/focus to show category and revenue tooltip.
- BarChart: pointer enter/move/leave to show date and revenue tooltip.

User workflows:
- Explore category splits via donut hover.
- Inspect daily revenue trends via bar hover.

```mermaid
sequenceDiagram
participant User as "User"
participant Page as "RevenuePage"
participant Donut as "RevenueDonut"
participant Bars as "BarChart"
User->>Donut : Hover segment
Donut->>Page : setActiveLabel/setActiveAmount/setTipX
Page-->>User : Render category tooltip
User->>Bars : Hover bar
Bars->>Page : setActiveIndex/setTipX
Page-->>User : Render date tooltip
```

**Diagram sources**
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L272-L322)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L42-L177)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L179-L270)

**Section sources**
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L272-L322)
- [mock.ts](file://src/data/mock.ts#L3-L42)
- [index.css](file://src/index.css#L477-L509)

### HistoryPage
Purpose: Transaction history table with pagination controls and status indicators.

Key features:
- Fixed header with columns: Sender, Recipient, Value, Status, Edit.
- Rows display sender/recipient names/handles, formatted monetary value, card reference, and status pill.
- Pagination controls with page buttons.

State management:
- None; relies on static historyTransactions.

Data consumption:
- Imports historyTransactions from mock.ts.

User workflows:
- Browse historical transactions.
- Use pagination to navigate pages.

```mermaid
flowchart TD
Start(["Render History"]) --> Header["Render fixed header"]
Header --> Rows["Map historyTransactions to rows"]
Rows --> Status["Render status pills"]
Status --> Pagination["Render pagination controls"]
Pagination --> End(["Done"])
```

**Diagram sources**
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L15-L78)
- [mock.ts](file://src/data/mock.ts#L44-L117)

**Section sources**
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L15-L78)
- [mock.ts](file://src/data/mock.ts#L44-L117)
- [index.css](file://src/index.css#L632-L682)

### ProfitsPage
Purpose: Net profit trend analysis with interactive line chart and explanatory notes.

Key features:
- Net profit KPI with delta.
- Interactive line chart with hover-tooltips.
- Profit notes section with placeholder entries.

State management:
- ProfitsPage holds active hover state for the chart tooltip.

Data consumption:
- Imports kpis and netProfitSeries from mock.ts.

Interactive elements:
- LineChart: pointer move/enter/leave to compute hovered index and x-position; circles act as focusable targets.

User workflows:
- Hover points to inspect net profit values over time.
- Read explanatory notes for context.

```mermaid
sequenceDiagram
participant User as "User"
participant Page as "ProfitsPage"
participant Chart as "LineChart"
User->>Chart : Pointer move/enter
Chart->>Page : onHover({index, x})
Page->>Page : Update active state and tipLeft/tipValue
Page-->>User : Render tooltip overlay
```

**Diagram sources**
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L123-L225)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L13-L121)

**Section sources**
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L123-L225)
- [mock.ts](file://src/data/mock.ts#L3-L34)
- [index.css](file://src/index.css#L583-L630)

### TransactionsPage
Purpose: Full transaction list with filtering by status, counts, and status breakdown.

Key features:
- KPI row for total transactions and counts per status.
- Filter sidebar with pill buttons for All, Success, Processing, Failed.
- Status breakdown list.
- Transactions table with sender/recipient/value/status/edit actions.

State management:
- TransactionsPage holds filter state and computes counts and filtered list.

Data consumption:
- Imports historyTransactions from mock.ts.

Interactive elements:
- Filter buttons toggle active filter and update counts.
- No interactivity within the table rows beyond edit button.

User workflows:
- Filter transactions by status to isolate subsets.
- View counts and status breakdown for quick insights.

```mermaid
flowchart TD
Start(["Render Transactions"]) --> Counts["Compute status counts"]
Counts --> Filters["Render filter pills"]
Filters --> Table["Render transactions table"]
Table --> Empty["Show empty message if filtered list is empty"]
Empty --> End(["Done"])
```

**Diagram sources**
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L28-L166)
- [mock.ts](file://src/data/mock.ts#L44-L117)

**Section sources**
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L28-L166)
- [mock.ts](file://src/data/mock.ts#L44-L117)
- [index.css](file://src/index.css#L632-L682)

### Custom SVG Charts

#### LineChart (shared)
Implements a smooth line chart with gradient fills and interactive hover points.

Implementation highlights:
- Computes path points from values, scales to viewBox, and draws a filled area plus stroke.
- Adds invisible hit rect for pointer events across the chart area.
- Renders small circles at each data point for precise hover targeting.

```mermaid
flowchart TD
A["Compute min/max and span"] --> B["Map values to points (x,y)"]
B --> C["Build path string"]
C --> D["Draw filled area and stroke"]
D --> E["Add hit rect for pointer events"]
E --> F["Render circles at data points"]
```

**Diagram sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L21-L149)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L13-L121)

**Section sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L21-L149)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L13-L121)

#### RevenueDonut (shared)
Implements a donut chart with category segments and tooltips.

Implementation highlights:
- Calculates angles from normalized values and draws SVG arcs for each segment.
- Uses gradients and shadows for depth.
- Tracks active segment to show tooltip with category and computed revenue.

```mermaid
flowchart TD
A["Compute total and spans"] --> B["Map to angles and midpoints"]
B --> C["Describe donut slices"]
C --> D["Render segments with gradients"]
D --> E["On hover: set activeLabel/amount/x"]
E --> F["Render tooltip"]
```

**Diagram sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L185-L349)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L42-L177)

**Section sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L185-L349)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L42-L177)

#### BarChart (shared)
Implements a vertical bar chart with date tooltips.

Implementation highlights:
- Grid layout with bars sized proportionally to the maximum value.
- On hover, shows a tooltip with date and value.

```mermaid
flowchart TD
A["Compute max value"] --> B["Map values to heights"]
B --> C["Render grid of bars"]
C --> D["On hover: set activeIndex and tipX"]
D --> E["Render date/value tooltip"]
```

**Diagram sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L351-L452)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L179-L270)

**Section sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L351-L452)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L179-L270)

### Alternative: RevenueBreakdownCard
A reusable, more advanced donut chart component with:
- Dynamic active segment highlighting with lift effect.
- Gradient fills per segment.
- Deterministic tooltip rendering.

This component demonstrates a more modular approach to chart reuse and could inform future consolidation of donut visuals across pages.

**Section sources**
- [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx#L77-L176)
- [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx#L178-L227)
- [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx#L229-L290)

## Dependency Analysis
- App.tsx depends on Sidebar and page components; it sets active NavItemId and conditionally renders the active page.
- Sidebar.tsx depends on NavItem and NavItemId types; it renders navigation items and invokes onChange.
- Pages depend on mock.ts for datasets and on index.css for styling.
- Charts are self-contained within pages and share common helpers (e.g., polarToCartesian, describeDonutSlice).

```mermaid
graph LR
App["App.tsx"] --> Sidebar["Sidebar.tsx"]
App --> Dashboard["DashboardPage.tsx"]
App --> Revenue["RevenuePage.tsx"]
App --> History["HistoryPage.tsx"]
App --> Profits["ProfitsPage.tsx"]
App --> Transactions["TransactionsPage.tsx"]
Dashboard --> Mock["mock.ts"]
Revenue --> Mock
History --> Mock
Profits --> Mock
Transactions --> Mock
Dashboard --> Styles["index.css"]
Revenue --> Styles
History --> Styles
Profits --> Styles
Transactions --> Styles
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L614)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L272-L322)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L15-L78)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L123-L225)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L28-L166)
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [index.css](file://src/index.css#L1-L745)

**Section sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [index.css](file://src/index.css#L1-L745)

## Performance Considerations
- Chart computations are O(n) per data point; keep series sizes reasonable for smooth pointer interactions.
- Memoization of derived values (angles, slices) reduces re-computation in reusable chart components.
- Avoid unnecessary re-renders by passing stable props and using minimal state updates for tooltips.
- SVG rendering is efficient for small to medium datasets; large datasets may benefit from sampling or virtualization.

## Troubleshooting Guide
Common issues and resolutions:
- Tooltips not appearing: Verify pointer event handlers are attached to the chart container and circles; ensure active state is updated on hover.
- Incorrect values in tooltips: Confirm index calculation from clientX and bounds; ensure value lookup aligns with the computed index.
- Styling inconsistencies: Check grid templates and chart container heights; ensure absolute positioning respects parent offsets.
- Accessibility: Ensure focusable elements have tabIndex and aria-labels; provide keyboard activation for interactive segments.

**Section sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L21-L149)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L42-L177)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L13-L121)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L28-L166)

## Conclusion
The NUEXA Financial Dashboard pages provide a cohesive, data-driven interface with custom SVG charts and robust state management. They integrate seamlessly with the sidebar navigation and rely on a clean mock data layer. The modular chart components enable consistent visualizations across pages, while the styling system ensures a responsive and accessible experience.