# AI Development Rules

This document outlines the technology stack and coding conventions for this project. Following these rules ensures consistency, maintainability, and efficient development.

## Technology Stack

This is a modern web application built with the following technologies:

-   **Framework**: React with Vite for a fast development experience.
-   **Language**: TypeScript for type safety and improved code quality.
-   **Styling**: Tailwind CSS for a utility-first styling approach. All styling should be done using Tailwind classes.
-   **UI Components**: `shadcn/ui` is the primary component library. It provides a set of accessible and customizable components.
-   **Routing**: `react-router-dom` is used for all client-side routing.
-   **Icons**: `lucide-react` provides a comprehensive set of beautiful and consistent icons.
-   **Forms**: `react-hook-form` for performance-optimized form handling, paired with `zod` for schema-based validation.
-   **Data Fetching**: `@tanstack/react-query` is used for managing server state, including fetching, caching, and updating data.

## Development Guidelines

### 1. Component Strategy

-   **Prioritize `shadcn/ui`**: Always look for a suitable component in the `shadcn/ui` library first (`src/components/ui`). These are pre-built and follow best practices.
-   **Create New Components**: If a `shadcn/ui` component doesn't meet the requirements, create a new, reusable component in the `src/components/` directory.
-   **Keep Components Small**: Aim for small, focused components. If a component becomes too large or complex, break it down into smaller, more manageable pieces.
-   **File Structure**:
    -   Pages (top-level route components) go in `src/pages/`.
    -   Reusable, application-specific components go in `src/components/`.
    -   Custom hooks go in `src/hooks/`.
    -   Utility functions go in `src/lib/`.

### 2. Styling

-   **Tailwind CSS Exclusively**: Use Tailwind CSS utility classes for all styling. Avoid writing custom CSS files.
-   **Theme Colors**: Utilize the theme colors and variables defined in `tailwind.config.ts` and `src/index.css` to maintain a consistent look and feel. The `gold` color is central to the brand identity.
-   **Responsive Design**: Always build with a mobile-first approach and use Tailwind's responsive prefixes (`sm:`, `md:`, `lg:`, etc.) to ensure the application looks great on all screen sizes.

### 3. Forms and Validation

-   **Forms**: Use `react-hook-form` for managing form state and submissions.
-   **Validation**: Use `zod` to define validation schemas for your forms. Connect `zod` schemas to `react-hook-form` using the `@hookform/resolvers/zod` package.

### 4. State Management

-   **Server State**: Use `@tanstack/react-query` for any data that comes from an API. This handles caching, re-fetching, and loading/error states automatically.
-   **Client State**:
    -   For state local to a single component, use the `useState` hook.
    -   For state that needs to be shared between a few components, lift state up to the nearest common ancestor.
    -   For more complex, global state, use React's Context API (`useContext`).

### 5. Routing

-   All application routes should be defined within the `<Routes>` component in `src/App.tsx`.
-   Create a new file in `src/pages/` for each new page/route.

### 6. Icons

-   Use icons from the `lucide-react` library exclusively to maintain visual consistency. Import them directly into your components as needed.