# CSS Architecture and Design Tokens

<cite>
**Referenced Files in This Document**
- [index.css](file://src/index.css)
- [App.css](file://src/App.css)
- [Sidebar.tsx](file://src/components/Sidebar.tsx)
- [TopBar.tsx](file://src/components/TopBar.tsx)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx)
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
This document describes the CSS architecture and design token system used in the NUEXA Financial Dashboard. It explains how custom properties define a cohesive dark theme, how tokens are organized and named, and how they are applied consistently across components and pages. It also covers responsive design patterns, token usage in components, and guidelines for extending the design system.

## Project Structure
The design system is primarily defined in a single global stylesheet and consumed by React components and pages. The key files are:
- Global design tokens and base styles: [index.css](file://src/index.css)
- Additional base styles and animations: [App.css](file://src/App.css)
- Components that apply design tokens: [Sidebar.tsx](file://src/components/Sidebar.tsx), [TopBar.tsx](file://src/components/TopBar.tsx), [Icon.tsx](file://src/components/Icon.tsx)
- Pages that compose cards, grids, and charts using design tokens: [DashboardPage.tsx](file://src/pages/DashboardPage.tsx), [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx)

```mermaid
graph TB
A["Global Styles<br/>src/index.css"] --> B["Components<br/>Sidebar.tsx"]
A --> C["Components<br/>TopBar.tsx"]
A --> D["Pages<br/>DashboardPage.tsx"]
A --> E["Pages<br/>TransactionsPage.tsx"]
F["Base Animations & Utilities<br/>src/App.css"] --> A
G["Icons<br/>Icon.tsx"] --> B
G --> C
```

**Diagram sources**
- [index.css](file://src/index.css#L1-L745)
- [App.css](file://src/App.css#L1-L43)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [Icon.tsx](file://src/components/Icon.tsx#L1-L209)

**Section sources**
- [index.css](file://src/index.css#L1-L745)
- [App.css](file://src/App.css#L1-L43)

## Core Components
The design token system centers around a single :root scope that defines:
- Color tokens for backgrounds, panels, strokes, and text
- Semantic color tokens for status indicators
- Shadow tokens for depth
- Dimension tokens for layout sizing
- Typography and body defaults

Key token categories and examples:
- Background and panel tokens: --bg0, --bg1, --panel0, --panel1, --panel2
- Stroke and text tokens: --stroke0, --stroke1, --text0, --text1, --text2
- Semantic status tokens: --good, --bad, --warn
- Shadow tokens: --shadowA, --shadowB, --shadowC
- Dimension tokens: --sidebarMin, --sidebarMax, --contentMax

These tokens are consumed directly by CSS selectors and indirectly via component class names and inline styles.

**Section sources**
- [index.css](file://src/index.css#L1-L37)

## Architecture Overview
The design system follows a flat, global token architecture:
- :root defines all tokens
- Base selectors (html, body, #root) consume tokens for global layout and color
- Component classes (e.g., .card, .pillBtn, .navItem) consume tokens for consistent theming
- Pages assemble components and grids that rely on tokens for spacing, colors, and shadows
- Responsive breakpoints adjust layout tokens and grid behavior

```mermaid
graph TB
Root[":root<br/>Defines all tokens"] --> Body["body<br/>Background, color, typography"]
Root --> AppRoot["#root<br/>Layout container"]
Root --> Card[".card<br/>Background, border, shadow"]
Root --> PillBtn[".pillBtn<br/>Border, background, shadow"]
Root --> NavItem[".navItem<br/>Color, hover effects"]
Root --> Text[".muted, .topBarTitle<br/>Text tokens"]
Root --> Shadows["Box-shadows via --shadowA/B/C"]
Root --> Layout["Grid tokens<br/>--sidebarMin/--sidebarMax/--contentMax"]
Media["@media (max-width: 980px)<br/>Responsive adjustments"] --> Layout
```

**Diagram sources**
- [index.css](file://src/index.css#L1-L37)
- [index.css](file://src/index.css#L63-L83)
- [index.css](file://src/index.css#L247-L252)
- [index.css](file://src/index.css#L230-L245)
- [index.css](file://src/index.css#L120-L144)
- [index.css](file://src/index.css#L258-L260)
- [index.css](file://src/index.css#L700-L744)

## Detailed Component Analysis

### Color Token System
The color palette is built around a dark theme:
- Backgrounds: --bg0 and --bg1 create layered gradients for depth
- Panels: --panel0, --panel1, --panel2 provide subtle translucency for surface layers
- Strokes: --stroke0 and --stroke1 define borders and separators
- Text: --text0 (primary), --text1 (secondary), --text2 (muted) for readability hierarchy
- Status: --good, --bad, --warn for semantic indicators

Usage examples:
- Background gradients and text color are set on :root
- Component classes apply --text*, --stroke*, and --panel* tokens
- Semantic classes (.delta--pos, .delta--neg, .status--ok, etc.) combine tokens with fixed colors for status badges

**Section sources**
- [index.css](file://src/index.css#L1-L37)
- [index.css](file://src/index.css#L247-L252)
- [index.css](file://src/index.css#L306-L314)
- [index.css](file://src/index.css#L669-L682)

### Shadow Token System
Shadows are defined as reusable values:
- --shadowA: heavy depth for main containers
- --shadowB: medium depth for cards and panels
- --shadowC: soft inner highlight for surfaces

Components apply these tokens to achieve consistent depth:
- .appFrame uses --shadowA for the main app container
- .card uses --shadowB and --shadowC for layered depth
- Interactive elements (.pillBtn, .spenderFloat) use --shadowC for subtle highlights

**Section sources**
- [index.css](file://src/index.css#L17-L19)
- [index.css](file://src/index.css#L79-L81)
- [index.css](file://src/index.css#L249-L251)
- [index.css](file://src/index.css#L426-L428)

### Dimension Token System
Dimension tokens control layout sizing:
- --sidebarMin and --sidebarMax constrain sidebar width with clamp
- --contentMax limits content width for readability

Responsive behavior:
- Grid columns adapt using clamp(var(--sidebarMin), 18vw, var(--sidebarMax))
- Content area width constrained by min(var(--contentMax), 100%)

**Section sources**
- [index.css](file://src/index.css#L21-L23)
- [index.css](file://src/index.css#L76-L78)
- [index.css](file://src/index.css#L202-L205)

### Token Usage in Components and Pages
- Sidebar navigation applies --text* and --stroke* tokens for item colors and borders
- Top bar uses --text1 for titles and inline style for secondary text
- Dashboard cards use --text*, --stroke*, and --shadow* tokens for consistent theming
- Transactions page uses --text2 for muted labels and status classes with semantic colors

Examples of token consumption:
- .navItem color and hover effects use --text2 and --text1
- .card background, border, and shadow use --panel*, --stroke0, --shadowB/C
- .muted class uses --text2
- Status badges (.status--ok, .status--bad, .status--warn) combine --text* with semantic tokens

**Section sources**
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [TopBar.tsx](file://src/components/TopBar.tsx#L16-L33)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L476-L505)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L12-L16)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L132-L155)

### Responsive Design Patterns
The design system uses a single breakpoint to adapt layouts:
- @media (max-width: 980px) switches grid templates to single-column, hides labels, and adjusts padding
- Sidebar collapses to minimal width, and content areas stack vertically

Responsive tokens:
- Grid columns switch from multi-column to single-column layouts
- Content width remains constrained by --contentMax

**Section sources**
- [index.css](file://src/index.css#L700-L744)

### Dark Theme Implementation
The dark theme is implemented entirely through tokens:
- :root sets --bg0 and --bg1 for layered backgrounds
- Panel and stroke tokens provide translucent overlays for depth
- Text tokens define contrast hierarchy
- Semantic tokens provide consistent status colors

There is no separate dark-theme media query; the entire theme is defined in :root.

**Section sources**
- [index.css](file://src/index.css#L1-L37)
- [index.css](file://src/index.css#L70-L91)
- [index.css](file://src/index.css#L178-L191)

### Token Naming Conventions and Hierarchy
Naming conventions:
- Background and panel tokens: --bg*, --panel*
- Stroke and text tokens: --stroke*, --text*
- Semantic tokens: --good, --bad, --warn
- Shadow tokens: --shadowA, --shadowB, --shadowC
- Dimension tokens: --sidebarMin, --sidebarMax, --contentMax

Hierarchy:
- Base tokens (colors, shadows, dimensions) underlie all components
- Component classes consume base tokens to maintain consistency
- Semantic classes augment with fixed colors for status indicators

**Section sources**
- [index.css](file://src/index.css#L1-L37)

### Examples of Token Usage
- Global color and background: :root sets color and gradient using --text0 and --bg0/--bg1
- Component color: .navItem uses --text2 for default color and --text1 for hover
- Status color: .delta--pos uses --good; .delta--neg uses --bad
- Shadow depth: .card uses --shadowB and --shadowC
- Layout sizing: .appFrame uses --sidebarMin/--sidebarMax; .appContentInner uses --contentMax

**Section sources**
- [index.css](file://src/index.css#L28-L31)
- [index.css](file://src/index.css#L120-L144)
- [index.css](file://src/index.css#L306-L314)
- [index.css](file://src/index.css#L249-L251)
- [index.css](file://src/index.css#L76-L81)
- [index.css](file://src/index.css#L202-L205)

## Dependency Analysis
The design system exhibits low coupling and high cohesion:
- All tokens are centralized in :root
- Components depend on class names and tokens, not on each other
- Pages compose components and grids that share the same token foundation
- Icons use currentColor so they inherit text color automatically

```mermaid
graph LR
Tokens[":root tokens"] --> Base["Base selectors<br/>body, #root"]
Tokens --> Components["Components<br/>.card, .pillBtn, .navItem"]
Tokens --> Pages["Pages<br/>Dashboard, Transactions"]
Icons["Icon component"] --> Components
Icons --> Pages
```

**Diagram sources**
- [index.css](file://src/index.css#L1-L37)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [TopBar.tsx](file://src/components/TopBar.tsx#L16-L33)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L476-L505)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L12-L16)
- [Icon.tsx](file://src/components/Icon.tsx#L23-L32)

**Section sources**
- [index.css](file://src/index.css#L1-L37)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [TransactionsPage.tsx](file://src/pages/TransactionsPage.tsx#L1-L167)
- [Icon.tsx](file://src/components/Icon.tsx#L1-L209)

## Performance Considerations
- Centralized tokens reduce duplication and CSS size
- Using clamp and min/max in grid templates improves responsiveness without extra rules
- Translucent panels and strokes leverage modern compositing; ensure GPU acceleration is available
- Minimizing inline styles (except for small overrides) keeps styles predictable and efficient

## Troubleshooting Guide
Common issues and resolutions:
- Mismatched text color on interactive elements: ensure hover states use --text0 and --stroke1
- Inconsistent shadows: verify .card uses --shadowB and --shadowC
- Status badges not visible: confirm semantic classes (.status--ok, .status--bad) are applied
- Layout breaks on small screens: check @media (max-width: 980px) adjustments and ensure --contentMax is respected

**Section sources**
- [index.css](file://src/index.css#L242-L245)
- [index.css](file://src/index.css#L249-L251)
- [index.css](file://src/index.css#L669-L682)
- [index.css](file://src/index.css#L700-L744)

## Conclusion
The NUEXA Financial Dashboard employs a clean, centralized design token system that enables consistent theming across components and pages. Tokens are organized by function (color, shadow, dimension) and consumed broadly to ensure visual coherence. The dark theme is fully realized through tokens with no media-query-based overrides. Extending the system involves adding new tokens in :root and consuming them in component classes, following existing naming conventions and hierarchy.