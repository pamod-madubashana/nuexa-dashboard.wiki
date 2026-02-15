# Styling and Theming

<cite>
**Referenced Files in This Document**
- [index.css](file://src/index.css)
- [App.css](file://src/App.css)
- [main.tsx](file://src/main.tsx)
- [Sidebar.tsx](file://src/components/Sidebar.tsx)
- [TopBar.tsx](file://src/components/TopBar.tsx)
- [Icon.tsx](file://src/components/Icon.tsx)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx)
- [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx)
- [mock.ts](file://src/data/mock.ts)
- [types.ts](file://src/types.ts)
- [index-5a6NEQTJ.css](file://dist/assets/index-5a6NEQTJ.css)
- [vite.config.ts](file://vite.config.ts)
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
10. [Appendices](#appendices)

## Introduction
This document describes the styling and theming architecture of the NUEXA Financial Dashboard. It explains the CSS architecture, design tokens, custom properties, dark theme implementation, responsive patterns, component styling strategy, and utility-first approach. It also documents color palette usage, typography system, spacing conventions, shadow effects, styling approaches for charts and interactive elements, layout components, browser compatibility, performance considerations, and customization guidelines for extending the design system.

## Project Structure
The styling system centers around a single global stylesheet that defines design tokens and base styles, and a set of page and component-specific styles. React components apply class names to render cards, lists, charts, and interactive elements. Charts are implemented with inline SVG and dynamic gradients, while icons are embedded SVGs that inherit color from currentColor.

```mermaid
graph TB
A["main.tsx<br/>mounts app"] --> B["index.css<br/>global design tokens & base styles"]
A --> C["App.tsx<br/>layout container"]
C --> D["Sidebar.tsx<br/>.sidebar, .navItem, .logout"]
C --> E["TopBar.tsx<br/>.topBar, .pillBtn"]
F["DashboardPage.tsx<br/>.card, .kpiRow, .chartCard"] --> G["SVG Charts<br/>Inline <svg>"]
H["TransactionsPage.tsx<br/>.historyHeader, .historyRow, .status"] --> G
I["RevenueBreakdownCard.tsx<br/>.rbc_*"] --> G
J["Icon.tsx<br/><svg> with currentColor"] --> D
K["mock.ts<br/>data for charts"] --> F
L["types.ts<br/>NavItem, Transaction"] --> D
M["index-5a6NEQTJ.css<br/>built CSS"] -.-> B
```

**Diagram sources**
- [main.tsx](file://src/main.tsx#L1-L11)
- [index.css](file://src/index.css#L1-L745)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx#L1-L334)
- [Icon.tsx](file://src/components/Icon.tsx#L1-L209)
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [types.ts](file://src/types.ts#L1-L24)
- [index-5a6NEQTJ.css](file://dist/assets/index-5a6NEQTJ.css#L1-L2)

**Section sources**
- [main.tsx](file://src/main.tsx#L1-L11)
- [index.css](file://src/index.css#L1-L745)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx#L1-L334)
- [Icon.tsx](file://src/components/Icon.tsx#L1-L209)
- [mock.ts](file://src/data/mock.ts#L1-L118)
- [types.ts](file://src/types.ts#L1-L24)
- [index-5a6NEQTJ.css](file://dist/assets/index-5a6NEQTJ.css#L1-L2)

## Core Components
- Global design tokens and base styles are defined in the root stylesheet and applied across the app.
- Layout containers (.appFrame, .sidebar, .appMain, .appContent) establish the main frame and content area.
- Cards (.card, .chartCard, .txCard) provide consistent elevation and spacing.
- Interactive elements (.pillBtn, .navItem, .iconBtn) use hover/focus states and theme-aware borders/shadows.
- Typography utilities (.h2, .muted) and spacing helpers (.kpiRow, .grid, .split) enable rapid composition.
- Dark theme is implemented via CSS custom properties and gradients; no explicit light/dark toggle is present in the codebase.

Key design tokens and variables:
- Background and panel colors: --bg0, --bg1, --panel0, --panel1, --panel2
- Stroke and text colors: --stroke0, --stroke1, --text0, --text1, --text2
- Semantic colors: --good, --bad, --warn
- Shadows: --shadowA, --shadowB, --shadowC
- Layout sizing: --sidebarMin, --sidebarMax, --contentMax
- Font family and rendering: font-family, line-height, font-weight, font-synthesis, text-rendering, -webkit-font-smoothing, -moz-osx-font-smoothing

Responsive breakpoints:
- A primary breakpoint at 980px adjusts sidebar, grids, and hides labels for compact screens.

**Section sources**
- [index.css](file://src/index.css#L1-L745)
- [App.css](file://src/App.css#L1-L43)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx#L1-L334)

## Architecture Overview
The styling architecture follows a design-token-driven approach with CSS custom properties and a utility-first class strategy. Components are styled via reusable classes that reference theme variables. Charts are rendered as inline SVG with dynamic gradients and filters, ensuring consistent theming without external image assets.

```mermaid
graph TB
subgraph "Theme Tokens"
T1["index.css :root<br/>--bg0, --bg1, --panel*, --stroke*, --text*, --good, --bad, --warn,<br/>--shadowA, --shadowB, --shadowC,<br/>--sidebarMin, --sidebarMax, --contentMax"]
end
subgraph "Base Styles"
B1["index.css body, #root, .appFrame, .sidebar, .appMain, .appContent"]
B2["index.css .card, .pillBtn, .navItem, .iconBtn, .status, .historyRow"]
end
subgraph "Components"
C1["Sidebar.tsx<br/>.sidebar, .navItem, .logout"]
C2["TopBar.tsx<br/>.topBar, .pillBtn"]
C3["Icon.tsx<br/><svg> with currentColor"]
end
subgraph "Pages"
P1["DashboardPage.tsx<br/>.kpiRow, .chartCard, .txCard"]
P2["TransactionsPage.tsx<br/>.historyHeader, .historyRow, .status"]
P3["RevenueBreakdownCard.tsx<br/>.rbc_*"]
end
T1 --> B1
T1 --> B2
B1 --> C1
B1 --> C2
B2 --> P1
B2 --> P2
C3 --> C1
C3 --> C2
P3 --> |"inline SVG"| T1
```

**Diagram sources**
- [index.css](file://src/index.css#L1-L745)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [Icon.tsx](file://src/components/Icon.tsx#L1-L209)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx#L1-L334)

## Detailed Component Analysis

### Design Tokens and Dark Theme
- The :root defines all theme variables, including background, panel, stroke, text, semantic colors, shadows, and layout sizes.
- The background uses layered radial gradients and a linear gradient over dark base colors, reinforcing the dark aesthetic.
- Semantic colors (--good, --bad, --warn) are used consistently in status chips and deltas.
- Shadows are expressed as custom properties for reuse across components.

Dark theme implementation:
- The entire palette is tuned for dark backgrounds and subtle lighting.
- No explicit light/dark toggle exists; the theme is static and assumes a dark environment.

**Section sources**
- [index.css](file://src/index.css#L1-L37)
- [index.css](file://src/index.css#L13-L20)

### Base Layout and Grid System
- The root container centers content with a max width and padding.
- The main app frame establishes a two-column grid: sidebar width via clamp() and a flexible content area.
- Borders, rounded corners, and layered shadows provide depth.
- Scrollbar hiding is handled for WebKit and non-WebKit engines.

Responsive adjustments:
- At 980px, the sidebar collapses to icons-only, grids stack vertically, and several labels are hidden.

**Section sources**
- [index.css](file://src/index.css#L63-L83)
- [index.css](file://src/index.css#L700-L744)

### Sidebar and Navigation
- The sidebar uses radial and linear gradients to simulate depth.
- Navigation items are styled with hover and active states; active item uses a gradient border and accent icon color.
- Logout button mirrors the pill button style but with reduced padding and a muted color.

**Section sources**
- [index.css](file://src/index.css#L85-L181)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)

### Top Bar and Action Buttons
- The top bar displays the active page title and action buttons.
- Pill buttons use theme-aware borders, backgrounds, and shadows; hover adjusts border and text color.

**Section sources**
- [index.css](file://src/index.css#L212-L246)
- [TopBar.tsx](file://src/components/TopBar.tsx#L16-L33)

### Cards and Panels
- Cards use layered gradients, borders, and shadows to achieve a frosted-glass effect.
- Padding utilities (.card--pad) standardize internal spacing.
- Panel titles and muted text leverage theme text variables.

**Section sources**
- [index.css](file://src/index.css#L247-L261)
- [index.css](file://src/index.css#L471-L475)

### Typography and Text Utilities
- A consistent font stack and rendering settings are applied globally.
- Utility classes provide heading sizes and muted color for secondary text.

**Section sources**
- [index.css](file://src/index.css#L25-L37)
- [index.css](file://src/index.css#L262-L266)

### Spacing Conventions
- Consistent gaps and paddings are used across grids and stacks.
- Container widths are constrained using min() and clamp() to maintain readability and responsiveness.

**Section sources**
- [index.css](file://src/index.css#L201-L205)
- [index.css](file://src/index.css#L76-L78)

### Shadow Effects
- Shadows are centralized as custom properties and composed per component.
- Typical combinations include external and inset shadows for depth and highlight.

**Section sources**
- [index.css](file://src/index.css#L17-L19)
- [index.css](file://src/index.css#L249-L251)

### Color Palette Usage
- Backgrounds: --bg0, --bg1
- Panels: --panel0, --panel1, --panel2
- Strokes: --stroke0, --stroke1
- Text: --text0, --text1, --text2
- Semantics: --good (positive), --bad (negative), --warn (warning)

Status chips and deltas reflect semantic colors with theme-aware borders and backgrounds.

**Section sources**
- [index.css](file://src/index.css#L2-L15)
- [index.css](file://src/index.css#L306-L314)
- [index.css](file://src/index.css#L661-L682)

### Interactive Elements
- Hover and focus states adjust borders and text color for affordance.
- Buttons and chips use shadows and borders to imply depth.

**Section sources**
- [index.css](file://src/index.css#L134-L138)
- [index.css](file://src/index.css#L242-L245)
- [index.css](file://src/index.css#L695-L698)

### Charts and Visualizations
Charts are implemented as inline SVG with dynamic gradients and filters. They rely on theme variables for colors and effects.

- Net Profit Line Chart
  - Renders a filled path with gradient overlays and horizontal grid lines.
  - Uses pointer events for hover interactions and accessibility attributes.
  - Gradients and filters are defined inline for consistent theming.

- Revenue Donut Chart
  - Builds pie slices from polar coordinates and renders tooltips with backdrop blur.
  - Uses gradients and a soft shadow filter for depth.

- Daily Volume Bar Chart
  - Renders bars with gradient fills and subtle borders.
  - Provides tooltip with date and value on hover.

- Revenue Breakdown Card (standalone component)
  - Self-contained card with its own CSS module.
  - Uses gradients, filters, and a tooltip pill with fixed geometry.

```mermaid
flowchart TD
Start(["Chart Interaction"]) --> Hover["Pointer Enter/Move"]
Hover --> Compute["Compute Active Index/Position"]
Compute --> RenderTip["Render Tooltip at X,Y"]
RenderTip --> Focus["Keyboard Focus (optional)"]
Focus --> Compute
Hover --> Leave["Pointer Leave/Blur"]
Leave --> ClearTip["Clear Tooltip"]
ClearTip --> End(["Idle"])
```

**Diagram sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L21-L149)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L185-L349)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L351-L452)
- [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx#L77-L176)

**Section sources**
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L21-L149)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L185-L349)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L351-L452)
- [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx#L77-L176)

### Tables and Lists
- Tables use grid layouts with fixed column ratios and muted headers.
- Rows include hover states and status chips with semantic colors.
- Lists and groups compose rows with avatars and metadata.

**Section sources**
- [index.css](file://src/index.css#L632-L682)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L12-L16)

### Icons
- Icons are inline SVGs that inherit color from currentColor.
- The Icon component accepts size and className/style props, enabling consistent sizing and theming.

**Section sources**
- [Icon.tsx](file://src/components/Icon.tsx#L23-L208)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L40-L43)
- [TopBar.tsx](file://src/components/TopBar.tsx#L22-L29)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L150-L152)

## Dependency Analysis
The styling pipeline depends on Vite for bundling and React for mounting. The global stylesheet is imported in the main entry point. Built assets are emitted under dist/assets.

```mermaid
graph LR
Vite["vite.config.ts"] --> Build["Build Process"]
Build --> Dist["dist/assets/index-5a6NEQTJ.css"]
React["main.tsx"] --> ImportCSS["import './index.css'"]
ImportCSS --> Runtime["Runtime Styles"]
```

**Diagram sources**
- [vite.config.ts](file://vite.config.ts#L1-L11)
- [main.tsx](file://src/main.tsx#L1-L11)
- [index-5a6NEQTJ.css](file://dist/assets/index-5a6NEQTJ.css#L1-L2)

**Section sources**
- [vite.config.ts](file://vite.config.ts#L1-L11)
- [main.tsx](file://src/main.tsx#L1-L11)
- [index-5a6NEQTJ.css](file://dist/assets/index-5a6NEQTJ.css#L1-L2)

## Performance Considerations
- CSS custom properties reduce duplication and improve maintainability; they are evaluated at render time and incur minimal overhead.
- Inline SVG charts avoid network requests and enable precise theming via gradients and filters.
- Gradients and shadows are reused via variables to minimize repeated declarations.
- Scrollbar hiding avoids layout shifts on non-WebKit browsers.
- clamp() and min() help prevent excessive reflows during responsive resizing.

Recommendations:
- Keep theme variable updates scoped to :root to maximize caching benefits.
- Prefer CSS variables for colors and radii to simplify future theme swaps.
- Avoid heavy JavaScript-driven animations for charts; current pointer events are efficient.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Colors not updating: Ensure components reference theme variables (e.g., var(--text0), var(--stroke0)).
- Hover/focus states missing: Verify interactive classes (.navItem:hover, .pillBtn:hover) are applied.
- Charts not visible: Confirm SVG viewBox and width/height are set; check pointer event handlers and aria roles.
- Sidebar overlaps content: Adjust --sidebarMin/--sidebarMax or grid-template-columns in .appFrame.
- Scrollbars appear: Apply scrollbar-width: none and -ms-overflow-style: none; ensure ::-webkit-scrollbar is hidden.

**Section sources**
- [index.css](file://src/index.css#L134-L138)
- [index.css](file://src/index.css#L242-L245)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L57-L148)
- [index.css](file://src/index.css#L700-L744)

## Conclusion
The NUEXA Financial Dashboard employs a robust, design-token-driven CSS architecture with a strong dark theme identity. The utility-first class strategy and reusable components enable rapid development while maintaining visual consistency. Charts are implemented with inline SVG for performance and flexibility. The system is responsive, accessible, and ready for extension with additional theme variables and component classes.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Media Query Patterns
- Primary breakpoint at 980px adjusts sidebar width, grid layouts, and text labels for compact screens.

**Section sources**
- [index.css](file://src/index.css#L700-L744)

### Extending the Design System
Guidelines:
- Add new tokens to :root in index.css.
- Create new component classes that reference existing tokens.
- Introduce semantic modifiers (e.g., .status--ok) for status variants.
- Keep chart visuals self-contained with inline gradients and filters.
- Use clamp() and min() for responsive sizing.

**Section sources**
- [index.css](file://src/index.css#L1-L37)
- [index.css](file://src/index.css#L661-L682)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L283-L349)