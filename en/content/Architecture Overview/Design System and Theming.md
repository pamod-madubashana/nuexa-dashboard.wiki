# Design System and Theming

<cite>
**Referenced Files in This Document**
- [index.css](file://src/index.css)
- [App.css](file://src/App.css)
- [main.tsx](file://src/main.tsx)
- [App.tsx](file://src/App.tsx)
- [Sidebar.tsx](file://src/components/Sidebar.tsx)
- [TopBar.tsx](file://src/components/TopBar.tsx)
- [Icon.tsx](file://src/components/Icon.tsx)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx)
- [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx)
- [types.ts](file://src/types.ts)
- [index.html](file://index.html)
- [vite.config.ts](file://vite.config.ts)
- [package.json](file://package.json)
- [README.md](file://README.md)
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
This document explains the NUEXA design system and theming architecture implemented in the project. It focuses on the CSS custom properties system enabling consistent theming across components, the dark theme implementation, color palette usage, responsive design patterns, utility-first styling, gradient backgrounds, typography hierarchy, spacing tokens, and guidelines for extending the design system while maintaining consistency.

## Project Structure
The design system is primarily defined in a single stylesheet that sets global CSS custom properties and component-level utility classes. React components apply these classes to achieve consistent visuals and behavior. The build pipeline integrates the stylesheet and fonts via the HTML head and Vite plugin.

```mermaid
graph TB
A["index.html<br/>Font loading"] --> B["main.tsx<br/>Entry point"]
B --> C["App.tsx<br/>App shell"]
C --> D["Sidebar.tsx<br/>Navigation"]
C --> E["TopBar.tsx<br/>Header actions"]
C --> F["DashboardPage.tsx<br/>Content"]
F --> G["RevenueBreakdownCard.tsx<br/>Custom component"]
B --> H["index.css<br/>Global design tokens + utilities"]
H --> I["App.css<br/>Demo styles (unused in app)"]
```

**Diagram sources**
- [index.html](file://index.html#L1-L20)
- [main.tsx](file://src/main.tsx#L1-L11)
- [App.tsx](file://src/App.tsx#L1-L48)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx#L1-L334)
- [index.css](file://src/index.css#L1-L745)
- [App.css](file://src/App.css#L1-L43)

**Section sources**
- [index.html](file://index.html#L1-L20)
- [main.tsx](file://src/main.tsx#L1-L11)
- [App.tsx](file://src/App.tsx#L1-L48)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx#L1-L334)
- [index.css](file://src/index.css#L1-L745)
- [App.css](file://src/App.css#L1-L43)

## Core Components
- Global design tokens: Defined in :root as CSS custom properties for colors, shadows, strokes, gradients, and layout tokens.
- Utility-first classes: Component classes (for example, .card, .pillBtn, .delta) encapsulate consistent spacing, borders, backgrounds, and shadows.
- Dark theme: Achieved by setting background gradients and color tokens appropriate for dark contexts.
- Typography: Font family and metrics are centralized in :root; components consume text color tokens.
- Responsive patterns: Media queries adjust layout and visibility for smaller screens.

Key implementation references:
- Global tokens and base styles: [index.css](file://src/index.css#L1-L745)
- Utility classes and component styles: [index.css](file://src/index.css#L70-L745)
- Example component usage: [App.tsx](file://src/App.tsx#L26-L46), [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57), [TopBar.tsx](file://src/components/TopBar.tsx#L16-L33)

**Section sources**
- [index.css](file://src/index.css#L1-L745)
- [App.tsx](file://src/App.tsx#L26-L46)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [TopBar.tsx](file://src/components/TopBar.tsx#L16-L33)

## Architecture Overview
The theming architecture centers on CSS custom properties declared in :root. Components rely on these tokens for colors, strokes, shadows, and backgrounds. Utility classes provide reusable, atomic styling. The dark theme emerges from carefully chosen token values and layered gradients.

```mermaid
graph TB
subgraph "Theme Tokens (:root)"
T1["Colors (--bg*, --text*, --panel*)"]
T2["Status colors (--good, --bad, --warn)"]
T3["Shadows (--shadowA, --shadowB, --shadowC)"]
T4["Layout tokens (--sidebarMin, --sidebarMax, --contentMax)"]
T5["Typography tokens (font-family, line-height, weight)"]
end
subgraph "Utilities"
U1[".card, .pillBtn, .delta, .status, ..."]
end
subgraph "Components"
C1["App.tsx"]
C2["Sidebar.tsx"]
C3["TopBar.tsx"]
C4["DashboardPage.tsx"]
C5["RevenueBreakdownCard.tsx"]
end
T1 --> U1
T2 --> U1
T3 --> U1
T4 --> U1
T5 --> U1
U1 --> C1
U1 --> C2
U1 --> C3
U1 --> C4
U1 --> C5
```

**Diagram sources**
- [index.css](file://src/index.css#L1-L745)
- [App.tsx](file://src/App.tsx#L26-L46)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [TopBar.tsx](file://src/components/TopBar.tsx#L16-L33)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L454-L614)
- [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx#L229-L289)

## Detailed Component Analysis

### Theming Tokens and Dark Theme
- Color palette tokens: Backgrounds, panels, strokes, and text tokens are defined with alpha variants to support layered glass-morphism effects.
- Status tokens: Semantic colors for positive, negative, and warning states.
- Shadows: Multiple shadow tokens compose depth and elevation.
- Layout tokens: Sidebar min/max widths and content max width enable flexible layouts.
- Dark theme: The combination of dark backgrounds and light text tokens creates a cohesive dark appearance.

Implementation references:
- Token definitions: [index.css](file://src/index.css#L1-L37)
- Status tokens usage: [index.css](file://src/index.css#L306-L314), [index.css](file://src/index.css#L669-L682)

**Section sources**
- [index.css](file://src/index.css#L1-L37)
- [index.css](file://src/index.css#L306-L314)
- [index.css](file://src/index.css#L669-L682)

### Utility-First Styling and Component Classes
- Component classes encapsulate consistent spacing, borders, backgrounds, and shadows. Examples include .card, .pillBtn, .delta, .status, .sidebar, .topBar, and grid-based containers.
- These classes leverage tokens for color, stroke, and shadow values, ensuring uniformity across components.

Implementation references:
- Card and panel utilities: [index.css](file://src/index.css#L247-L256)
- Pill button: [index.css](file://src/index.css#L230-L245)
- Delta chips: [index.css](file://src/index.css#L298-L314)
- Status chips: [index.css](file://src/index.css#L661-L682)
- Sidebar and top bar: [index.css](file://src/index.css#L85-L191), [index.css](file://src/index.css#L212-L228)

**Section sources**
- [index.css](file://src/index.css#L230-L245)
- [index.css](file://src/index.css#L247-L256)
- [index.css](file://src/index.css#L298-L314)
- [index.css](file://src/index.css#L661-L682)
- [index.css](file://src/index.css#L85-L191)
- [index.css](file://src/index.css#L212-L228)

### Gradient Background System
- Root-level background combines radial and linear gradients using dark tokens for a subtle, layered backdrop.
- Component backgrounds use gradient overlays to simulate elevated surfaces and depth.
- Revenue breakdown card demonstrates internal gradients and filters for visual polish.

Implementation references:
- Root background: [index.css](file://src/index.css#L29-L31)
- Component background gradients: [index.css](file://src/index.css#L79), [index.css](file://src/index.css#L248-L251), [index.css](file://src/index.css#L424-L427)
- Revenue card gradients: [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx#L259-L271), [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx#L123-L135)

**Section sources**
- [index.css](file://src/index.css#L29-L31)
- [index.css](file://src/index.css#L79)
- [index.css](file://src/index.css#L248-L251)
- [index.css](file://src/index.css#L424-L427)
- [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx#L259-L271)
- [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx#L123-L135)

### Typography Hierarchy and Text Tokens
- Typography tokens are centralized in :root, including font family, line height, and font weight.
- Components consume text color tokens for consistent readability and contrast.
- Example usage: top bar title and labels, KPI values, and delta chips.

Implementation references:
- Typography tokens: [index.css](file://src/index.css#L25-L28)
- Text color usage: [index.css](file://src/index.css#L219-L223), [index.css](file://src/index.css#L292-L296), [index.css](file://src/index.css#L306-L308)

**Section sources**
- [index.css](file://src/index.css#L25-L28)
- [index.css](file://src/index.css#L219-L223)
- [index.css](file://src/index.css#L292-L296)
- [index.css](file://src/index.css#L306-L308)

### Spacing Tokens and Grid Patterns
- Layout tokens define sidebar sizing and content width constraints.
- Grid utilities provide responsive, atomic layouts for cards, lists, and charts.
- Example spacing tokens: [index.css](file://src/index.css#L21-L23)

Implementation references:
- Layout tokens: [index.css](file://src/index.css#L21-L23)
- Grid utilities: [index.css](file://src/index.css#L268-L273), [index.css](file://src/index.css#L316-L320), [index.css](file://src/index.css#L322-L327), [index.css](file://src/index.css#L464-L469), [index.css](file://src/index.css#L583-L588)

**Section sources**
- [index.css](file://src/index.css#L21-L23)
- [index.css](file://src/index.css#L268-L273)
- [index.css](file://src/index.css#L316-L320)
- [index.css](file://src/index.css#L322-L327)
- [index.css](file://src/index.css#L464-L469)
- [index.css](file://src/index.css#L583-L588)

### Responsive Design Patterns
- Media queries adapt layout and visibility for smaller screens, adjusting grid templates and hiding labels.
- Example responsive rules: [index.css](file://src/index.css#L700-L744)

Implementation references:
- Responsive adjustments: [index.css](file://src/index.css#L700-L744)

**Section sources**
- [index.css](file://src/index.css#L700-L744)

### Component-Level Theming Examples
- App shell: Uses .appBg, .appFrame, .sidebar, .appMain, and .appContent classes.
- Sidebar: Uses .sidebar, .navItem, .navItem--active, .logout, and brand classes.
- TopBar: Uses .topBar, .topBarTitle, and .pillBtn.
- Dashboard: Uses .card, .kpiRow, .delta, .txLayout, .txRow, .spenderFloat, and chart containers.

Implementation references:
- App shell: [App.tsx](file://src/App.tsx#L26-L46)
- Sidebar: [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- TopBar: [TopBar.tsx](file://src/components/TopBar.tsx#L16-L33)
- Dashboard: [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L476-L611)

**Section sources**
- [App.tsx](file://src/App.tsx#L26-L46)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [TopBar.tsx](file://src/components/TopBar.tsx#L16-L33)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L476-L611)

### Icon System and Theming Consistency
- Icons are vector-based and use currentColor to inherit text color automatically.
- This ensures icons remain visually consistent with surrounding text and tokens.

Implementation references:
- Icon component: [Icon.tsx](file://src/components/Icon.tsx#L23-L208)

**Section sources**
- [Icon.tsx](file://src/components/Icon.tsx#L23-L208)

## Dependency Analysis
The design system depends on:
- Global tokens in :root consumed by utility classes.
- Utility classes applied by components.
- Fonts loaded via HTML head.
- Build pipeline integrating styles and assets.

```mermaid
graph LR
HTML["index.html<br/>Font links"] --> MAIN["main.tsx"]
MAIN --> APP["App.tsx"]
APP --> SIDEBAR["Sidebar.tsx"]
APP --> TOPBAR["TopBar.tsx"]
APP --> DASHBOARD["DashboardPage.tsx"]
DASHBOARD --> RBC["RevenueBreakdownCard.tsx"]
MAIN --> STYLES["index.css"]
STYLES --> UTILS[".card, .pillBtn, .delta, ..."]
UTILS --> COMPONENTS["App/Sidebar/TopBar/Dashboard/RBC"]
```

**Diagram sources**
- [index.html](file://index.html#L1-L20)
- [main.tsx](file://src/main.tsx#L1-L11)
- [App.tsx](file://src/App.tsx#L1-L48)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx#L1-L334)
- [index.css](file://src/index.css#L1-L745)

**Section sources**
- [index.html](file://index.html#L1-L20)
- [main.tsx](file://src/main.tsx#L1-L11)
- [App.tsx](file://src/App.tsx#L1-L48)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [RevenueBreakdownCard.tsx](file://src/RevenueBreakdownCard.tsx#L1-L334)
- [index.css](file://src/index.css#L1-L745)

## Performance Considerations
- CSS custom properties reduce duplication and enable efficient theme switching.
- Utility-first classes minimize CSS bloat by reusing shared styles.
- Gradients and filters are used selectively; consider performance budgets for complex SVG effects.
- Keep media queries scoped and avoid excessive repaints during hover/focus interactions.

## Troubleshooting Guide
- Colors appear incorrect: Verify token values in :root and ensure components use var(--text*) and var(--bg*) consistently.
- Icons not visible: Confirm currentColor inheritance and that icons are rendered with proper viewBox and fill attributes.
- Layout shifts on small screens: Review responsive grid rules and ensure hidden elements are handled gracefully.
- Fonts not loading: Confirm font preconnect and stylesheet inclusion in the HTML head.

**Section sources**
- [index.css](file://src/index.css#L1-L37)
- [Icon.tsx](file://src/components/Icon.tsx#L23-L208)
- [index.html](file://index.html#L7-L12)

## Conclusion
NUEXA’s design system leverages CSS custom properties for a unified, maintainable theming model. The dark theme is achieved through tokenized colors, layered gradients, and consistent utility classes. The utility-first approach and responsive patterns ensure scalable component development. Following the guidelines below will help maintain consistency as the system evolves.

## Appendices

### Guidelines for Extending the Design System
- Add new tokens in :root for colors, shadows, and layout constraints.
- Create new utility classes in index.css that consume existing tokens.
- Prefer semantic class names (for example, .status--ok) to communicate intent.
- Use currentColor for icons and ensure they inherit text color.
- Apply grid utilities for responsive layouts; avoid ad-hoc media queries inside components.
- Reuse gradient and shadow tokens to maintain visual coherence.
- Document new tokens and classes in index.css comments for discoverability.

**Section sources**
- [index.css](file://src/index.css#L1-L745)

### Example: Theming Flow for a New Component
```mermaid
sequenceDiagram
participant Dev as "Developer"
participant Tokens as " : root tokens"
participant Utils as "Utility classes"
participant Comp as "New Component"
Dev->>Tokens : Define new token if needed
Dev->>Utils : Add utility class consuming tokens
Dev->>Comp : Apply utility classes in JSX
Comp-->>Dev : Consistent theme across app
```

**Diagram sources**
- [index.css](file://src/index.css#L1-L745)
- [App.tsx](file://src/App.tsx#L26-L46)