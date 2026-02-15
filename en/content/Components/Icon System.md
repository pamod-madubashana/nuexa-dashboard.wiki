# Icon System

<cite>
**Referenced Files in This Document**
- [Icon.tsx](file://src/components/Icon.tsx)
- [Sidebar.tsx](file://src/components/Sidebar.tsx)
- [TopBar.tsx](file://src/components/TopBar.tsx)
- [App.tsx](file://src/App.tsx)
- [types.ts](file://src/types.ts)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx)
- [index.css](file://src/index.css)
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
This document describes the Icon component system and the SVG icon library used throughout the application. It explains the props interface, the 12 available icon variants, how icons are rendered as SVGs, and how they integrate into the UI design system. It also covers the component’s role in maintaining visual consistency and accessibility, along with usage examples and best practices. Finally, it documents the relationship between the Icon component and the Sidebar’s icon mapping system.

## Project Structure
The icon system is centered around a single Icon component that renders SVGs for a fixed set of named icons. The Sidebar and TopBar components consume the Icon component to present consistent navigation and action icons. Styles are defined in a global CSS file that establishes the design tokens and layout for the app.

```mermaid
graph TB
subgraph "Components"
Icon["Icon.tsx"]
Sidebar["Sidebar.tsx"]
TopBar["TopBar.tsx"]
end
subgraph "Pages"
HistoryPage["HistoryPage.tsx"]
end
subgraph "App Shell"
App["App.tsx"]
Types["types.ts"]
end
subgraph "Styles"
CSS["index.css"]
end
App --> Sidebar
App --> TopBar
Sidebar --> Icon
TopBar --> Icon
HistoryPage --> Icon
Icon --> CSS
Sidebar --> Types
```

**Diagram sources**
- [Icon.tsx](file://src/components/Icon.tsx#L1-L209)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [App.tsx](file://src/App.tsx#L1-L48)
- [types.ts](file://src/types.ts#L1-L24)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [index.css](file://src/index.css#L1-L745)

**Section sources**
- [Icon.tsx](file://src/components/Icon.tsx#L1-L209)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [App.tsx](file://src/App.tsx#L1-L48)
- [types.ts](file://src/types.ts#L1-L24)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [index.css](file://src/index.css#L1-L745)

## Core Components
- Icon component: Renders a named SVG icon with configurable size and accessibility attributes.
- Sidebar: Uses the Icon component to render navigation icons mapped from NavItem ids.
- TopBar: Uses the Icon component for filter and dropdown actions.
- HistoryPage: Uses the Icon component for inline editing actions.

Key props:
- name: Selects the icon variant.
- size: Numeric size in pixels with a default.
- className: Optional CSS class for styling.
- style: Inline styles.
- title: Optional accessible label for the icon.

Rendering approach:
- Each icon is a hand-crafted SVG with a consistent viewBox and currentColor-based strokes/fills.
- Accessibility: Icons are marked appropriately with aria-hidden when decorative and include a title element when provided.

**Section sources**
- [Icon.tsx](file://src/components/Icon.tsx#L15-L21)
- [Icon.tsx](file://src/components/Icon.tsx#L23-L32)
- [Icon.tsx](file://src/components/Icon.tsx#L34-L207)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L10-L16)
- [TopBar.tsx](file://src/components/TopBar.tsx#L22-L29)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L44-L46)

## Architecture Overview
The Icon component acts as a centralized renderer for all icons. The Sidebar maintains a mapping from NavItem ids to icon names, ensuring consistent iconography across navigation. The TopBar and page components use the Icon component for contextual actions.

```mermaid
sequenceDiagram
participant App as "App.tsx"
participant Sidebar as "Sidebar.tsx"
participant Icon as "Icon.tsx"
participant TopBar as "TopBar.tsx"
participant HistoryPage as "HistoryPage.tsx"
App->>Sidebar : items, active, onChange
Sidebar->>Icon : name=iconById[id], size=18
App->>TopBar : active
TopBar->>Icon : name="filter"/"chevDown", size=16
HistoryPage->>Icon : name="pencil", size=16
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L24-L42)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [Icon.tsx](file://src/components/Icon.tsx#L23-L207)
- [TopBar.tsx](file://src/components/TopBar.tsx#L16-L33)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L15-L79)

## Detailed Component Analysis

### Icon Component
The Icon component defines a closed set of icon names and renders the appropriate SVG based on a switch statement. It accepts a size parameter with a default and forwards className/style. It sets a consistent viewBox and uses currentColor for strokes/fills, enabling easy theming.

- Props interface:
  - name: Literal union of available icon names.
  - size: Number with default value.
  - className: Optional string.
  - style: Optional CSSProperties.
  - title: Optional string for accessible labeling.

- Rendering behavior:
  - Applies a common set of attributes to each SVG.
  - Uses aria-hidden when title is absent; includes a title element when provided.
  - Each icon variant is tailored for clarity and visual balance at small sizes.

- Accessibility:
  - Decorative icons use aria-hidden when title is not provided.
  - Action icons can include a title for assistive technologies.

- Design system integration:
  - Uses currentColor so icons inherit text color automatically.
  - Consistent viewBox ensures crisp rendering at various sizes.

```mermaid
flowchart TD
Start(["Icon(name, size, className, style, title)"]) --> Compute["Compute common SVG attributes<br/>width/height/viewBox/fill"]
Compute --> Switch{"Switch on name"}
Switch --> Spark["Render spark icon"]
Switch --> Grid["Render grid icon"]
Switch --> Revenue["Render revenue icon"]
Switch --> History["Render history icon"]
Switch --> Profits["Render profits icon"]
Switch --> Transactions["Render transactions icon"]
Switch --> Logout["Render logout icon"]
Switch --> Filter["Render filter icon"]
Switch --> ChevDown["Render chevDown icon"]
Switch --> Pencil["Render pencil icon"]
Spark --> End(["Return SVG"])
Grid --> End
Revenue --> End
History --> End
Profits --> End
Transactions --> End
Logout --> End
Filter --> End
ChevDown --> End
Pencil --> End
```

**Diagram sources**
- [Icon.tsx](file://src/components/Icon.tsx#L23-L207)

**Section sources**
- [Icon.tsx](file://src/components/Icon.tsx#L3-L21)
- [Icon.tsx](file://src/components/Icon.tsx#L23-L32)
- [Icon.tsx](file://src/components/Icon.tsx#L34-L207)

### Sidebar Icon Mapping
The Sidebar component defines a mapping from NavItem ids to icon names. This centralizes icon selection for navigation items and ensures consistency across the app.

- Mapping table:
  - dashboard -> grid
  - revenue -> revenue
  - history -> history
  - profits -> profits
  - transactions -> transactions

- Usage:
  - The Sidebar renders an Icon for each nav item using the mapped name and a consistent size.

```mermaid
classDiagram
class Sidebar {
+items : NavItem[]
+active : NavItemId
+onChange(id)
}
class Icon {
+name : IconName
+size : number
+className : string
+style : CSSProperties
+title : string
}
class Types {
+NavItem
+NavItemId
}
Sidebar --> Icon : "renders"
Sidebar --> Types : "uses"
```

**Diagram sources**
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L10-L16)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L31-L46)
- [Icon.tsx](file://src/components/Icon.tsx#L15-L21)
- [types.ts](file://src/types.ts#L1-L6)

**Section sources**
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L10-L16)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L31-L46)
- [types.ts](file://src/types.ts#L1-L6)

### TopBar Actions
The TopBar component uses the Icon component for filter and sort actions. These icons are placed inside pill-shaped buttons and sized consistently.

- Usage patterns:
  - Filter button: Icon name "filter", size 16.
  - Sort button: Icon name "chevDown", size 16.

**Section sources**
- [TopBar.tsx](file://src/components/TopBar.tsx#L22-L29)

### HistoryPage Inline Edit
The HistoryPage component uses the Icon component for inline edit actions within a table row.

- Usage pattern:
  - Button with class "iconBtn" containing Icon name "pencil", size 16.

**Section sources**
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L44-L46)

## Dependency Analysis
- Icon component is used by Sidebar, TopBar, and HistoryPage.
- Sidebar depends on the NavItem id-to-icon mapping.
- The design system relies on CSS variables and class names to style containers and buttons that host icons.

```mermaid
graph LR
Icon["Icon.tsx"] --> Sidebar["Sidebar.tsx"]
Icon --> TopBar["TopBar.tsx"]
Icon --> HistoryPage["HistoryPage.tsx"]
Sidebar --> Types["types.ts"]
Sidebar --> CSS["index.css"]
TopBar --> CSS
HistoryPage --> CSS
```

**Diagram sources**
- [Icon.tsx](file://src/components/Icon.tsx#L1-L209)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [types.ts](file://src/types.ts#L1-L24)
- [index.css](file://src/index.css#L1-L745)

**Section sources**
- [Icon.tsx](file://src/components/Icon.tsx#L1-L209)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L1-L79)
- [types.ts](file://src/types.ts#L1-L24)
- [index.css](file://src/index.css#L1-L745)

## Performance Considerations
- SVG rendering: Icons are lightweight inline SVGs, avoiding external asset requests and enabling efficient reuse.
- Size defaults: Using a default size reduces prop passing overhead and keeps components predictable.
- Theming via currentColor: Reduces the need for dynamic style recomputation and enables smooth theme switching.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Icon not visible:
  - Ensure the size prop is sufficient for visibility; default is 18.
  - Verify the container does not clip the icon.
- Incorrect color:
  - Icons use currentColor; confirm the parent element has a color set.
- Accessibility issues:
  - For icon-only buttons, provide an aria-label on the button.
  - For decorative icons, use aria-hidden on the Icon element when no title is provided.

**Section sources**
- [Icon.tsx](file://src/components/Icon.tsx#L23-L32)
- [Icon.tsx](file://src/components/Icon.tsx#L37-L38)
- [index.css](file://src/index.css#L684-L698)

## Conclusion
The Icon component provides a consistent, accessible, and scalable way to render SVG icons across the application. Its integration with the Sidebar’s mapping system ensures uniform navigation icons, while its usage in TopBar and page components maintains a cohesive design language. By leveraging currentColor and a shared props interface, the system balances flexibility with simplicity.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Available Icon Variants and Usage Contexts
- spark: Branding icon used in the sidebar brand area.
- grid: Navigation icon for dashboard.
- revenue: Navigation icon for revenue.
- history: Navigation icon for history.
- profits: Navigation icon for profits.
- transactions: Navigation icon for transactions.
- logout: Footer action icon.
- filter: TopBar action icon.
- chevDown: TopBar action icon for dropdowns.
- pencil: Inline action icon for editing.

These variants are selected by name and sized appropriately for their contexts.

**Section sources**
- [Icon.tsx](file://src/components/Icon.tsx#L3-L13)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L24-L24)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L41-L41)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L51-L51)
- [TopBar.tsx](file://src/components/TopBar.tsx#L22-L29)
- [HistoryPage.tsx](file://src/pages/HistoryPage.tsx#L44-L46)

### Best Practices for Icon Usage
- Choose the smallest size that preserves clarity.
- Use currentColor to inherit theme-aware colors.
- Provide accessible labels for interactive icons; mark decorative icons as aria-hidden.
- Keep icon sizing consistent within a component family (e.g., 16 for small actions, 18 for navigation).
- Prefer the Icon component over ad-hoc SVGs to maintain consistency.

**Section sources**
- [Icon.tsx](file://src/components/Icon.tsx#L23-L32)
- [Icon.tsx](file://src/components/Icon.tsx#L37-L38)
- [index.css](file://src/index.css#L146-L156)
- [index.css](file://src/index.css#L230-L245)
- [index.css](file://src/index.css#L684-L698)