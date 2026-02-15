# API Reference

<cite>
**Referenced Files in This Document**
- [types.ts](file://src/types.ts)
- [mock.ts](file://src/data/mock.ts)
- [Sidebar.tsx](file://src/components/Sidebar.tsx)
- [Icon.tsx](file://src/components/Icon.tsx)
- [TopBar.tsx](file://src/components/TopBar.tsx)
- [App.tsx](file://src/App.tsx)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx)
- [index.css](file://src/index.css)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Types and Interfaces](#core-types-and-interfaces)
4. [Mock Data API](#mock-data-api)
5. [UI Components API](#ui-components-api)
6. [Charts and Visualization Components](#charts-and-visualization-components)
7. [Component Integration Patterns](#component-integration-patterns)
8. [Accessibility and Styling](#accessibility-and-styling)
9. [Type Safety and Error Handling](#type-safety-and-error-handling)
10. [Troubleshooting Guide](#troubleshooting-guide)
11. [Conclusion](#conclusion)

## Introduction
This API reference documents the NUEXA Financial Dashboard components and data structures. It covers TypeScript interfaces, component props, mock data generation, chart components, styling classes, accessibility attributes, and integration patterns. The goal is to provide a comprehensive guide for developers integrating or extending the dashboard.

## Project Structure
The project follows a component-based architecture with clear separation between types, data, UI components, and page layouts.

```mermaid
graph TB
subgraph "Types"
T1[src/types.ts]
end
subgraph "Data"
D1[src/data/mock.ts]
end
subgraph "Components"
C1[src/components/Sidebar.tsx]
C2[src/components/Icon.tsx]
C3[src/components/TopBar.tsx]
end
subgraph "Pages"
P1[src/pages/DashboardPage.tsx]
P2[src/pages/TransactionsPage.tsx]
P3[src/pages/RevenuePage.tsx]
P4[src/pages/HistoryPage.tsx]
P5[src/pages/ProfitsPage.tsx]
end
subgraph "App Shell"
A1[src/App.tsx]
A2[src/index.css]
end
A1 --> C1
A1 --> C3
A1 --> P1
A1 --> P2
A1 --> P3
A1 --> P4
A1 --> P5
C1 --> C2
P1 --> D1
P2 --> D1
P3 --> D1
P4 --> D1
P5 --> D1
A1 --> A2
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L1-L48)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [Icon.tsx](file://src/components/Icon.tsx#L1-L209)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L1-L323)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L1-L226)
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [index.css](file://src/index.css#L1-L745)

**Section sources**
- [App.tsx](file://src/App.tsx#L1-L48)
- [index.css](file://src/index.css#L1-L745)

## Core Types and Interfaces
This section defines the fundamental TypeScript types used throughout the application.

### NavItemId
Represents navigation item identifiers with literal union type for compile-time safety.

- Type: `'dashboard' | 'revenue' | 'history' | 'transactions' | 'profits'`
- Usage: Used as the active state identifier and event handler parameter type

### NavItem
Defines navigation items with strongly-typed id and label.

- Fields:
  - `id: NavItemId` - Unique identifier
  - `label: string` - Display label for the navigation item

### TxStatus
Transaction status enumeration with literal union type.

- Type: `'Success' | 'Failed' | 'Processing'`
- Usage: Indicates transaction processing state

### Transaction
Core transaction data structure with nested sender and recipient information.

- Fields:
  - `id: string` - Unique transaction identifier
  - `sender: { name: string; handle: string }` - Sender identity
  - `recipient: { name: string; handle: string }` - Recipient identity
  - `amount: number` - Transaction amount in USD cents
  - `cardRef: string` - Card reference string
  - `status: TxStatus` - Current transaction status

**Section sources**
- [types.ts](file://src/types.ts#L1-L24)

## Mock Data API
The mock data module provides realistic financial data for demonstration and development.

### KPI Data
Key Performance Indicators with label, value, and percentage change.

- Structure: `{ label: string; value: number; deltaPct: number }`
- Values:
  - `totalRevenue`: $56,420 with 6.8% increase
  - `netProfit`: $18,960 with 2.5% increase
  - `totalTransactions`: 342 with 4.8% decrease
  - `activeAccounts`: 563 with 1.0% decrease

### Chart Data Series
Pre-generated data arrays for visualization components.

- `netProfitSeries`: Array of 9 integers representing net profit values
- `dailyVolumes`: Array of 9 integers representing daily transaction volumes
- `donutBreakdown`: Array of category objects with label and proportion

### Transaction Collections
- `historyTransactions`: Array of Transaction objects with realistic sample data
- `recentTransactions`: Array of date-grouped transaction items
- `topSpender`: Object containing top spender information

### Data Generation Functions
The mock module exports constants rather than functions, providing immediate access to pre-generated data.

**Section sources**
- [mock.ts](file://src/data/mock.ts#L1-L118)

## UI Components API

### Sidebar Component
Primary navigation component with icon support and active state management.

#### Props
- `items: NavItem[]` - Array of navigation items to display
- `active: NavItemId` - Currently selected navigation item
- `onChange: (id: NavItemId) => void` - Event handler for navigation changes

#### Events
- `onClick` on each navigation button triggers `onChange` with the clicked item's id
- No internal state management - relies on parent component for active state

#### Accessibility
- Uses `aria-hidden` on icons within buttons
- Buttons have `type="button"` for proper form behavior
- Active state indicated by CSS class `.navItem--active`

#### Styling Classes
- `.sidebar`: Main container with gradient background
- `.navItem`: Base navigation item styling with hover effects
- `.navItem--active`: Active state styling with accent colors
- `.navIcon`: Icon container with sizing
- `.navLabel`: Text label styling

**Section sources**
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)

### Icon Component
SVG icon rendering component with comprehensive icon library.

#### Props
- `name: IconName` - Required icon identifier
- `size?: number` - Icon size with default 18px
- `className?: string` - Additional CSS class names
- `style?: CSSProperties` - Inline styles
- `title?: string` - Accessible title text

#### Icon Library
Supported icons: `spark`, `grid`, `revenue`, `history`, `profits`, `transactions`, `logout`, `filter`, `chevDown`, `pencil`

#### Accessibility Features
- Automatically sets `aria-hidden` on SVG when no title is provided
- Supports explicit `title` prop for screen readers
- Icons are decorative by default when no title is specified

#### Styling
- Fixed viewBox of "0 0 24 24"
- Responsive sizing based on `size` prop
- Uses `currentColor` for stroke/fill colors

**Section sources**
- [Icon.tsx](file://src/components/Icon.tsx#L1-L209)

### TopBar Component
Header component displaying current page title and action buttons.

#### Props
- `active: NavItemId` - Current active navigation item

#### Features
- Dynamic title based on active navigation item
- Filter button with dropdown functionality
- Sort by button with chevron indicator

#### Accessibility
- Filter button has `aria-label="Filter"`
- Sort by button includes visual chevron indicator
- Proper semantic HTML structure

**Section sources**
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)

## Charts and Visualization Components

### LineChart Component (DashboardPage)
Interactive line chart with hover capabilities and gradient effects.

#### Props
- `values: readonly number[]` - Array of numeric values
- `onHover?: (p: HoverPoint) => void` - Optional hover callback
- `onLeave?: () => void` - Optional leave callback

#### HoverPoint Interface
- `index: number` - Index of hovered data point
- `x: number` - X-coordinate in chart space

#### Features
- SVG-based rendering with gradient fills
- Interactive hover points with circles
- Pointer event handling for mouse and touch
- Keyboard navigation support (tabIndex)

#### Accessibility
- Hover points have `role="button"` and `tabIndex`
- Screen reader labels for interactive elements
- Focus and blur state management

### RevenueDonut Component (DashboardPage)
Interactive donut chart for revenue breakdown visualization.

#### Props
- `data: ReadonlyArray<{ label: string; value: number }>` - Chart data

#### Features
- SVG-based donut slices with gradients
- Interactive segments with hover tooltips
- Dynamic positioning and sizing
- Real-time calculations for percentages

#### Tooltip Behavior
- Shows category and calculated revenue amounts
- Positioning based on slice geometry
- Smooth transitions and animations

### BarChart Component (RevenuePage)
Simple bar chart for daily volume visualization.

#### Props
- `values: readonly number[]` - Array of numeric values

#### Features
- Grid-based bar layout
- Gradient bar styling
- Interactive tooltips with date labels
- Responsive design

**Section sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L21-L149)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L185-L349)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L351-L452)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L42-L177)
- [RevenuePage.tsx](file://src/pages/RevenuePage.tsx#L179-L270)

## Component Integration Patterns

### Navigation Flow
The application uses a controlled navigation pattern where the parent component manages active state and passes it down to child components.

```mermaid
sequenceDiagram
participant App as App Component
participant Sidebar as Sidebar Component
participant Page as Active Page
App->>App : useState<NavItemId>('dashboard')
App->>Sidebar : items, active, onChange
Sidebar->>App : onChange(activeId)
App->>App : setActive(activeId)
App->>Page : Render active page content
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)

### Transaction Filtering Pattern
The TransactionsPage demonstrates filtering and state management patterns.

```mermaid
flowchart TD
Start([Component Mount]) --> InitState["Initialize filter state"]
InitState --> LoadData["Load transaction data"]
LoadData --> ComputeCounts["Calculate status counts"]
ComputeCounts --> RenderTable["Render filtered table"]
FilterChange["User selects filter"] --> UpdateState["Update filter state"]
UpdateState --> FilterData["Filter transaction array"]
FilterData --> RenderTable
RenderTable --> NoResults{"Any results?"}
NoResults --> |No| ShowEmpty["Show empty state message"]
NoResults --> |Yes| ShowTable["Show transaction table"]
```

**Diagram sources**
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L28-L166)

### Chart Interaction Pattern
Chart components demonstrate event-driven interaction patterns.

```mermaid
sequenceDiagram
participant User as User
participant Chart as Chart Component
participant Handler as Parent Handler
User->>Chart : Hover over data point
Chart->>Handler : onHover({index, x})
Handler->>Handler : Update state with hover data
Handler->>Chart : Re-render with tooltip
User->>Chart : Mouse leaves chart
Chart->>Handler : onLeave()
Handler->>Handler : Clear hover state
Handler->>Chart : Re-render without tooltip
```

**Diagram sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L614)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L123-L225)

**Section sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L28-L166)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L614)
- [ProfitsPage.tsx](file://src/pages/ProfitsPage.tsx#L123-L225)

## Accessibility and Styling

### Accessibility Features
- **Screen Reader Support**: All interactive elements have appropriate ARIA attributes
- **Keyboard Navigation**: Interactive elements support tab navigation
- **Focus Management**: Proper focus indicators and focus trap patterns
- **Semantic HTML**: Correct use of HTML elements for their intended purposes

### Key Accessibility Attributes
- `aria-label`: Used for actionable elements without visible text
- `aria-pressed`: Indicates toggle state for filter buttons
- `aria-hidden`: Applied to decorative icons within buttons
- `role="button"`: Applied to non-button interactive elements
- `tabIndex`: Added to focusable elements

### Styling System
The application uses a comprehensive CSS class system with consistent naming patterns:

#### Layout Classes
- `.appFrame`: Main application container with grid layout
- `.sidebar`, `.appMain`, `.appContent`: Application shell structure
- `.card`, `.card--pad`: Content containers with glass-morphism effect

#### Component-Specific Classes
- `.navItem`, `.navItem--active`: Navigation styling
- `.pillBtn`: Button styling for actions
- `.status`, `.status--ok`, `.status--bad`, `.status--warn`: Status indicators
- `.chartWrap`, `.netProfitWrap`: Chart container styling

#### Responsive Design
- Media queries for mobile optimization
- Flexible grid layouts adapting to screen size
- Hidden labels on smaller screens for compact navigation

**Section sources**
- [index.css](file://src/index.css#L1-L745)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L77-L100)

## Type Safety and Error Handling

### Compile-Time Type Safety
- Literal union types prevent invalid navigation IDs
- Strict interface definitions ensure data consistency
- Generic constraints on chart components prevent runtime errors
- Event handler signatures enforce correct parameter types

### Runtime Error Prevention
- Optional callback handlers with null checks
- Defensive array operations with fallback values
- Safe DOM manipulation with bounds checking
- Graceful degradation for unsupported features

### Best Practices
- Always validate external data against type definitions
- Use defensive programming for DOM measurements
- Implement proper cleanup for event listeners
- Handle edge cases in data transformations

**Section sources**
- [types.ts](file://src/types.ts#L1-L24)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L37-L42)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L18-L26)

## Troubleshooting Guide

### Common Issues and Solutions

#### Navigation Not Working
- **Problem**: Clicking sidebar items doesn't change pages
- **Solution**: Ensure `onChange` prop is passed correctly and updates state
- **Check**: Verify `active` prop matches expected NavItemId values

#### Chart Rendering Issues
- **Problem**: Charts not displaying or showing incorrect data
- **Solution**: Verify data arrays are non-empty and numeric
- **Check**: Ensure chart components receive proper width/height props

#### Icon Display Problems
- **Problem**: Icons not showing or appearing distorted
- **Solution**: Check icon names against supported icon library
- **Verify**: SVG viewBox and sizing properties are correct

#### Accessibility Concerns
- **Problem**: Screen readers not announcing interactive elements
- **Solution**: Add appropriate ARIA attributes and labels
- **Test**: Use browser developer tools to inspect accessibility tree

### Performance Considerations
- **Optimize re-renders**: Use `useMemo` for expensive computations
- **Lazy loading**: Consider lazy loading heavy chart components
- **Event throttling**: Implement debouncing for pointer events
- **Memory management**: Clean up event listeners in useEffect cleanup

**Section sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [Icon.tsx](file://src/components/Icon.tsx#L23-L32)

## Conclusion
The NUEXA Financial Dashboard provides a robust foundation for financial data visualization with strong type safety, comprehensive accessibility features, and flexible component architecture. The documented APIs enable developers to integrate new features, customize existing components, and extend the dashboard with additional financial metrics and visualizations while maintaining code quality and user experience standards.