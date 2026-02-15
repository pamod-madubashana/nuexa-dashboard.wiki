# Contributing

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [package.json](file://package.json)
- [eslint.config.js](file://eslint.config.js)
- [vite.config.ts](file://vite.config.ts)
- [tsconfig.json](file://tsconfig.json)
- [tsconfig.app.json](file://tsconfig.app.json)
- [tsconfig.node.json](file://tsconfig.node.json)
- [src/main.tsx](file://src/main.tsx)
- [src/App.tsx](file://src/App.tsx)
- [src/types.ts](file://src/types.ts)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx)
- [src/components/TopBar.tsx](file://src/components/TopBar.tsx)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx)
- [src/data/mock.ts](file://src/data/mock.ts)
- [src/index.css](file://src/index.css)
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
9. [Code Style Standards](#code-style-standards)
10. [Component Development Best Practices](#component-development-best-practices)
11. [Adding New Pages](#adding-new-pages)
12. [Adding New Components](#adding-new-components)
13. [Chart Implementation Guidelines](#chart-implementation-guidelines)
14. [Testing Approach](#testing-approach)
15. [Pull Request Process](#pull-request-process)
16. [Code Review Process](#code-review-process)
17. [Issue Reporting Procedures](#issue-reporting-procedures)
18. [Development Workflow](#development-workflow)
19. [Branch Management](#branch-management)
20. [Release Procedures](#release-procedures)
21. [Conclusion](#conclusion)

## Introduction
This document provides comprehensive contributing guidelines for the NUEXA Financial Dashboard project. It covers code style standards, component development best practices, pull request processes, ESLint configuration, TypeScript usage patterns, React component conventions, adding new pages and components, chart implementations, testing approaches, code review processes, issue reporting, development workflow, branch management, and release procedures. The goal is to maintain high code quality while making contributions accessible to all contributors.

## Project Structure
The project follows a modern React + TypeScript + Vite stack with a clear separation of concerns:
- Application entry point initializes the React root and mounts the main App component.
- App orchestrates navigation via a sidebar and renders the active page.
- Components are organized under src/components for reusable UI elements.
- Pages are organized under src/pages for route-specific views.
- Shared types and constants live under src/types.
- Mock data for charts and lists resides under src/data.
- Styling is centralized in src/index.css with CSS custom properties for theming.

```mermaid
graph TB
Main["src/main.tsx<br/>Application entry point"] --> App["src/App.tsx<br/>Main app container"]
App --> Sidebar["src/components/Sidebar.tsx<br/>Navigation sidebar"]
App --> TopBar["src/components/TopBar.tsx<br/>Top bar with actions"]
App --> Pages["src/pages/*.tsx<br/>Page components"]
Pages --> Dashboard["src/pages/DashboardPage.tsx<br/>Dashboard view"]
Dashboard --> Charts["SVG Chart Components<br/>(Line, Donut, Bar)"]
App --> Types["src/types.ts<br/>Shared types"]
Dashboard --> Mock["src/data/mock.ts<br/>Mock data"]
Main --> Styles["src/index.css<br/>Global styles"]
```

**Diagram sources**
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [src/components/TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [src/types.ts](file://src/types.ts#L1-L24)
- [src/data/mock.ts](file://src/data/mock.ts#L1-L118)
- [src/index.css](file://src/index.css#L1-L745)

**Section sources**
- [src/main.tsx](file://src/main.tsx#L1-L11)
- [src/App.tsx](file://src/App.tsx#L1-L48)
- [src/types.ts](file://src/types.ts#L1-L24)
- [src/index.css](file://src/index.css#L1-L745)

## Core Components
Key components and their responsibilities:
- Sidebar: Renders navigation items, brand, and logout action. Uses a mapping from NavItemId to icons and applies active state styling.
- TopBar: Displays the current page title and action buttons (filter/sort).
- DashboardPage: Hosts KPI cards, recent transactions, top spender highlight, and interactive charts (line, donut, bar). Implements hover interactions and tooltips.
- Types: Defines NavItemId union, NavItem interface, TxStatus union, and Transaction interface used across components and pages.
- Mock Data: Provides KPI metrics, recent transactions, top spender, time series data, and transaction history arrays.

**Section sources**
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [src/components/TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)
- [src/types.ts](file://src/types.ts#L1-L24)
- [src/data/mock.ts](file://src/data/mock.ts#L1-L118)

## Architecture Overview
The application uses a simple but effective architecture:
- Centralized routing via App state managing the active NavItemId.
- Page components render based on the active item.
- Charts are implemented as pure SVG components with interactive hover states.
- Global styles leverage CSS custom properties for theming and responsive design.

```mermaid
sequenceDiagram
participant User as "User"
participant Sidebar as "Sidebar"
participant App as "App"
participant Page as "Active Page"
User->>Sidebar : Click navigation item
Sidebar->>App : onChange(activeId)
App->>App : Update state(activeId)
App->>Page : Render active page component
Page-->>User : Display content
```

**Diagram sources**
- [src/App.tsx](file://src/App.tsx#L11-L47)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L18-L57)

**Section sources**
- [src/App.tsx](file://src/App.tsx#L11-L47)

## Detailed Component Analysis

### Sidebar Component
Responsibilities:
- Accepts items array, active item, and change handler.
- Maps NavItemId to icons using a lookup table.
- Applies active state styling and triggers onChange on selection.

Best practices:
- Keep props explicit and typed.
- Use CSS modifiers for active state.
- Maintain accessibility with aria attributes.

```mermaid
classDiagram
class Sidebar {
+Props items : NavItem[]
+Props active : NavItemId
+Props onChange : (id : NavItemId) => void
+render() : JSX.Element
}
class NavItem {
+id : NavItemId
+label : string
}
Sidebar --> NavItem : "renders"
```

**Diagram sources**
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L4-L8)
- [src/types.ts](file://src/types.ts#L3-L6)

**Section sources**
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [src/types.ts](file://src/types.ts#L1-L6)

### TopBar Component
Responsibilities:
- Displays the current page title derived from NavItemId.
- Provides action buttons for filtering and sorting.

Best practices:
- Derive titles from a central mapping for consistency.
- Use semantic button elements with appropriate roles and labels.

**Section sources**
- [src/components/TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [src/types.ts](file://src/types.ts#L1-L1)

### DashboardPage Charts
Responsibilities:
- LineChart: Renders an interactive SVG line chart with gradient fills and hover points.
- RevenueDonut: Renders an interactive SVG donut chart with slice tooltips.
- BarChart: Renders a grid of bars with hover tooltips and date labels.

Implementation patterns:
- Pure functional components with internal state for hover interactions.
- SVG-based rendering for precise control and performance.
- Accessibility: Uses role attributes, aria-labels, and keyboard focus support.

```mermaid
flowchart TD
Start(["Chart Interaction"]) --> Hover["Pointer Enter/Move"]
Hover --> Compute["Compute Index/Position"]
Compute --> UpdateState["Update Active State"]
UpdateState --> RenderTooltip["Render Tooltip Overlay"]
RenderTooltip --> End(["Interaction Complete"])
```

**Diagram sources**
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L21-L149)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L185-L349)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L351-L452)

**Section sources**
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L1-L615)

## Dependency Analysis
External dependencies and tooling:
- React and ReactDOM for UI rendering.
- Vite for fast development and builds.
- TypeScript for type safety.
- ESLint with recommended configurations for linting.
- React Hooks and React Refresh plugins for development ergonomics.

```mermaid
graph TB
Pkg["package.json<br/>Scripts and Dependencies"] --> React["react, react-dom"]
Pkg --> Vite["vite"]
Pkg --> TS["typescript"]
Pkg --> ESLint["eslint + plugins"]
Pkg --> Build["tsc -b && vite build"]
Pkg --> Dev["vite"]
Pkg --> Lint["eslint ."]
```

**Diagram sources**
- [package.json](file://package.json#L6-L11)
- [package.json](file://package.json#L12-L29)

**Section sources**
- [package.json](file://package.json#L1-L31)

## Performance Considerations
- Prefer SVG-based charts for interactivity and performance.
- Use CSS custom properties for theming to avoid expensive re-renders.
- Keep components pure and minimize unnecessary state updates.
- Leverage memoization where appropriate (e.g., useMemo for navigation items).
- Optimize grid layouts and responsive breakpoints.

## Troubleshooting Guide
Common issues and resolutions:
- Lint errors: Run the linter script to identify and fix style/type violations.
- Build failures: Ensure TypeScript compiles cleanly before building with Vite.
- Missing icons or styles: Verify CSS custom properties and component class names.
- Navigation not updating: Confirm NavItemId typing and active state propagation.

**Section sources**
- [package.json](file://package.json#L9-L9)
- [eslint.config.js](file://eslint.config.js#L1-L24)

## Code Style Standards
Adopt these standards to maintain consistency:
- Use TypeScript strict mode and type-safe patterns.
- Keep props explicit and typed; avoid unknown or any where possible.
- Use kebab-case for CSS class names and camelCase for JavaScript identifiers.
- Group related styles in logical blocks within index.css.
- Write small, focused components with single responsibilities.

## Component Development Best Practices
- Define props interfaces explicitly.
- Use union types for discrete values (e.g., NavItemId, TxStatus).
- Implement accessibility: roles, labels, focus management.
- Keep presentation separate from logic; pass data and callbacks via props.
- Use CSS custom properties for theming and responsive adjustments.

**Section sources**
- [src/types.ts](file://src/types.ts#L1-L24)
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L4-L8)
- [src/components/TopBar.tsx](file://src/components/TopBar.tsx#L4-L6)

## Adding New Pages
Steps to add a new page:
1. Create a new file under src/pages/<YourPageName>.tsx.
2. Implement the page component with a descriptive name.
3. Add a new NavItemId and NavItem entry in src/types.ts.
4. Extend the navigation array in src/App.tsx with the new item.
5. Wire the new page to render conditionally in App based on the active NavItemId.
6. Import and include the new page component in App.
7. Add any required mock data to src/data/mock.ts if applicable.
8. Style the page using existing CSS classes or add new ones in src/index.css.

Guidelines:
- Keep page components self-contained and reusable.
- Use shared components (Sidebar, TopBar) for consistency.
- Ensure responsive design with existing grid and media queries.

**Section sources**
- [src/App.tsx](file://src/App.tsx#L11-L47)
- [src/types.ts](file://src/types.ts#L1-L6)
- [src/data/mock.ts](file://src/data/mock.ts#L1-L118)
- [src/index.css](file://src/index.css#L700-L745)

## Adding New Components
Steps to add a new component:
1. Create a new file under src/components/<YourComponent>.tsx.
2. Define a clear Props interface and export the component.
3. Use CSS classes from index.css for styling.
4. Ensure accessibility with roles, labels, and keyboard support.
5. Test component behavior in the relevant page or storybook.

Guidelines:
- Reuse existing design tokens (colors, shadows, spacing).
- Avoid inline styles; prefer CSS classes.
- Keep components composable and configurable via props.

**Section sources**
- [src/components/Sidebar.tsx](file://src/components/Sidebar.tsx#L1-L58)
- [src/components/TopBar.tsx](file://src/components/TopBar.tsx#L1-L34)
- [src/index.css](file://src/index.css#L247-L256)

## Chart Implementation Guidelines
When implementing charts:
- Use SVG for precise rendering and interactivity.
- Encapsulate chart logic in dedicated components with clear props.
- Implement hover handlers for tooltips and dynamic overlays.
- Provide accessible labels and roles for screen readers.
- Use gradients and filters sparingly for visual enhancement.

Examples to reference:
- LineChart: Interactive SVG path with gradient fill and hover points.
- RevenueDonut: Multi-segment SVG donut with slice tooltips.
- BarChart: Grid layout of bars with date labels and tooltips.

**Section sources**
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L21-L149)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L185-L349)
- [src/pages/DashboardPage.tsx](file://src/pages/DashboardPage.tsx#L351-L452)

## Testing Approach
Recommended testing strategy:
- Unit tests for pure functions (e.g., data formatting helpers).
- Component tests for interactive charts and formatters.
- Visual regression testing for chart outputs.
- Manual QA for accessibility and responsiveness.

Note: This project currently does not include test frameworks. Contributions should add tests alongside new features.

## Pull Request Process
How to submit changes:
1. Fork the repository and create a feature branch.
2. Commit changes with clear, descriptive messages.
3. Open a pull request against the main branch.
4. Ensure all checks pass (lint, build).
5. Request review from maintainers.

Review checklist:
- Code adheres to style standards.
- Changes are well-scoped and documented.
- No breaking changes to public APIs.
- Tests included for new functionality.

## Code Review Process
Review expectations:
- Focus on correctness, readability, and maintainability.
- Verify type safety and prop usage.
- Check for accessibility compliance.
- Confirm responsive behavior and visual consistency.

## Issue Reporting Procedures
How to report issues:
1. Search existing issues to avoid duplicates.
2. Provide a clear title and description.
3. Include steps to reproduce, expected vs. actual behavior, and screenshots if applicable.
4. Label the issue appropriately (bug, enhancement, question).

## Development Workflow
Recommended workflow:
1. Install dependencies using your package manager.
2. Run the development server for local iteration.
3. Lint and build locally before committing.
4. Push changes and open a pull request.

**Section sources**
- [package.json](file://package.json#L6-L11)
- [README.md](file://README.md#L1-L74)

## Branch Management
Branching strategy:
- Use feature branches for new work.
- Keep main branch stable and deployable.
- Merge via pull requests after review.

## Release Procedures
Release process:
- Tag releases with semantic versioning.
- Update changelogs and notify users of breaking changes.
- Build and publish artifacts as needed.

## Conclusion
By following these guidelines, contributors can help maintain a clean, accessible, and performant codebase. Adhering to TypeScript strictness, component modularity, and consistent styling ensures long-term maintainability and a great developer experience.