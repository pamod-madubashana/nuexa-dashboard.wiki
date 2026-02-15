# Data Layer

<cite>
**Referenced Files in This Document**
- [types.ts](file://src/types.ts)
- [mock.ts](file://src/data/mock.ts)
- [App.tsx](file://src/App.tsx)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx)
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
10. [Appendices](#appendices)

## Introduction
This document describes the data layer powering the NUEXA Financial Dashboard. It focuses on the mock data generation system, the TypeScript interfaces that ensure type safety, and the data-driven rendering patterns used across the dashboard’s analytical features. It explains how KPI metrics, transaction data, revenue breakdowns, and chart data are structured, generated, validated, and consumed by components. It also outlines the data lifecycle, generation patterns, and practical extension points for integrating real data sources.

## Project Structure
The data layer is organized around a small set of modules:
- Type definitions define the canonical shapes for all data used by the app.
- Mock data provides realistic, ready-to-render datasets for KPIs, transactions, and chart series.
- Page components import and render these datasets into charts, tables, and cards.

```mermaid
graph TB
subgraph "Types"
T["src/types.ts"]
end
subgraph "Mock Data"
M["src/data/mock.ts"]
end
subgraph "Pages"
D["src/pages/DashboardPage.tsx"]
R["src/pages/RevenuePage.tsx"]
P["src/pages/ProfitsPage.tsx"]
H["src/pages/HistoryPage.tsx"]
X["src/pages/TransactionsPage.tsx"]
end
subgraph "App Shell"
A["src/App.tsx"]
end
T --> M
M --> D
M --> R
M --> P
M --> H
M --> X
A --> D
A --> R
A --> P
A --> H
A --> X
```

**Diagram sources**
- [types.ts](file://src/types.ts#L1-L24)
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [App.tsx](file://src/App.tsx#L1-L48)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)

**Section sources**
- [types.ts](file://src/types.ts#L1-L24)
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [App.tsx](file://src/App.tsx#L1-L48)

## Core Components
- Types module defines strongly-typed shapes for navigation items, transaction statuses, and transaction records. These types are used across pages and charts to ensure consistent data contracts.
- Mock data module exports:
  - KPIs with labels, numeric values, and percentage deltas.
  - Recent transactions grouped by date with per-item amounts and deltas.
  - Top spender profile.
  - Net profit series for time-series charts.
  - Revenue breakdown categories with fractional weights.
  - Daily volumes series for bar charts.
  - Full transaction history used by the Transactions and History pages.

These datasets are imported directly by page components and rendered into charts and tables.

**Section sources**
- [types.ts](file://src/types.ts#L1-L24)
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)

## Architecture Overview
The data layer follows a unidirectional flow:
- Data producers: mock data module.
- Consumers: page components and reusable chart utilities.
- Rendering: charts and tables consume typed data to produce visualizations.

```mermaid
sequenceDiagram
participant App as "App.tsx"
participant Dash as "DashboardPage.tsx"
participant Rev as "RevenuePage.tsx"
participant Prof as "ProfitsPage.tsx"
participant Hist as "HistoryPage.tsx"
participant Trans as "TransactionsPage.tsx"
participant Mock as "mock.ts"
participant Types as "types.ts"
App->>Dash : Render active page
App->>Rev : Render active page
App->>Prof : Render active page
App->>Hist : Render active page
App->>Trans : Render active page
Dash->>Mock : Import kpis, recentTransactions, topSpender, netProfitSeries, donutBreakdown, dailyVolumes
Rev->>Mock : Import kpis, donutBreakdown, dailyVolumes
Prof->>Mock : Import kpis, netProfitSeries
Hist->>Mock : Import historyTransactions
Trans->>Mock : Import historyTransactions
Dash->>Types : Use Transaction, TxStatus
Rev->>Types : Use KPI shape (via kpis)
Prof->>Types : Use KPI shape (via kpis)
Hist->>Types : Use Transaction
Trans->>Types : Use Transaction, TxStatus
Mock-->>Dash : Provide datasets
Mock-->>Rev : Provide datasets
Mock-->>Prof : Provide datasets
Mock-->>Hist : Provide datasets
Mock-->>Trans : Provide datasets
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L1-L48)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [types.ts](file://src/types.ts#L1-L24)

## Detailed Component Analysis

### TypeScript Interfaces and Type Safety
The types module defines:
- Navigation item identifiers and labels.
- Transaction status union.
- Transaction record shape with nested sender and recipient profiles, amount, card reference, and status.

These types are used by:
- Pages to type props and local state.
- Charts to type chart data and hover points.
- Mock data to annotate exported datasets.

```mermaid
classDiagram
class NavItem {
+NavItemId id
+string label
}
class NavItemId {
<<union>>
"dashboard"
"revenue"
"history"
"profits"
"transactions"
}
class TxStatus {
<<union>>
"Success"
"Failed"
"Processing"
}
class Transaction {
+string id
+Sender sender
+Recipient recipient
+number amount
+string cardRef
+TxStatus status
}
class Sender {
+string name
+string handle
}
class Recipient {
+string name
+string handle
}
Transaction --> Sender : "has"
Transaction --> Recipient : "has"
```

**Diagram sources**
- [types.ts](file://src/types.ts#L1-L24)

**Section sources**
- [types.ts](file://src/types.ts#L1-L24)

### Mock Data Generation and Structure
The mock data module exports:
- KPIs: total revenue, net profit, total transactions, active accounts, each with label, value, and delta percentage.
- Recent transactions: an array of date groups, each containing items with name, handle, amount, and delta percentage.
- Top spender: profile with name, handle, amount, and delta percentage.
- Net profit series: a fixed-length numeric series for time-series charts.
- Donut breakdown: category labels and normalized fractional values.
- Daily volumes: a numeric series for bar charts.
- History transactions: a typed array of Transaction objects.

Validation patterns:
- Arrays are exported as readonly to prevent accidental mutation.
- Numeric series are constrained to positive values during chart computations.
- Percentages are formatted as decimals for display.

Extensibility:
- New datasets can be added alongside existing ones.
- Series lengths should remain consistent for time-series charts.
- Category breakdowns should sum to approximately 1.0 when normalized.

**Section sources**
- [mock.ts](file://src/data/mock.ts#L1-L118)

### Dashboard Page Data Flow
The Dashboard page composes:
- KPI cards using kpis.
- Recent transactions using recentTransactions.
- Top spender using topSpender.
- Net profit chart using netProfitSeries.
- Revenue donut using donutBreakdown.
- Daily volume bar chart using dailyVolumes.

Rendering logic:
- Money formatting is centralized.
- Chart utilities compute geometry and event handlers.
- Hover interactions update tooltips and positions.

```mermaid
sequenceDiagram
participant Dash as "DashboardPage.tsx"
participant Mock as "mock.ts"
participant Line as "LineChart"
participant Donut as "RevenueDonut"
participant Bar as "BarChart"
Dash->>Mock : Import kpis, recentTransactions, topSpender, netProfitSeries, donutBreakdown, dailyVolumes
Dash->>Line : Render with netProfitSeries
Dash->>Donut : Render with donutBreakdown
Dash->>Bar : Render with dailyVolumes
Line-->>Dash : Hover events -> tooltip updates
Donut-->>Dash : Segment hover -> tooltip updates
Bar-->>Dash : Bar hover -> tooltip updates
```

**Diagram sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [mock.ts](file://src/data/mock.ts#L1-L118)

**Section sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [mock.ts](file://src/data/mock.ts#L1-L118)

### Transactions Page Data Flow
The Transactions page:
- Filters historyTransactions by status.
- Computes status counts.
- Renders a table of transactions with status badges and money formatting.

```mermaid
flowchart TD
Start(["Load Transactions"]) --> ImportData["Import historyTransactions"]
ImportData --> ComputeCounts["Compute counts by status"]
ComputeCounts --> ApplyFilter{"Filter Active?"}
ApplyFilter --> |All| UseAll["Use full dataset"]
ApplyFilter --> |Specific Status| FilterByStatus["Filter by selected status"]
UseAll --> RenderTable["Render table rows"]
FilterByStatus --> RenderTable
RenderTable --> End(["Done"])
```

**Diagram sources**
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [mock.ts](file://src/data/mock.ts#L44-L117)

**Section sources**
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [mock.ts](file://src/data/mock.ts#L44-L117)

### Revenue Page Data Flow
The Revenue page:
- Displays KPIs and daily volume.
- Renders a donut chart from donutBreakdown.
- Renders a bar chart from dailyVolumes.

```mermaid
sequenceDiagram
participant Rev as "RevenuePage.tsx"
participant Mock as "mock.ts"
participant Donut as "RevenueDonut"
participant Bar as "BarChart"
Rev->>Mock : Import kpis, donutBreakdown, dailyVolumes
Rev->>Donut : Render with donutBreakdown
Rev->>Bar : Render with dailyVolumes
Donut-->>Rev : Hover updates tooltip
Bar-->>Rev : Hover updates tooltip
```

**Diagram sources**
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [mock.ts](file://src/data/mock.ts#L1-L118)

**Section sources**
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [mock.ts](file://src/data/mock.ts#L1-L118)

### Profits Page Data Flow
The Profits page:
- Displays KPIs.
- Renders a line chart from netProfitSeries with hover interactions.

```mermaid
sequenceDiagram
participant Prof as "ProfitsPage.tsx"
participant Mock as "mock.ts"
participant Line as "LineChart"
Prof->>Mock : Import kpis, netProfitSeries
Prof->>Line : Render with netProfitSeries
Line-->>Prof : Hover updates tooltip
```

**Diagram sources**
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)
- [mock.ts](file://src/data/mock.ts#L1-L118)

**Section sources**
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)
- [mock.ts](file://src/data/mock.ts#L1-L118)

### History Page Data Flow
The History page:
- Renders a paginated table of historyTransactions.

```mermaid
flowchart TD
Load["Load historyTransactions"] --> Render["Render table rows"]
Render --> End["Done"]
```

**Diagram sources**
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [mock.ts](file://src/data/mock.ts#L44-L117)

**Section sources**
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [mock.ts](file://src/data/mock.ts#L44-L117)

### RevenueBreakdownCard Reusable Donut
The RevenueBreakdownCard demonstrates a reusable donut component that:
- Accepts a typed Datum array.
- Computes angles and gradients.
- Provides interactive tooltips and keyboard support.

```mermaid
classDiagram
class Datum {
+string label
+number value
+string color
}
class DonutChart {
+Datum[] data
+number activeIndex
+function onActivate(index)
+function onDeactivate()
+number cx
+number cy
+number outerR
+number innerR
+number gapDeg
}
class TooltipPill {
+number x
+number y
+string label
+string value
}
DonutChart --> Datum : "renders"
TooltipPill --> Datum : "displays"
```

**Diagram sources**
- [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx#L1-L334)

**Section sources**
- [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx#L1-L334)

## Dependency Analysis
- Pages depend on the mock data module for datasets.
- Charts depend on typed arrays and hover interfaces.
- Types module is a shared dependency across pages and charts.
- App.tsx orchestrates page selection and passes no runtime data to pages.

```mermaid
graph LR
Types["types.ts"] --> Mock["mock.ts"]
Mock --> Dash["DashboardPage.tsx"]
Mock --> Rev["RevenuePage.tsx"]
Mock --> Prof["ProfitsPage.tsx"]
Mock --> Hist["HistoryPage.tsx"]
Mock --> Trans["TransactionsPage.tsx"]
App["App.tsx"] --> Dash
App --> Rev
App --> Prof
App --> Hist
App --> Trans
```

**Diagram sources**
- [types.ts](file://src/types.ts#L1-L24)
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [App.tsx](file://src/App.tsx#L1-L48)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)

**Section sources**
- [types.ts](file://src/types.ts#L1-L24)
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [App.tsx](file://src/App.tsx#L1-L48)

## Performance Considerations
- Chart computations (min/max, scaling, path generation) operate on small fixed-size arrays, minimizing overhead.
- Memoization is used in reusable components to avoid recomputation when inputs are unchanged.
- Hover interactions update minimal state and DOM nodes, keeping UI responsive.
- Money formatting is centralized to reduce repeated locale computations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Unexpected NaN or zero values in charts:
  - Ensure series arrays are non-empty and contain finite numbers.
  - Normalize category breakdowns so totals are meaningful.
- Hover tooltips not appearing:
  - Verify pointer events and aria labels are attached to interactive elements.
  - Confirm chart utilities receive non-null hover callbacks.
- Transaction filtering yields empty results:
  - Check filter state and ensure the selected status exists in historyTransactions.
- Money formatting inconsistencies:
  - Use the shared formatter to ensure consistent currency formatting.

**Section sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)

## Conclusion
The NUEXA Financial Dashboard’s data layer is intentionally simple and explicit. Strongly-typed interfaces ensure correctness, while a dedicated mock data module supplies realistic datasets for all analytical views. The page components consume these datasets to render charts and tables, with clear separation of concerns and straightforward extension points for integrating real data sources.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Data Lifecycle and Extensibility
- Data lifecycle:
  - Define or fetch raw data.
  - Transform into typed shapes (KPIs, transactions, series).
  - Export as immutable datasets from the mock module.
  - Import in pages and pass to charts and tables.
- Extensibility:
  - Add new datasets alongside existing ones in the mock module.
  - Extend types if new fields are required.
  - Integrate real APIs by replacing mock imports with async data fetching and state updates.
  - Maintain consistent shapes to avoid breaking changes in consumers.

[No sources needed since this section provides general guidance]