# Component APIs

<cite>
**Referenced Files in This Document**
- [Sidebar.tsx](file://src/components/Sidebar.tsx)
- [Icon.tsx](file://src/components/Icon.tsx)
- [TopBar.tsx](file://src/components/TopBar.tsx)
- [types.ts](file://src/types.ts)
- [App.tsx](file://src/App.tsx)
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

## Introduction
This document provides detailed API documentation for the NUEXA Financial Dashboard UI components: Sidebar, Icon, and TopBar. It covers component props, default values, event handler signatures, styling class names, usage examples, component composition patterns, accessibility attributes, and responsive behavior. The goal is to enable developers to integrate and customize these components effectively while maintaining consistent UX and accessibility.

## Project Structure
The components are located under src/components and are integrated into the main application layout in App.tsx. Navigation items and identifiers are defined in types.ts. Styles are centralized in index.css with responsive breakpoints.

```mermaid
graph TB
App["App.tsx<br/>Application shell"] --> Sidebar["Sidebar.tsx<br/>Navigation sidebar"]
App --> TopBar["TopBar.tsx<br/>Top bar header"]
Sidebar --> Icon["Icon.tsx<br/>SVG icon renderer"]
TopBar --> Icon
App --> Types["types.ts<br/>Type definitions"]
App --> Styles["index.css<br/>Global styles & responsive"]
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [Icon.tsx](file://src/components/Icon.tsx#L1-L209)
- [types.ts](file://src/types.ts#L1-L24)
- [index.css](file://src/index.css#L70-L246)

**Section sources**
- [App.tsx](file://src/App.tsx#L11-L47)
- [index.css](file://src/index.css#L70-L246)

## Core Components
This section documents the three primary UI components used in the dashboard.

### Sidebar
- Purpose: Provides navigation items, brand identity, and a logout action.
- Props:
  - items: NavItem[] — Array of navigation items with id and label.
  - active: NavItemId — Currently selected navigation item identifier.
  - onChange: (id: NavItemId) => void — Callback invoked when a navigation item is clicked.
- Default values: None; all props are required.
- Event handler signature: onChange(id: NavItemId) => void.
- Styling class names:
  - Container: sidebar
  - Brand area: sidebarTop, brand, brandMark, brandText
  - Navigation list: nav
  - Navigation item button: navItem (active variant: navItem--active)
  - Icon container: navIcon
  - Logout area: sidebarBottom, logout
- Accessibility:
  - Active item highlights with navItem--active.
  - Icons inside buttons use aria-hidden on decorative visuals; titles are supported via Icon title prop.
- Responsive behavior:
  - On narrow screens, labels and secondary text are hidden; icons remain visible for touch targets.

Usage example (integration):
- The App component constructs NavItem[] and manages active state, passing them to Sidebar and TopBar.

Common patterns:
- Use onChange to update active route and render corresponding page content.
- Map NavItemId to page components for content switching.

**Section sources**
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L4-L8)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [types.ts](file://src/types.ts#L1-L6)
- [App.tsx](file://src/App.tsx#L12-L22)
- [App.tsx](file://src/App.tsx#L24-L29)
- [index.css](file://src/index.css#L85-L181)
- [index.css](file://src/index.css#L700-L744)

### Icon
- Purpose: Renders SVG icons with consistent sizing and theming.
- Props:
  - name: IconName — One of the supported icon types.
  - size?: number — Icon size in pixels; defaults to 18.
  - className?: string — Additional CSS class names.
  - style?: CSSProperties — Inline styles.
  - title?: string — Accessible title text; when present, sets <title> and aria-hidden is removed from the SVG.
- Default values:
  - size: 18
  - className: undefined
  - style: undefined
  - title: undefined
- Event handler signatures: None; renders static SVG.
- Styling class names: None; uses className/style for customization.
- Available icon types:
  - spark, grid, revenue, history, profits, transactions, logout, filter, chevDown, pencil
- Accessibility:
  - Uses aria-hidden on the SVG unless title is provided.
  - title prop adds an accessible name for assistive technologies.

Usage example (integration):
- Sidebar uses Icon for brand mark and navigation item icons.
- TopBar uses Icon for filter and sort actions.

Common patterns:
- Pass size to match surrounding UI density.
- Provide title for meaningful context when icons are interactive or important.

**Section sources**
- [Icon.tsx](file://src/components/Icon.tsx#L15-L21)
- [Icon.tsx](file://src/components/Icon.tsx#L23-L32)
- [Icon.tsx](file://src/components/Icon.tsx#L34-L207)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L24-L41)
- [TopBar.tsx](file://src/components/TopBar.tsx#L22-L29)

### TopBar
- Purpose: Displays the current page title and action controls.
- Props:
  - active: NavItemId — Determines the displayed title based on the active navigation item.
- Default values: None; active is required.
- Event handler signatures: None; actions are rendered as buttons.
- Styling class names:
  - Container: topBar
  - Title: topBarTitle
  - Actions container: topBarActions
  - Action buttons: pillBtn
- Accessibility:
  - Filter button includes aria-label for screen readers.
  - Sort button includes an icon with aria-hidden semantics; the button itself communicates its purpose via text and aria-label.
- Responsive behavior:
  - Layout remains consistent across breakpoints; action buttons adapt to available space.

Usage example (integration):
- The App component passes active to TopBar to reflect the current page title.

Common patterns:
- Add additional action buttons as needed; ensure each has accessible labels.
- Keep titles aligned with NavItemId mapping for clarity.

**Section sources**
- [TopBar.tsx](file://src/components/TopBar.tsx#L4-L6)
- [TopBar.tsx](file://src/components/TopBar.tsx#L16-L32)
- [App.tsx](file://src/App.tsx#L24-L32)
- [index.css](file://src/index.css#L212-L246)

## Architecture Overview
The application composes Sidebar and TopBar within App.tsx. Sidebar manages navigation state and invokes onChange to update the active page. TopBar displays the current page title based on active. Icon is used across both components for consistent visual language.

```mermaid
sequenceDiagram
participant User as "User"
participant Sidebar as "Sidebar"
participant App as "App"
participant TopBar as "TopBar"
User->>Sidebar : Click navigation item
Sidebar->>App : onChange(activeId)
App->>App : Update state(activeId)
App->>TopBar : Re-render with active=activeId
App->>Sidebar : Re-render with active=activeId
Sidebar-->>User : Highlight active item
TopBar-->>User : Update title to match activeId
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L24-L32)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L34-L38)
- [TopBar.tsx](file://src/components/TopBar.tsx#L16-L19)

## Detailed Component Analysis

### Sidebar Component API
- Props:
  - items: NavItem[]
    - id: NavItemId
    - label: string
  - active: NavItemId
  - onChange: (id: NavItemId) => void
- Rendering logic:
  - Renders brand identity with Icon spark.
  - Renders nav items with icons mapped from NavItemId to Icon name.
  - Highlights active item with navItem--active.
  - Provides a logout button.
- Accessibility:
  - Active state uses class-based highlighting; ensure sufficient contrast.
  - Icons inside buttons are marked aria-hidden; titles can be added via Icon title prop.
- Styling:
  - Uses .sidebar, .navItem, .navItem--active, .navIcon, .logout.
- Responsive behavior:
  - On narrow screens, labels and secondary text are hidden; icons remain visible.

```mermaid
flowchart TD
Start(["Render Sidebar"]) --> BuildBrand["Render brand with Icon spark"]
BuildBrand --> RenderNav["Map items to buttons"]
RenderNav --> CheckActive{"Is item active?"}
CheckActive --> |Yes| ApplyActive["Apply navItem--active class"]
CheckActive --> |No| ApplyInactive["Apply navItem class"]
ApplyActive --> RenderIcon["Render Icon for item"]
ApplyInactive --> RenderIcon
RenderIcon --> RenderLabel["Render label"]
RenderLabel --> Logout["Render logout button"]
Logout --> End(["Done"])
```

**Diagram sources**
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [index.css](file://src/index.css#L85-L181)

**Section sources**
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L4-L8)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)
- [index.css](file://src/index.css#L85-L181)

### Icon Component API
- Props:
  - name: IconName
  - size?: number (default: 18)
  - className?: string
  - style?: CSSProperties
  - title?: string
- Supported icon types:
  - spark, grid, revenue, history, profits, transactions, logout, filter, chevDown, pencil
- Rendering:
  - Returns an SVG element with consistent viewBox and fill/stroke semantics.
  - Adds <title> when title prop is provided; otherwise marks SVG as aria-hidden.
- Styling:
  - Uses width/height from size; applies className/style for customization.
- Accessibility:
  - Ensures accessible names via title; avoids redundant aria-hidden when title is present.

```mermaid
classDiagram
class IconProps {
+name : IconName
+size : number
+className : string
+style : CSSProperties
+title : string
}
class IconName {
<<enumeration>>
"spark"
"grid"
"revenue"
"history"
"profits"
"transactions"
"logout"
"filter"
"chevDown"
"pencil"
}
IconProps --> IconName : "uses"
```

**Diagram sources**
- [Icon.tsx](file://src/components/Icon.tsx#L3-L21)

**Section sources**
- [Icon.tsx](file://src/components/Icon.tsx#L15-L21)
- [Icon.tsx](file://src/components/Icon.tsx#L23-L32)
- [Icon.tsx](file://src/components/Icon.tsx#L34-L207)

### TopBar Component API
- Props:
  - active: NavItemId
- Rendering logic:
  - Displays a title derived from NavItemId mapping.
  - Provides two action buttons: filter and sort (with chevron).
- Accessibility:
  - Filter button includes aria-label.
  - Sort button includes text and icon; ensure meaningful labels for assistive tech.
- Styling:
  - Uses .topBar, .topBarTitle, .topBarActions, .pillBtn.

```mermaid
sequenceDiagram
participant App as "App"
participant TopBar as "TopBar"
App->>TopBar : active=NavItemId
TopBar->>TopBar : Resolve title from NavItemId
TopBar-->>App : Render title and action buttons
```

**Diagram sources**
- [TopBar.tsx](file://src/components/TopBar.tsx#L8-L14)
- [TopBar.tsx](file://src/components/TopBar.tsx#L16-L32)

**Section sources**
- [TopBar.tsx](file://src/components/TopBar.tsx#L4-L6)
- [TopBar.tsx](file://src/components/TopBar.tsx#L8-L14)
- [TopBar.tsx](file://src/components/TopBar.tsx#L16-L32)
- [index.css](file://src/index.css#L212-L246)

## Dependency Analysis
- Sidebar depends on:
  - Icon for rendering icons.
  - types.ts for NavItem and NavItemId.
- TopBar depends on:
  - Icon for rendering icons.
  - types.ts for NavItemId.
- App integrates both components and manages active state.

```mermaid
graph LR
App["App.tsx"] --> Sidebar["Sidebar.tsx"]
App --> TopBar["TopBar.tsx"]
Sidebar --> Icon["Icon.tsx"]
TopBar --> Icon
Sidebar --> Types["types.ts"]
TopBar --> Types
```

**Diagram sources**
- [App.tsx](file://src/App.tsx#L1-L9)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L2)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L2)
- [types.ts](file://src/types.ts#L1-L6)

**Section sources**
- [App.tsx](file://src/App.tsx#L1-L9)
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L2)
- [TopBar.tsx](file://src/components/TopBar.tsx#L1-L2)
- [types.ts](file://src/types.ts#L1-L6)

## Performance Considerations
- Prefer memoizing navigation items to avoid unnecessary re-renders of Sidebar.
- Use Icon with appropriate size to minimize layout thrashing.
- Avoid excessive re-renders by keeping active state updates minimal and scoped.

## Troubleshooting Guide
- Active item not highlighted:
  - Ensure active equals one of the NavItemId values and matches the id of the intended item.
  - Verify that onChange updates the active state correctly.
- Icon not visible or accessible:
  - Confirm name is one of the supported IconName values.
  - Provide title for meaningful context when icons are interactive.
- TopBar title incorrect:
  - Ensure active corresponds to a NavItemId used in the title mapping.

**Section sources**
- [Sidebar.tsx](file://src/components/Sidebar.tsx#L32-L37)
- [Icon.tsx](file://src/components/Icon.tsx#L34-L38)
- [TopBar.tsx](file://src/components/TopBar.tsx#L8-L14)

## Conclusion
The Sidebar, Icon, and TopBar components form the backbone of the NUEXA Financial Dashboard’s navigation and header. They are designed with clear props, consistent styling, and accessibility in mind. By following the documented patterns and using the provided props and class names, developers can compose robust, accessible, and responsive UI layouts.