# TypeScript Interfaces

<cite>
**Referenced Files in This Document**
- [types.ts](file://src/types.ts)
- [mock.ts](file://src/data/mock.ts)
- [Sidebar.tsx](file://src/components/Sidebar.tsx)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx)
- [App.tsx](file://src/App.tsx)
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
This document provides comprehensive TypeScript interface documentation for the NUEXA Financial Dashboard. It focuses on the type definitions for navigation items and transactions, along with their usage patterns across React components. The goal is to help developers understand how to safely extend interfaces, maintain type consistency, and integrate these types into UI components.

## Project Structure
The project follows a conventional React + TypeScript setup with a clear separation of concerns:
- Type definitions live in a dedicated module under src/types.ts
- Mock data is centralized in src/data/mock.ts
- UI components are organized under src/components and src/pages
- Application routing and state are handled in src/App.tsx

```mermaid
graph TB
Types["src/types.ts<br/>Defines NavItem, NavItemId, TxStatus, Transaction"]
Mock["src/data/mock.ts<br/>Provides mock data including Transaction[]"]
Sidebar["src/components/Sidebar.tsx<br/>Uses NavItem and NavItemId"]
TransactionsPage["src/pages/TransactionsPage.tsx<br/>Uses Transaction and TxStatus"]
HistoryPage["src/pages/HistoryPage.tsx<br/>Uses Transaction"]
App["src/App.tsx<br/>Defines navigation items and active NavItemId"]
Types --> Sidebar
Types --> TransactionsPage
Types --> HistoryPage
Types --> App
Mock --> TransactionsPage
Mock --> HistoryPage
```

**Diagram sources**
- [types.ts](file://src/types.ts#L1-L24)
- [mock.ts](file://src/data/mock.ts#L44-L118)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [App.tsx](file://src/App.tsx#L1-L48)

**Section sources**
- [types.ts](file://src/types.ts#L1-L24)
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [App.tsx](file://src/App.tsx#L1-L48)

## Core Components
This section documents the primary TypeScript interfaces and types used throughout the application.

- NavItemId union type
  - Purpose: Strongly-typed identifiers for navigation items
  - Allowed values: 'dashboard', 'revenue', 'history', 'profits', 'transactions'
  - Usage: Used as the id property in NavItem and as the active state type in App

- NavItem interface
  - Properties:
    - id: NavItemId
    - label: string
  - Usage: Represents sidebar navigation entries

- TxStatus type alias
  - Purpose: Strongly-typed transaction status values
  - Allowed values: 'Success', 'Failed', 'Processing'
  - Usage: Enforces consistent status values across the application

- Transaction interface
  - Properties:
    - id: string
    - sender: object with name and handle
    - recipient: object with name and handle
    - amount: number
    - cardRef: string
    - status: TxStatus
  - Usage: Represents financial transaction records

**Section sources**
- [types.ts](file://src/types.ts#L1-L24)

## Architecture Overview
The type system enforces consistency across the application:
- Navigation items are strongly typed using NavItemId
- Transaction data is modeled with Transaction
- Status values are constrained by TxStatus
- Mock data provides realistic examples for development and testing

```mermaid
classDiagram
class NavItemId {
<<union>>
"dashboard"
"revenue"
"history"
"profits"
"transactions"
}
class NavItem {
+NavItemId id
+string label
}
class TxStatus {
<<union>>
"Success"
"Failed"
"Processing"
}
class Transaction {
+string id
+object sender
+object recipient
+number amount
+string cardRef
+TxStatus status
}
NavItem --> NavItemId : "uses"
Transaction --> TxStatus : "uses"
```

**Diagram sources**
- [types.ts](file://src/types.ts#L1-L24)

## Detailed Component Analysis

### Navigation Types Integration
The navigation system demonstrates strong typing through NavItemId and NavItem:
- Sidebar component accepts NavItem[] and uses NavItemId for active state
- App component defines navigation items with explicit NavItemId literals
- iconById mapping ensures compile-time safety for icon selection

```mermaid
sequenceDiagram
participant App as "App.tsx"
participant Sidebar as "Sidebar.tsx"
participant Types as "types.ts"
App->>Types : Import NavItemId
App->>App : Define nav items with NavItemId literals
App->>Sidebar : Pass items : NavItem[], active : NavItemId
Sidebar->>Types : Import NavItem, NavItemId
Sidebar->>Sidebar : Render buttons with iconById mapping
Sidebar-->>App : onChange(NavItemId)
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L11-L32)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [types.ts](file://src/types.ts#L1-L6)

**Section sources**
- [App.tsx](file://src/App.tsx#L11-L32)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [types.ts](file://src/types.ts#L1-L6)

### Transaction Types Integration
Transaction types are used consistently across pages:
- TransactionsPage uses Transaction and TxStatus for filtering and display
- HistoryPage consumes Transaction data for rendering
- Mock data provides realistic Transaction[] instances

```mermaid
sequenceDiagram
participant TransactionsPage as "TransactionsPage.tsx"
participant Mock as "mock.ts"
participant Types as "types.ts"
TransactionsPage->>Types : Import Transaction, TxStatus
TransactionsPage->>Mock : Import historyTransactions : Transaction[]
TransactionsPage->>TransactionsPage : Filter by TxStatus
TransactionsPage->>TransactionsPage : Render status badges
Mock-->>TransactionsPage : historyTransactions data
```

**Diagram sources**
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [mock.ts](file://src/data/mock.ts#L44-L118)
- [types.ts](file://src/types.ts#L8-L24)

**Section sources**
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [mock.ts](file://src/data/mock.ts#L44-L118)
- [types.ts](file://src/types.ts#L8-L24)

### Status Validation Patterns
The application demonstrates several patterns for validating and using TxStatus:
- Filter type unions: 'All' | TxStatus for UI controls
- Record-based counting: Record<TxStatus, number> for status aggregation
- Conditional styling: statusClass() function mapping TxStatus to CSS classes

```mermaid
flowchart TD
Start(["Select Filter"]) --> CheckAll{"Is 'All' selected?"}
CheckAll --> |Yes| ShowAll["Show all transactions"]
CheckAll --> |No| FilterByStatus["Filter by selected TxStatus"]
FilterByStatus --> CountStatus["Count occurrences by TxStatus"]
CountStatus --> RenderUI["Render status cards and table rows"]
ShowAll --> RenderUI
RenderUI --> End(["UI Updated"])
```

**Diagram sources**
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L6-L26)

**Section sources**
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L6-L26)

## Dependency Analysis
The type system creates clear dependencies between modules:
- All components depend on types.ts for type definitions
- Pages consume mock data that conforms to Transaction interface
- Sidebar depends on NavItem and NavItemId for navigation rendering

```mermaid
graph TB
Types["src/types.ts"]
Sidebar["src/components/Sidebar.tsx"]
TransactionsPage["src/pages/TransactionsPage.tsx"]
HistoryPage["src/pages/HistoryPage.tsx"]
App["src/App.tsx"]
Mock["src/data/mock.ts"]
Types --> Sidebar
Types --> TransactionsPage
Types --> HistoryPage
Types --> App
Mock --> TransactionsPage
Mock --> HistoryPage
```

**Diagram sources**
- [types.ts](file://src/types.ts#L1-L24)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [App.tsx](file://src/App.tsx#L1-L48)
- [mock.ts](file://src/data/mock.ts#L44-L118)

**Section sources**
- [types.ts](file://src/types.ts#L1-L24)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [App.tsx](file://src/App.tsx#L1-L48)
- [mock.ts](file://src/data/mock.ts#L44-L118)

## Performance Considerations
- Using union types (NavItemId, TxStatus) provides compile-time guarantees without runtime overhead
- Literal types in mock data enable efficient tree-shaking and dead code elimination
- Type aliases reduce memory footprint compared to complex interface hierarchies
- Strict typing enables better IDE support and reduces runtime errors

## Troubleshooting Guide
Common type-related issues and solutions:

- **Invalid NavItemId values**: Ensure navigation item ids match allowed union values
- **Transaction status mismatches**: Verify TxStatus values are exactly 'Success', 'Failed', or 'Processing'
- **Missing properties in Transaction**: Check that all required fields are present in data sources
- **Type inference problems**: Use explicit type annotations for complex generic scenarios

Best practices for extending interfaces:
- Prefer type aliases for simple enumerations (TxStatus)
- Use interfaces for complex object shapes (NavItem)
- Leverage readonly arrays for immutable data structures
- Apply strict null checks for optional properties
- Use discriminated unions for variant data types

**Section sources**
- [types.ts](file://src/types.ts#L1-L24)
- [package.json](file://package.json#L16-L28)

## Conclusion
The NUEXA Financial Dashboard demonstrates robust TypeScript usage through carefully designed interfaces and type aliases. The type system ensures:
- Compile-time safety for navigation and transaction data
- Consistent status handling across components
- Clear boundaries between data models and UI logic
- Extensible architecture for future enhancements

These patterns provide a solid foundation for maintaining type safety as the application grows and evolves.