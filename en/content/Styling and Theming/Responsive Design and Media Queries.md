# Responsive Design and Media Queries

<cite>
**Referenced Files in This Document**
- [index.css](file://src/index.css)
- [App.css](file://src/App.css)
- [App.tsx](file://src/App.tsx)
- [Sidebar.tsx](file://src/components/Sidebar.tsx)
- [TopBar.tsx](file://src/components/TopBar.tsx)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx)
- [main.tsx](file://src/main.tsx)
- [types.ts](file://src/types.ts)
- [package.json](file://package.json)
- [index-5a6NEQTJ.css](file://dist/assets/index-5a6NEQTJ.css)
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
This document explains the responsive design system and media query implementation in the NUEXA Financial Dashboard. It covers the breakpoint system, mobile-first approach, responsive grid layouts, and how the sidebar transforms to a compact navigation at smaller screens. It also documents typography scaling, modern CSS features used (container queries, CSS logical properties, viewport units), and mobile-specific UI adaptations such as touch-friendly interactions and performance considerations.

## Project Structure
The responsive system is implemented primarily through CSS custom properties, grid-based layouts, and a single breakpoint at 980px. The React application composes a fixed frame layout with a sidebar and main content area, while page-level components define their own responsive grids.

```mermaid
graph TB
subgraph "React Application"
APP["App.tsx"]
SB["Sidebar.tsx"]
TB["TopBar.tsx"]
DP["DashboardPage.tsx"]
end
subgraph "Styling"
ICSS["index.css"]
ACSS["App.css"]
DISTCSS["dist/assets/index-5a6NEQTJ.css"]
end
APP --> SB
APP --> TB
APP --> DP
APP --> ICSS
DP --> ICSS
ACSS --> DISTCSS
ICSS --> DISTCSS
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [TopBar.tsx](file://src/components/TopBar.tsx#L16-L33)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L614)
- [index.css](file://src/index.css#L1-L745)
- [App.css](file://src/App.css#L1-L43)
- [index-5a6NEQTJ.css](file://dist/assets/index-5a6NEQTJ.css#L1-L2)

**Section sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [index.css](file://src/index.css#L63-L83)
- [main.tsx](file://src/main.tsx#L1-L11)

## Core Components
- Global theme and layout tokens are defined in CSS custom properties and applied to the root element and layout containers.
- The app frame uses a two-column grid: a collapsible sidebar and a main content area.
- Page-level components define their own responsive grids using CSS Grid with minmax and repeat patterns.
- A single media query breakpoint at 980px triggers major layout transformations for both the frame and page content.

Key responsive elements:
- Frame layout: sidebar width adapts between 220px and 280px using clamp and viewport-relative widths; at 980px, the sidebar collapses to a narrow column and labels disappear.
- Content grids: KPI rows, transaction lists, charts, and bottom panels use repeat and minmax to reflow into single-column layouts on small screens.
- Typography: font sizes scale consistently across components; headings and labels reduce in size on smaller screens.
- Touch-friendly interactions: buttons and interactive elements increase hit areas and hover/focus states remain accessible.

**Section sources**
- [index.css](file://src/index.css#L21-L23)
- [index.css](file://src/index.css#L75-L83)
- [index.css](file://src/index.css#L700-L744)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L476-L505)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L507-L596)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L598-L611)

## Architecture Overview
The responsive architecture centers on:
- A mobile-first CSS foundation with a single breakpoint at 980px.
- CSS custom properties for consistent spacing, colors, and typography.
- CSS Grid for flexible, content-driven layouts.
- Minimal JavaScript-driven responsive behavior; most changes are declarative via CSS.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant Root as "#root"
participant Frame as ".appFrame"
participant Sidebar as ".sidebar"
participant Content as ".appContent"
participant Page as "DashboardPage"
Browser->>Root : Render app shell
Root->>Frame : Establish grid layout
Frame->>Sidebar : Fixed width column (clamp)
Frame->>Content : Flexible main column
Browser->>Page : Render page content
Page->>Page : Apply grid classes for responsive layout
Browser->>Browser : Media query activates at 980px
Browser->>Frame : Switch to narrow sidebar column
Browser->>Page : Reorder grids to single-column
Browser->>Sidebar : Hide labels and brand text
```

**Diagram sources**
- [index.css](file://src/index.css#L63-L83)
- [index.css](file://src/index.css#L700-L744)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L476-L611)
- [App.tsx](file://src/App.tsx#L26-L46)

## Detailed Component Analysis

### Frame Layout and Sidebar Transformation
The frame establishes a two-column grid with a collapsible sidebar. At 980px, the sidebar collapses to a narrow column and text labels are hidden. This creates a compact navigation suitable for mobile devices.

```mermaid
flowchart TD
Start(["Viewport Width"]) --> Check{"Width ≤ 980px?"}
Check --> |Yes| Narrow["Set sidebar column to 82px<br/>Hide labels and brand text"]
Check --> |No| Wide["Keep sidebar between 220–280px<br/>Show labels and brand text"]
Narrow --> Grids["Apply single-column grids to page content"]
Wide --> Grids
Grids --> End(["Responsive Layout"])
```

**Diagram sources**
- [index.css](file://src/index.css#L700-L744)
- [index.css](file://src/index.css#L75-L83)

**Section sources**
- [index.css](file://src/index.css#L75-L83)
- [index.css](file://src/index.css#L700-L744)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L20-L56)

### Responsive Grid Layouts
Page-level components use CSS Grid with minmax and repeat to create adaptive layouts:
- KPI row: auto-fit columns with a minimum width of 220px.
- Mid section: two-column layout with minmax constraints for content and chart areas.
- Bottom section: auto-fit columns with a minimum width of 320px.
- Transaction list: responsive two-column layout with a fixed right panel for top spenders.
- History table: reduces to four columns and hides the last column on small screens.

```mermaid
flowchart TD
A["KPI Row"] --> A1["repeat(auto-fit, minmax(220px, 1fr))"]
B["Mid Section"] --> B1["minmax(380px, 520px) + minmax(0, 1fr)"]
C["Bottom Section"] --> C1["repeat(auto-fit, minmax(320px, 1fr))"]
D["Transaction List"] --> D1["minmax(0, 1fr) + minmax(180px, 240px)"]
E["History Table"] --> E1["Reduce to 4 columns<br/>Hide last column"]
```

**Diagram sources**
- [index.css](file://src/index.css#L268-L273)
- [index.css](file://src/index.css#L322-L327)
- [index.css](file://src/index.css#L464-L469)
- [index.css](file://src/index.css#L362-L367)
- [index.css](file://src/index.css#L632-L648)
- [index.css](file://src/index.css#L727-L734)

**Section sources**
- [index.css](file://src/index.css#L268-L273)
- [index.css](file://src/index.css#L316-L327)
- [index.css](file://src/index.css#L464-L469)
- [index.css](file://src/index.css#L362-L367)
- [index.css](file://src/index.css#L632-L648)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L476-L611)

### Typography Scaling and Readability
Typography remains consistent across breakpoints:
- Base font family and line height are defined in the root.
- Heading sizes and label sizes decrease slightly on smaller screens.
- Interactive labels and icons remain readable with increased hit areas.

**Section sources**
- [index.css](file://src/index.css#L25-L27)
- [index.css](file://src/index.css#L262-L266)
- [index.css](file://src/index.css#L158-L160)
- [index.css](file://src/index.css#L219-L223)

### Modern CSS Features
- Container queries: Not used in the current codebase.
- CSS logical properties: Used for horizontal margins and alignment (e.g., margin-inline).
- Viewport units: Used for dynamic sizing (e.g., min-height with dvh, clamp for responsive widths).
- CSS Grid: Extensively used for layout composition and reflow.

**Section sources**
- [index.css](file://src/index.css#L64-L67)
- [index.css](file://src/index.css#L71-L72)
- [index.css](file://src/index.css#L76-L77)
- [index.css](file://src/index.css#L620-L621)

### Mobile-Specific UI Adaptations
- Collapsed sidebar with icon-only navigation and hidden labels.
- Single-column content grids for KPIs, charts, and bottom panels.
- Reduced table columns and hidden action column for history.
- Increased button sizes and improved touch targets.
- Scrollbar hiding for cleaner visuals on small screens.

**Section sources**
- [index.css](file://src/index.css#L700-L744)
- [index.css](file://src/index.css#L727-L734)
- [index.css](file://src/index.css#L684-L698)

### Touch-Friendly Interactions
- Buttons and interactive elements use hover/focus states for keyboard accessibility.
- Charts and graphs support pointer events for hover interactions.
- Lists and cards provide clear affordances for selection and navigation.

**Section sources**
- [index.css](file://src/index.css#L134-L138)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L560-L595)

## Dependency Analysis
The responsive behavior depends on:
- CSS custom properties for consistent spacing and theming.
- CSS Grid for layout composition.
- A single media query breakpoint at 980px to trigger transformations.
- Component composition in React that applies the appropriate CSS classes.

```mermaid
graph LR
Types["types.ts"] --> App["App.tsx"]
App --> Sidebar["Sidebar.tsx"]
App --> TopBar["TopBar.tsx"]
App --> Dashboard["DashboardPage.tsx"]
CSS["index.css"] --> App
CSS --> Dashboard
CSS --> Dist["dist/assets/index-5a6NEQTJ.css"]
```

**Diagram sources**
- [types.ts](file://src/types.ts#L1-L6)
- [App.tsx](file://src/App.tsx#L11-L47)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [TopBar.tsx](file://src/components/TopBar.tsx#L16-L33)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L614)
- [index.css](file://src/index.css#L1-L745)
- [index-5a6NEQTJ.css](file://dist/assets/index-5a6NEQTJ.css#L1-L2)

**Section sources**
- [types.ts](file://src/types.ts#L1-L6)
- [App.tsx](file://src/App.tsx#L11-L47)
- [index.css](file://src/index.css#L1-L745)

## Performance Considerations
- CSS Grid and clamp reduce layout recalculation overhead by adapting to content and viewport.
- Using dvh for min-height ensures reliable full-screen layout without scrollbars.
- Scrollbar hiding avoids layout shifts on small screens.
- Minimal JavaScript-driven responsive logic keeps rendering lightweight.
- Chart components use pointer events and minimal DOM updates for hover interactions.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Sidebar labels not appearing on small screens: Verify the media query at 980px is applied and the relevant classes are present.
- Content not reflowing to single column: Ensure the page grid classes are applied and the media query is active.
- Typography readability on small screens: Confirm font sizes and line heights are defined in the root and used consistently.
- Touch target sizing: Increase button sizes and ensure adequate spacing around interactive elements.

**Section sources**
- [index.css](file://src/index.css#L700-L744)
- [index.css](file://src/index.css#L25-L27)
- [index.css](file://src/index.css#L684-L698)

## Conclusion
The NUEXA Financial Dashboard employs a clean, mobile-first responsive design centered on CSS Grid and a single breakpoint at 980px. The frame layout collapses the sidebar to a compact navigation, while page-level grids reflow into single-column layouts on small screens. Typography remains consistent, and modern CSS features like clamp, dvh, and logical properties contribute to robust, maintainable responsiveness. Touch-friendly interactions and performance-conscious choices ensure a smooth experience across devices.