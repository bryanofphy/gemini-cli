# CLI UI Layouts - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/cli/src/ui/layouts` defines the high-level structural components of the application. It acts as the "scaffolding" for the UI, determining how the header, main content area, and footer are arranged.

## Design Patterns
-   **Template Method**: Defines the skeleton of the UI, with slots/children for specific content.
-   **Responsive Design**: Logic to adapt the layout based on terminal size (rows/columns).

## Key Components
-   `AppLayout.tsx`: The main container for the application, handling the title bar, scroll area, and input bar.
-   `CenteredLayout.tsx`: A layout for centering content (e.g., loading screens, error messages).

## Dependencies
-   `ink`: For layout primitives (`<Box>`).
