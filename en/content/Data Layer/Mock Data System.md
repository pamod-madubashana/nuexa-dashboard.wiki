# Mock Data System

<cite>
**Referenced Files in This Document**
- [mock.ts](file://src/data/mock.ts)
- [types.ts](file://src/types.ts)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx)
- [App.tsx](file://src/App.tsx)
- [Sidebar.tsx](file://src/components/Sidebar.tsx)
- [TopBar.tsx](file://src/components/TopBar.tsx)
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
This document describes the mock data generation system used by the NUEXA Financial Dashboard. It explains how KPI metrics, transaction histories, revenue breakdowns, net profit series, and daily volumes are generated and consumed across the dashboard’s pages. It also documents the TypeScript interfaces that enforce type safety, the algorithms used to create realistic financial data, validation patterns, and the data lifecycle. Guidance is included for extending the mock data system with new data types.

## Project Structure
The mock data resides in a single module that exports constants for KPIs, recent transactions, top spender, net profit series, revenue breakdown, daily volumes, and a history of transactions. Pages consume these constants to render charts, cards, and tables. Types define the shape of transaction-related data.

```mermaid
graph TB
subgraph "Data Layer"
M["src/data/mock.ts"]
end
subgraph "Types"
T["src/types.ts"]
end
subgraph "Pages"
D["src/pages/DashboardPage.tsx"]
R["src/pages/RevenuePage.tsx"]
P["src/pages/ProfitsPage.tsx"]
TP["src/pages/TransactionsPage.tsx"]
H["src/pages/HistoryPage.tsx"]
end
subgraph "UI Shell"
APP["src/App.tsx"]
SB["src/components/Sidebar.tsx"]
TBAR["src/components/TopBar.tsx"]
end
APP --> SB
APP --> TBAR
APP --> D
APP --> R
APP --> P
APP --> TP
APP --> H
D --> M
R --> M
P --> M
TP --> M
H --> M
D --> T
TP --> T
H --> T
```

**Diagram sources**
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [types.ts](file://src/types.ts#L1-L24)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [App.tsx](file://src/App.tsx#L1-L48)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)

**Section sources**
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [types.ts](file://src/types.ts#L1-L24)
- [App.tsx](file://src/App.tsx#L1-L48)

## Core Components
This section outlines the primary mock datasets and their roles in the dashboard.

- KPI metrics: Total Revenue, Net Profit, Total Transactions, Active Accounts. Each metric includes a label, numeric value, and percentage delta.
- Recent transactions: A grouped list of recent transfers with sender/recipient details and amounts.
- Top spender: A representative customer profile and spending statistics.
- Net profit series: A fixed-length numeric series used for line chart rendering.
- Revenue breakdown: A labeled portion distribution used for pie/donut visualization.
- Daily volumes: A numeric series representing daily transaction or revenue volumes.
- Transaction history: A typed array of transaction records with sender/recipient identities, amounts, card references, and statuses.

These datasets are imported by multiple pages to power charts, cards, and tables.

**Section sources**
- [mock.ts](file://src/data/mock.ts#L3-L42)
- [types.ts](file://src/types.ts#L10-L23)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L614)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L272-L322)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L123-L225)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L28-L166)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L15-L78)

## Architecture Overview
The mock data system follows a unidirectional data flow:
- Data module exports constants.
- Page components import and render these constants.
- Charts and visualizations compute derived values (e.g., scaling, angles) from the constants.
- Types ensure compile-time safety for transaction-related structures.

```mermaid
sequenceDiagram
participant App as "App.tsx"
participant Page as "DashboardPage.tsx"
participant Data as "mock.ts"
participant Types as "types.ts"
App->>Page : Render active page
Page->>Data : Import constants (kpis, recentTransactions, topSpender,<br/>netProfitSeries, donutBreakdown, dailyVolumes, historyTransactions)
Page->>Types : Use Transaction, TxStatus types
Page->>Page : Compute derived values (scaling, angles)
Page-->>App : Render UI with mock data
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L34-L42)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L614)
- [mock.ts](file://src/data/mock.ts#L3-L118)
- [types.ts](file://src/types.ts#L10-L23)

## Detailed Component Analysis

### KPI Metrics Generation
KPIs are defined as a structured object containing label, value, and delta percentage. They are used across pages to present summary metrics.

- Data structure: Object with keys for total revenue, net profit, total transactions, and active accounts.
- Consumption: Pages read label/value/deltaPct to render KPI cards.
- Validation: Values are numeric; deltas are percentages. No runtime validation is performed in the mock module.

```mermaid
flowchart TD
Start(["Import KPIs"]) --> Read["Read label, value, deltaPct"]
Read --> Render["Render KPI Card"]
Render --> End(["Done"])
```

**Diagram sources**
- [mock.ts](file://src/data/mock.ts#L3-L8)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L476-L505)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L276-L282)

**Section sources**
- [mock.ts](file://src/data/mock.ts#L3-L8)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L476-L505)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L276-L282)

### Transaction Data Creation
Transaction history is a typed array of transaction records. Each record includes identifiers for sender and recipient, amount, card reference, and status.

- Data structure: Array of Transaction with nested sender and recipient objects.
- Validation: Uses TxStatus union type; values are constrained to Success, Failed, Processing.
- Consumption: Used by Transactions and History pages to render lists and summaries.

```mermaid
classDiagram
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
class TxStatus {
<<enumeration>>
"Success"
"Failed"
"Processing"
}
Transaction --> Sender : "has"
Transaction --> Recipient : "has"
Transaction --> TxStatus : "uses"
```

**Diagram sources**
- [types.ts](file://src/types.ts#L10-L23)

**Section sources**
- [types.ts](file://src/types.ts#L8-L23)
- [mock.ts](file://src/data/mock.ts#L44-L118)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L28-L166)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L15-L78)

### Revenue Breakdown Data
Revenue breakdown is a labeled portion distribution used to render a donut chart. Each segment contributes a fraction of the total revenue.

- Data structure: Array of label/value pairs.
- Consumption: Pages compute angles and draw segments; tooltip amounts derive from total revenue and segment value.
- Validation: Values are proportions; computed totals are normalized.

```mermaid
flowchart TD
Start(["Import donutBreakdown"]) --> Sum["Sum values to normalize"]
Sum --> Angles["Compute angles from normalized values"]
Angles --> Draw["Draw slices and tooltips"]
Draw --> End(["Done"])
```

**Diagram sources**
- [mock.ts](file://src/data/mock.ts#L36-L40)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L185-L349)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L42-L177)

**Section sources**
- [mock.ts](file://src/data/mock.ts#L36-L40)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L185-L349)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L42-L177)

### Net Profit Series Generation
Net profit series is a fixed-length numeric array used to render a line chart. Pages compute hover positions and scale values for visualization.

- Data structure: Numeric array.
- Consumption: Pages compute min/max/span, convert indices to coordinates, and render SVG paths.
- Validation: Values are numeric; hover indices are clamped to array bounds.

```mermaid
sequenceDiagram
participant Page as "ProfitsPage.tsx"
participant Data as "mock.ts"
Page->>Data : Import netProfitSeries
Page->>Page : Compute min/max/span
Page->>Page : Map indices to x/y coordinates
Page-->>Page : Render SVG path and circles
```

**Diagram sources**
- [mock.ts](file://src/data/mock.ts#L34-L34)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L13-L121)

**Section sources**
- [mock.ts](file://src/data/mock.ts#L34-L34)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L13-L121)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L21-L149)

### Daily Volume Tracking
Daily volumes represent a series of daily counts or monetary values. Pages render bar charts and derive the latest value for summary cards.

- Data structure: Numeric array.
- Consumption: Pages compute max for scaling and render bars; latest value is used for “last day” KPI.
- Validation: Values are numeric; scaling uses the maximum.

```mermaid
flowchart TD
Start(["Import dailyVolumes"]) --> Max["Find max for scaling"]
Max --> Bars["Render bars proportionally"]
Bars --> Latest["Show last day value"]
Latest --> End(["Done"])
```

**Diagram sources**
- [mock.ts](file://src/data/mock.ts#L42-L42)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L179-L270)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L351-L452)

**Section sources**
- [mock.ts](file://src/data/mock.ts#L42-L42)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L179-L270)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L351-L452)

### Recent Transactions and Top Spender
Recent transactions are grouped by date with items containing sender/recipient details and amounts. Top spender highlights a representative customer.

- Data structure: Grouped list with dates and items; top spender object with name, handle, amount, and delta.
- Consumption: Dashboard renders recent transaction blocks and a top spender badge.
- Validation: Names and handles are strings; amounts are numbers; delta is a percentage.

```mermaid
flowchart TD
Start(["Import recentTransactions, topSpender"]) --> RenderRecent["Render date groups and items"]
RenderRecent --> RenderTop["Render top spender card"]
RenderTop --> End(["Done"])
```

**Diagram sources**
- [mock.ts](file://src/data/mock.ts#L10-L32)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L507-L552)

**Section sources**
- [mock.ts](file://src/data/mock.ts#L10-L32)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L507-L552)

## Dependency Analysis
The mock data module is a central dependency for several pages. Pages import constants and types to render UI. There are no circular dependencies; the data module does not depend on pages.

```mermaid
graph LR
M["mock.ts"] --> D["DashboardPage.tsx"]
M --> R["RevenuePage.tsx"]
M --> P["ProfitsPage.tsx"]
M --> TP["TransactionsPage.tsx"]
M --> H["HistoryPage.tsx"]
T["types.ts"] --> D
T --> TP
T --> H
```

**Diagram sources**
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [types.ts](file://src/types.ts#L1-L24)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)

**Section sources**
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [types.ts](file://src/types.ts#L1-L24)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)

## Performance Considerations
- Constants are immutable arrays/objects; no recomputation overhead.
- Chart computations (min/max/span, coordinate mapping) are O(n) per dataset.
- Rendering scales bars and lines proportionally; keep series lengths reasonable for smooth UI.
- Tooltip updates are event-driven; ensure hover handlers are efficient.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Type errors on transaction fields: Ensure all Transaction fields are present and typed correctly.
- Chart anomalies: Verify series lengths and non-empty arrays before computing min/max/span.
- Tooltip inconsistencies: Confirm index clamping and bounds checks in hover handlers.
- Revenue breakdown totals: Ensure proportions sum to approximately 1.0 before normalization.

**Section sources**
- [types.ts](file://src/types.ts#L10-L23)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L31-L54)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L179-L270)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L13-L121)

## Conclusion
The mock data system provides a clean separation between data and presentation. It uses TypeScript interfaces to ensure type safety, exposes simple constants for consumption, and powers multiple dashboard pages with consistent financial metrics. The system is straightforward to extend and maintain.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Data Lifecycle and Generation Patterns
- Data lifecycle: Define constants in the data module; import in pages; compute derived values in components; render visuals.
- Generation patterns: Fixed constants for KPIs, series, and breakdowns; typed arrays for transactions; no runtime generation in the current codebase.
- Validation patterns: Compile-time validation via TypeScript; runtime checks for chart computations (bounds, normalization).

**Section sources**
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [types.ts](file://src/types.ts#L10-L23)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L31-L54)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L179-L270)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L13-L121)

### Extending the Mock Data System
Guidance for adding new data types:
- Define a new constant in the data module with a descriptive name and shape.
- Add a corresponding interface/type if the shape is complex.
- Import the constant in the target page(s) and render it using existing chart utilities or create new ones.
- Ensure type safety by using the new interface/type consistently.
- Update any related UI components that rely on the new data.

Example extension steps:
- Create a new dataset constant in the data module.
- Add a new type/interface in the types module if needed.
- Import and use the constant in the relevant page(s).
- Integrate with existing chart components or create new ones.

**Section sources**
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [types.ts](file://src/types.ts#L1-L24)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)