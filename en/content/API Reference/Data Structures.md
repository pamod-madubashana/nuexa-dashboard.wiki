# Data Structures

<cite>
**Referenced Files in This Document**
- [types.ts](file://src/types.ts)
- [mock.ts](file://src/data/mock.ts)
- [App.tsx](file://src/App.tsx)
- [Sidebar.tsx](file://src/components/Sidebar.tsx)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx)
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
This document describes the data structures and mock data system used by the NUEXA Financial Dashboard. It focuses on:
- The Transaction interface and NavItem configuration objects
- Generated data patterns and constants
- Mock data generation functions and utilities
- Data validation patterns and type safety guarantees
- Data transformation utilities and consumption in components
- Data flow patterns and integration with chart implementations
- Data lifecycle, generation parameters, and customization options

## Project Structure
The data system is organized around strongly typed interfaces and constants exported from a single module, consumed by page components and shared utilities.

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
TP["src/pages/TransactionsPage.tsx"]
HP["src/pages/HistoryPage.tsx"]
P["src/pages/ProfitsPage.tsx"]
end
subgraph "UI Shell"
APP["src/App.tsx"]
SB["src/components/Sidebar.tsx"]
end
APP --> SB
APP --> D
APP --> R
APP --> HP
APP --> P
APP --> TP
D --> M
R --> M
TP --> M
HP --> M
P --> M
SB --> T
D --> T
R --> T
TP --> T
HP --> T
P --> T
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [types.ts](file://src/types.ts#L1-L24)
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)

**Section sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [types.ts](file://src/types.ts#L1-L24)
- [mock.ts](file://src/data/mock.ts#L1-L118)

## Core Components
This section documents the primary data structures and constants used across the dashboard.

- Transaction interface
  - Purpose: Represents a financial transaction record with sender/recipient identities, amount, card reference, and status.
  - Fields:
    - id: string
    - sender: { name: string; handle: string }
    - recipient: { name: string; handle: string }
    - amount: number
    - cardRef: string
    - status: TxStatus
  - Validation: Strongly typed via union literal type TxStatus; consumers can rely on exhaustive checks for status values.

- NavItem configuration object
  - Purpose: Describes sidebar navigation entries with id and label.
  - Fields:
    - id: NavItemId (union literal constrained to known routes)
    - label: string
  - Usage: Constructed in App and passed to Sidebar for rendering.

- KPI data
  - Purpose: Provides key financial indicators for the dashboard.
  - Structure: Object with keys totalRevenue, netProfit, totalTransactions, activeAccounts.
  - Each item includes label, value, and deltaPct.

- Recent transactions grouping
  - Purpose: Groups recent transaction items by date for display.
  - Structure: Array of { date: string; items: Array<{ name: string; handle: string; amount: number; deltaPct: number }> }.

- Top spender
  - Purpose: Highlights the top spending individual for quick insight.
  - Structure: { name: string; handle: string; amount: number; deltaPct: number }.

- Net profit series
  - Purpose: Series of numeric values representing net profit over time for charting.
  - Type: readonly number[].

- Donut breakdown
  - Purpose: Revenue category distribution for the donut chart.
  - Structure: Array of { label: string; value: number } where values are proportions.

- Daily volumes
  - Purpose: Daily transaction volume series for bar charting.
  - Type: readonly number[].

- History transactions
  - Purpose: Full transaction history dataset for filtering and display.
  - Type: Transaction[].

Type safety and validation patterns:
- TxStatus is a discriminated union literal type, enabling exhaustive switch-like handling.
- NavItemId is a union literal type, constraining navigation ids to known values.
- Many arrays are declared as readonly to prevent accidental mutation.
- Components consume typed data and derive derived values (e.g., totals, percentages) from constants.

**Section sources**
- [types.ts](file://src/types.ts#L1-L24)
- [mock.ts](file://src/data/mock.ts#L3-L118)
- [App.tsx](file://src/App.tsx#L12-L22)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L47)

## Architecture Overview
The data architecture follows a unidirectional flow:
- Types define contracts for all data shapes.
- mock.ts exports constants and arrays of typed data.
- Page components import and render these constants, transforming them into UI elements.
- Chart components receive numeric series and render interactive visualizations.

```mermaid
sequenceDiagram
participant App as "App.tsx"
participant Sidebar as "Sidebar.tsx"
participant Page as "DashboardPage.tsx"
participant Mock as "mock.ts"
participant Types as "types.ts"
App->>Sidebar : Render with NavItem[]
App->>Page : Render active page content
Page->>Mock : Import kpis, recentTransactions, topSpender,<br/>netProfitSeries, donutBreakdown, dailyVolumes
Page->>Types : Use TxStatus, Transaction
Note over Page,Mock : Page consumes typed constants and transforms them into charts and lists
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L47)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [types.ts](file://src/types.ts#L1-L24)

## Detailed Component Analysis

### Transaction Interface and Validation
- Structure: Defined in types.ts with strict field typing.
- Validation patterns:
  - TxStatus is a union literal, enabling safe handling of Success, Failed, Processing.
  - Components can safely branch on status without default cases.
- Consumption:
  - TransactionsPage.tsx demonstrates filtering and counting by status.
  - HistoryPage.tsx renders a table of transactions with status badges.

```mermaid
classDiagram
class Transaction {
+string id
+object sender
+object recipient
+number amount
+string cardRef
+TxStatus status
}
class TxStatus {
<<union>>
}
class NavItem {
+NavItemId id
+string label
}
class NavItemId {
<<union>>
}
Transaction --> TxStatus : "has"
NavItem --> NavItemId : "has"
```

**Diagram sources**
- [types.ts](file://src/types.ts#L8-L24)

**Section sources**
- [types.ts](file://src/types.ts#L8-L24)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L18-L35)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L9-L13)

### NavItem Configuration Objects
- Construction: App.tsx builds NavItem[] from NavItemId literals.
- Rendering: Sidebar.tsx maps NavItem[] to buttons with icons and labels.
- Type safety: NavItemId prevents typos and ensures only supported routes are used.

```mermaid
flowchart TD
Build["Build NavItem[] in App.tsx"] --> Pass["Pass to Sidebar.tsx"]
Pass --> Render["Render buttons with icons and labels"]
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L12-L22)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L30-L47)

**Section sources**
- [App.tsx](file://src/App.tsx#L12-L22)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L10-L16)

### Mock Data Generation Functions and Utilities
- KPI metrics calculation:
  - kpis object provides labeled metrics with values and delta percentages.
  - DashboardPage.tsx and RevenuePage.tsx consume kpis for display.
- Revenue breakdown data:
  - donutBreakdown provides category proportions; RevenuePage.tsx and DashboardPage.tsx compute amounts from total revenue.
- Transaction creation and population:
  - historyTransactions is a static array of Transaction objects.
  - TransactionsPage.tsx filters and counts transactions by status.
- Data transformation utilities:
  - fmtMoney(number) converts numeric values to USD currency strings.
  - dateLabel(i) generates formatted dates for charts.
  - avatarBg(seed) derives gradient backgrounds from seed strings.

```mermaid
flowchart TD
Start(["Import mock constants"]) --> KPI["Use kpis for KPI cards"]
Start --> Series["Use netProfitSeries/dailyVolumes for charts"]
Start --> Donut["Use donutBreakdown for revenue donut"]
Start --> Tx["Use historyTransactions for tables"]
KPI --> Dash["DashboardPage.tsx"]
Series --> Dash
Donut --> Dash
Tx --> Trans["TransactionsPage.tsx"]
Dash --> Utils["fmtMoney/dateLabel/avatarBg"]
Trans --> Utils
```

**Diagram sources**
- [mock.ts](file://src/data/mock.ts#L3-L118)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L4-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L4-L323)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L8-L167)

**Section sources**
- [mock.ts](file://src/data/mock.ts#L3-L118)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L4-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L4-L323)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L8-L167)

### Data Consumption in Components
- DashboardPage.tsx:
  - Imports kpis, netProfitSeries, donutBreakdown, dailyVolumes, recentTransactions, topSpender.
  - Renders KPI cards, recent transactions, top spender, net profit line chart, revenue donut, and daily volume bars.
  - Uses fmtMoney and dateLabel for formatting.
- RevenuePage.tsx:
  - Imports kpis, dailyVolumes, donutBreakdown.
  - Renders revenue KPI, donut chart, and daily revenue bars.
- TransactionsPage.tsx:
  - Filters and counts transactions by status; renders a table and status breakdown.
- HistoryPage.tsx:
  - Renders the full transaction history table.
- ProfitsPage.tsx:
  - Renders net profit chart and notes.

```mermaid
sequenceDiagram
participant Dash as "DashboardPage.tsx"
participant Rev as "RevenuePage.tsx"
participant Trans as "TransactionsPage.tsx"
participant Hist as "HistoryPage.tsx"
participant Prof as "ProfitsPage.tsx"
participant Mock as "mock.ts"
Dash->>Mock : Import constants
Rev->>Mock : Import constants
Trans->>Mock : Import historyTransactions
Hist->>Mock : Import historyTransactions
Prof->>Mock : Import kpis, netProfitSeries
Dash-->>Dash : Render KPIs, charts, lists
Rev-->>Rev : Render donut and bars
Trans-->>Trans : Filter and render table
Hist-->>Hist : Render full table
Prof-->>Prof : Render net profit chart
```

**Diagram sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)
- [mock.ts](file://src/data/mock.ts#L1-L118)

**Section sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L272-L323)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L28-L167)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L15-L79)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L123-L226)

### Data Flow Patterns and Chart Integrations
- Line chart (net profit):
  - Receives a readonly number[] and optional hover handlers.
  - Computes SVG path points and renders interactive circles.
- Bar chart (daily volumes):
  - Receives a readonly number[] and computes bar heights relative to the maximum.
- Donut chart (revenue breakdown):
  - Receives an array of { label, value } and computes angles from proportions.
  - Multiplies proportion values by total revenue to show absolute amounts.

```mermaid
flowchart TD
Series["Numeric series"] --> Line["LineChart"]
Series --> Bars["BarChart"]
Pairs["{label,value} pairs"] --> Donut["RevenueDonut"]
Line --> SVG["SVG path and circles"]
Bars --> Grid["Grid of bars"]
Donut --> Paths["Arc paths and tooltips"]
```

**Diagram sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L21-L149)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L185-L349)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L351-L452)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L13-L177)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L179-L270)

**Section sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L21-L149)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L185-L349)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L351-L452)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L13-L177)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L179-L270)

