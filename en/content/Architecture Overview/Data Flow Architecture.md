# Data Flow Architecture

<cite>
**Referenced Files in This Document**
- [mock.ts](file://src/data/mock.ts)
- [types.ts](file://src/types.ts)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx)
- [App.tsx](file://src/App.tsx)
- [main.tsx](file://src/main.tsx)
- [Sidebar.tsx](file://src/components/Sidebar.tsx)
- [TopBar.tsx](file://src/components/TopBar.tsx)
- [Icon.tsx](file://src/components/Icon.tsx)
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
This document explains the data flow architecture in the NUEXA Financial Dashboard. It focuses on how mock data is generated and consumed across page components, the TypeScript interfaces that ensure type safety, and the unidirectional data flow from data generators through props to UI rendering. It also covers how components manage local state with React hooks and transform data for visualization.

## Project Structure
The application follows a feature-based structure with clear separation between data generation, types, pages, and shared components:
- Data generation: src/data/mock.ts exports financial datasets and KPIs
- Type definitions: src/types.ts defines shared TypeScript interfaces
- Pages: src/pages/* implement page-level components that consume mock data
- Shared components: src/components/* provide reusable UI elements
- Application shell: src/App.tsx orchestrates navigation and renders pages
- Entry point: src/main.tsx mounts the React application

```mermaid
graph TB
subgraph "Application Shell"
APP["App.tsx"]
MAIN["main.tsx"]
end
subgraph "Navigation"
SIDEBAR["Sidebar.tsx"]
TOPBAR["TopBar.tsx"]
end
subgraph "Pages"
DASHBOARD["DashboardPage.tsx"]
REVENUE["RevenuePage.tsx"]
HISTORY["HistoryPage.tsx"]
PROFITS["ProfitsPage.tsx"]
TRANSACTIONS["TransactionsPage.tsx"]
end
subgraph "Data Layer"
MOCK["mock.ts"]
TYPES["types.ts"]
end
MAIN --> APP
APP --> SIDEBAR
APP --> TOPBAR
APP --> DASHBOARD
APP --> REVENUE
APP --> HISTORY
APP --> PROFITS
APP --> TRANSACTIONS
DASHBOARD --> MOCK
REVENUE --> MOCK
HISTORY --> MOCK
PROFITS --> MOCK
TRANSACTIONS --> MOCK
DASHBOARD --> TYPES
HISTORY --> TYPES
TRANSACTIONS --> TYPES
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [main.tsx](file://src/main.tsx#L1-L11)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [TopBar.tsx](file://src/components/TopBar.tsx#L16-L33)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [types.ts](file://src/types.ts#L1-L24)

**Section sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [main.tsx](file://src/main.tsx#L1-L11)
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [types.ts](file://src/types.ts#L1-L24)

## Core Components
- Mock data generator: Provides financial datasets and KPIs used by page components
- TypeScript interfaces: Define shapes for navigation items, transaction statuses, and transaction records
- Page components: Consume mock data, manage local state with React hooks, and render visualizations
- Navigation components: Provide user-driven routing and context to the application

Key responsibilities:
- mock.ts: Exports constants for KPIs, recent transactions, top spender, net profit series, revenue breakdown, daily volumes, and a transaction history array typed with Transaction
- types.ts: Defines NavItemId, NavItem, TxStatus, and Transaction interfaces
- Pages: Import mock data and render charts, tables, and cards
- App.tsx: Manages active navigation item and renders the selected page

**Section sources**
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [types.ts](file://src/types.ts#L1-L24)
- [App.tsx](file://src/App.tsx#L11-L47)

## Architecture Overview
The data flow follows a strict unidirectional pattern:
1. Data generators (mock.ts) produce immutable datasets
2. Page components import these datasets and pass them as props to child components
3. Child components (charts, tables) render visualizations and accept event callbacks via props
4. Local state is managed within components using React hooks for hover interactions and filtering
5. UI updates occur through re-rendering triggered by state changes

```mermaid
sequenceDiagram
participant User as "User"
participant App as "App.tsx"
participant Sidebar as "Sidebar.tsx"
participant Page as "Page Component"
participant Chart as "Chart Component"
participant Mock as "mock.ts"
User->>Sidebar : Click navigation item
Sidebar->>App : onChange(id)
App->>App : setState(active=id)
App->>Page : Render selected page
Page->>Mock : Import datasets
Page->>Chart : Pass data via props
Chart->>Chart : Use props to render visualization
User->>Chart : Hover/interact
Chart->>Page : onHover/onLeave callback
Page->>Page : Update local state (useState)
Page->>Chart : Re-render with new state
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L24-L40)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L34-L46)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L614)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L123-L225)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L272-L322)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L15-L78)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L28-L166)
- [mock.ts](file://src/data/mock.ts#L1-L118)

## Detailed Component Analysis

### Mock Data Generation System
The mock data module centralizes financial datasets:
- KPIs: total revenue, net profit, total transactions, active accounts with labels, values, and percentage deltas
- Recent transactions: grouped by date with items containing names, handles, amounts, and deltas
- Top spender: individual record with name, handle, amount, and delta
- Net profit series: numeric array for line chart visualization
- Revenue breakdown: array of category labels and proportions
- Daily volumes: numeric array for bar chart visualization
- History transactions: array of Transaction objects with sender/recipient details, amount, card reference, and status

Type safety:
- Transaction interface ensures consistent shape across pages
- Numeric arrays are typed as readonly to prevent mutation
- KPI objects and breakdown entries use literal types for labels and values

Data consumption patterns:
- Pages import specific datasets and pass them as props to visualization components
- Some pages compute derived values (e.g., revenue amounts from totals and proportions)

**Section sources**
- [mock.ts](file://src/data/mock.ts#L3-L8)
- [mock.ts](file://src/data/mock.ts#L10-L25)
- [mock.ts](file://src/data/mock.ts#L27-L32)
- [mock.ts](file://src/data/mock.ts#L34-L42)
- [mock.ts](file://src/data/mock.ts#L44-L117)
- [types.ts](file://src/types.ts#L10-L23)

### TypeScript Interfaces and Type Safety
Shared types define the contract between components:
- NavItemId: Literal union of navigation identifiers
- NavItem: Shape for navigation items with id and label
- TxStatus: Literal union of transaction statuses
- Transaction: Shape for transaction records with nested sender and recipient profiles

Type safety mechanisms:
- Explicitly typed imports in pages ensure compile-time checks
- Readonly arrays in mock.ts prevent accidental mutations
- Event handler signatures in chart components enforce correct prop contracts

Relationship to components:
- App.tsx uses NavItemId for active state and NavItem for navigation list
- Pages consume Transaction arrays and TxStatus unions for rendering and filtering

**Section sources**
- [types.ts](file://src/types.ts#L1-L6)
- [types.ts](file://src/types.ts#L8-L8)
- [types.ts](file://src/types.ts#L10-L23)
- [App.tsx](file://src/App.tsx#L24-L24)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L3-L3)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L4-L4)

### Unidirectional Data Flow
The flow from data to UI:
- Data generators (mock.ts) export constants
- Page components import datasets and pass them to child components
- Child components render visualizations and accept callbacks via props
- Local state updates trigger re-renders, maintaining a predictable update path

Props and callbacks:
- LineChart receives values and optional onHover/onLeave handlers
- RevenueDonut receives data and manages internal hover state
- BarChart receives values and displays tooltips on hover
- TransactionsPage manages filter state and computes counts locally

**Section sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L21-L29)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L185-L200)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L351-L352)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L13-L21)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L42-L65)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L28-L35)

### Component Data Consumption Patterns
- DashboardPage: Imports KPIs, recent transactions, top spender, net profit series, revenue breakdown, and daily volumes; renders KPI cards, recent transactions, top spender, line chart, donut chart, and bar chart
- RevenuePage: Imports KPIs, daily volumes, and revenue breakdown; renders KPI cards, donut chart, and bar chart
- HistoryPage: Imports historyTransactions and renders a transaction table with status indicators
- ProfitsPage: Imports KPIs and net profit series; renders a line chart with hover tooltip
- TransactionsPage: Imports historyTransactions, manages filter state, computes status counts, and renders a filtered table

Local state management:
- useState is used for hover interactions (active point indices) and filtering (selected filter)
- Derived computations (e.g., counts by status) occur within components

**Section sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)

### Visualization Components and Data Transformations
- LineChart: Transforms numeric series into SVG path coordinates; calculates min/max for scaling; maps pointer events to discrete indices
- RevenueDonut: Computes angles and positions for pie slices; transforms proportion values into dollar amounts using total revenue
- BarChart: Computes bar heights relative to the maximum value; generates date labels from a base date

Data transformations:
- Currency formatting via localized formatting functions
- Percentage formatting for deltas and status labels
- Date formatting for tooltips and labels

**Section sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L21-L149)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L185-L349)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L351-L452)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L13-L121)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L42-L177)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L179-L270)

### Navigation and Routing
- App.tsx maintains active navigation state and renders the selected page
- Sidebar maps NavItem arrays to buttons and triggers onChange callbacks
- TopBar displays the current page title based on active NavItemId

**Section sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [TopBar.tsx](file://src/components/TopBar.tsx#L16-L33)

## Dependency Analysis
The dependency graph highlights how pages depend on mock data and types, while shared components remain decoupled from data sources.

```mermaid
graph LR
MOCK["mock.ts"]
TYPES["types.ts"]
DASH["DashboardPage.tsx"]
REV["RevenuePage.tsx"]
HIS["HistoryPage.tsx"]
PROF["ProfitsPage.tsx"]
TRANS["TransactionsPage.tsx"]
APP["App.tsx"]
SB["Sidebar.tsx"]
TB["TopBar.tsx"]
APP --> SB
APP --> TB
APP --> DASH
APP --> REV
APP --> HIS
APP --> PROF
APP --> TRANS
DASH --> MOCK
DASH --> TYPES
REV --> MOCK
REV --> TYPES
HIS --> MOCK
HIS --> TYPES
PROF --> MOCK
PROF --> TYPES
TRANS --> MOCK
TRANS --> TYPES
```

**Diagram sources**
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [types.ts](file://src/types.ts#L1-L24)
- [App.tsx](file://src/App.tsx#L11-L47)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [TopBar.tsx](file://src/components/TopBar.tsx#L16-L33)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)

**Section sources**
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [types.ts](file://src/types.ts#L1-L24)
- [App.tsx](file://src/App.tsx#L11-L47)

## Performance Considerations
- Immutable data: Using readonly arrays and constant exports prevents accidental mutations and enables efficient rendering
- Local state minimization: Components manage minimal state for hover interactions, reducing unnecessary re-renders
- Computed values: Derived computations (e.g., counts) are performed within components to keep data centralized in mock.ts
- SVG rendering: Charts use SVG paths and gradients, which are GPU-accelerated and efficient for small-to-medium datasets

## Troubleshooting Guide
Common issues and resolutions:
- Type mismatches: Ensure imports use the correct types from types.ts; verify Transaction interface fields match mock data
- Missing data: Confirm that mock.ts exports are imported by the target page; verify dataset names and keys
- Hover state inconsistencies: Check that chart components receive onHover/onLeave callbacks and that local state updates are handled correctly
- Tooltip positioning: Verify coordinate calculations in chart components and that state updates trigger re-renders

**Section sources**
- [types.ts](file://src/types.ts#L1-L24)
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L614)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L123-L225)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L272-L322)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L28-L166)

## Conclusion
The NUEXA Financial Dashboard employs a clean, unidirectional data flow architecture. Mock data is centralized in a single module, strongly typed with TypeScript interfaces, and consumed by page components that manage local state for interactive visualizations. This design ensures type safety, maintainability, and predictable rendering across the application.