### Data Lifecycle, Generation Parameters, and Customization
- Data lifecycle:
  - Types define contracts.
  - mock.ts defines constants and arrays.
  - Pages import and transform data for UI.
- Generation parameters:
  - Numeric series lengths and values are fixed in mock.ts.
  - Proportions in donutBreakdown sum to approximately 1.0.
  - KPI values and deltas are static.
- Customization options:
  - Replace mock.ts constants with dynamic data sources (e.g., API responses).
  - Adjust chart sizes and thresholds by editing component props and internal calculations.
  - Extend NavItem[] in App.tsx to add new routes.
  - Modify fmtMoney formatting or dateLabel logic for different locales/timeframes.

**Section sources**
- [mock.ts](file://src/data/mock.ts#L3-L118)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L4-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L4-L323)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [App.tsx](file://src/App.tsx#L12-L22)

## Dependency Analysis
The following diagram shows how components depend on types and mock data.

```mermaid
graph LR
Types["types.ts"] --> Sidebar["Sidebar.tsx"]
Types --> Dashboard["DashboardPage.tsx"]
Types --> Revenue["RevenuePage.tsx"]
Types --> Transactions["TransactionsPage.tsx"]
Types --> History["HistoryPage.tsx"]
Types --> Profits["ProfitsPage.tsx"]
Mock["mock.ts"] --> Dashboard
Mock --> Revenue
Mock --> Transactions
Mock --> History
Mock --> Profits
```

**Diagram sources**
- [types.ts](file://src/types.ts#L1-L24)
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)

**Section sources**
- [types.ts](file://src/types.ts#L1-L24)
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)

## Performance Considerations
- Prefer readonly arrays for series data to avoid accidental mutations and enable predictable rendering.
- Memoize derived computations (e.g., totals, proportions) when recomputing is expensive.
- Keep chart series sizes reasonable to minimize SVG path computation and DOM updates.
- Use efficient filtering/counting patterns (as seen in TransactionsPage.tsx) to avoid unnecessary re-renders.

## Troubleshooting Guide
Common issues and resolutions:
- Type errors on status or ids:
  - Ensure TxStatus and NavItemId unions are used consistently; avoid string literals that are not part of the union.
- Missing mock data:
  - Verify imports from mock.ts are present in the consuming component.
- Chart anomalies:
  - Confirm series arrays are non-empty and numeric; check for zero-length arrays that could cause division by zero.
- Formatting inconsistencies:
  - Use fmtMoney for currency and dateLabel for dates to keep UI consistent.

**Section sources**
- [types.ts](file://src/types.ts#L8-L24)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L18-L35)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L4-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L4-L323)

## Conclusion
The NUEXA Financial Dashboard mock data system is built around strong TypeScript types and clearly defined constants. Components consume these data structures to render charts, tables, and KPI cards. The design emphasizes type safety, readability, and straightforward extensibility for future integration with real data sources.