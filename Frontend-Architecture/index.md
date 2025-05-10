<!-- filepath: d:\Github\Spendee\Spendee.wiki\Frontend Architecture.md -->
# Frontend Architecture

This document describes the architecture of the Spendee mobile application's frontend system. It covers the core technologies, structuring, state management, approach, and component design patterns used in the frontend codebase.

An information about the backend system, see [Backend Architecture](Backend%20Architecture).

## Overview

Spendee's frontend is built as a cross-platform mobile application using React Native with Expo. The architecture follows modern design patterns with a component-based structure, context-based state management, and a file-based routing system.

![Overview Diagram](medias/frontend_architecture.overview.png)
*Key structural elements of the frontend application*

Sources:
*   `frontend/src/app/_layout.tsx`
*   `frontend/src/app/(app)/(drawer)/_layout.tsx`
*   `frontend/src/app/(app)/(drawer)/(tabs)/_layout.tsx`

## Technology Stack

Spendee utilizes a modern JavaScript/TypeScript stack for its frontend development:

<table>
  <thead>
    <tr>
      <th>Category</th>
      <th>Technology</th>
      <th>Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Core Framework</td>
      <td>React Native</td>
      <td>Cross-platform mobile development</td>
    </tr>
    <tr>
      <td>Development Platform</td>
      <td>Expo</td>
      <td>Simplifies React Native development</td>
    </tr>
    <tr>
      <td>Navigation</td>
      <td>Expo Router</td>
      <td>File-based routing system</td>
    </tr>
    <tr>
      <td>Styling</td>
      <td>NativeWind, Tailwind CSS</td>
      <td>Utility-first CSS styling</td>
    </tr>
    <tr>
      <td>Authentication</td>
      <td>Clerk</td>
      <td>User authentication & management</td>
    </tr>
    <tr>
      <td>State Management</td>
      <td>React Context API</td>
      <td>Application state management</td>
    </tr>
    <tr>
      <td>Data Visualization</td>
      <td>React Native Gifted Charts</td>
      <td>Data visualization</td>
    </tr>
    <tr>
      <td>UI Components</td>
      <td>Lucide React Native</td>
      <td>Icon library</td>
    </tr>
    <tr>
      <td></td>
      <td>React Native Calendar</td>
      <td>Calendar display</td>
    </tr>
    <tr>
      <td>Type Safety</td>
      <td>TypeScript</td>
      <td>Static type checking</td>
    </tr>
  </tbody>
</table>

The application is configured to support modern JavaScript features with appropriate Babel plugins for optional chaining, nullish coalescing, and class properties.

Sources:
*   `frontend/package.json`
*   `frontend/babel.config.js`
*   `frontend/tailwind.config.js`

## Application Structure

The application follows a file-based routing convention, organizing screens and layouts in the `app` directory.

![Application Structure Diagram](medias/frontend_architecture.application_structure.png)
*Simplified directory structure of the `app` folder*

Key structural elements:
*   **Root Layout (`_layout.tsx`)**: Configures global providers and initial setup.
*   **Nested Layouts (`(group)/_layout.tsx`)**: Shape UI shared between screens with necessary context providers.
*   **Routes**: Individual screen components, each corresponding to a main application view.
*   **Components**: UI elements organized by complexity (atomic design pattern).
*   **Context**: State management containers.
*   **Hooks**: Custom logic for abstracting render and handling component behavior.
*   **Services**: UI communication layer.

Sources:
*   `frontend/src/app/_layout.tsx`
*   `frontend/src/app/(app)/(drawer)/_layout.tsx`
*   `frontend/src/app/(app)/(drawer)/(tabs)/_layout.tsx`

## State Management

Spendee uses React Context API for state management, with multiple context providers handling different aspects of the application state.

![State Management Diagram](medias/frontend_architecture.state_management.png)
*Data flow and context providers in the state management system*

The main context providers include:
*   **UserProvider**: Manages user information and authentication state.
*   **TransactionsProvider**: Handles transaction data and operations.
*   **CategoryProvider**: Manages category data for transaction classification.
*   **CurrencyProvider**: Handles currency formatting and preferences.

Each context exposes a custom hook that components can use to access and modify state.

Example usage of context in a component:
<table>
  <thead>
    <tr>
      <th>Context</th>
      <th>Hook</th>
      <th>Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>UserContext</td>
      <td>useUser</td>
      <td>Access user profile data</td>
    </tr>
    <tr>
      <td>TransactionsContext</td>
      <td>useTransactions</td>
      <td>Manage transaction records</td>
    </tr>
    <tr>
      <td>CategoriesContext</td>
      <td>useCategories</td>
      <td>Handle transaction categories</td>
    </tr>
    <tr>
      <td>CurrencyContext</td>
      <td>useCurrency</td>
      <td>Format currency values</td>
    </tr>
  </tbody>
</table>

```typescript
// Example: Accessing currency context
import { useCurrency } from '@/context/CurrencyContext';

const MyComponent = () => {
  const { currency, symbol, setCurrency } = useCurrency();
  // ... component logic using currency state
};
```

Sources:
*   `frontend/src/context/UserContext.tsx`
*   `frontend/src/context/TransactionsContext.tsx`
*   `frontend/src/context/CategoriesContext.tsx`
*   `frontend/src/context/CurrencyContext.tsx`

## Component Architecture

Spendee follows an atomic design pattern for organizing UI components, allowing for a structured approach to component composition and reuse.

![Component Architecture Diagram](medias/frontend_architecture.component_architecture.png)
*Hierarchy of components based on atomic design principles*

The component hierarchy consists of:
1.  **Atomic Components**: The smallest UI units or elements.
    *   Buttons, inputs, text, icons, etc.
    *   Focused on appearance and basic behavior.
2.  **Feature Components**: Composite components that implement specific features.
    *   TransactionForm, BudgetCard, ChartVisualizations, etc.
    *   Combine atomic components with business logic.
3.  **Screen Components**: Full application views.
    *   Home, History, Analytics, Settings, etc.
    *   Organize feature components into complete screens.

Components use NativeWind (Tailwind CSS for React Native) for styling, with Class Variance Authority (CVA) for creating reusable and type-safe component variants.

```typescript
// Example: Button component with CVA variants
import { cva } from 'class-variance-authority';

const buttonVariants = cva('...', {
  variants: {
    variant: { primary: '...', secondary: '...' },
    size: { sm: '...', md: '...' },
  },
  defaultVariants: { variant: 'primary', size: 'md' },
});
```

Sources:
*   `frontend/src/components/features/Budget.tsx`
*   `frontend/src/components/core`

## Navigation System

Spendee implements navigation using Expo Router, a file-based routing solution for React Native applications.

![Navigation System Diagram](medias/frontend_architecture.navigation_system.png)
*Structure of the navigation system with Expo Router*

Key navigation elements:
1.  **Layouts**: Define the structure and providers for different sections.
    *   Root layout (`_layout.tsx`): Sets up the app-wide providers (Clerk, Currency).
    *   Home layout (`(tabs)/_layout.tsx`): Configures authenticated screens with required context providers.
2.  **Routes**: Individual screens defined as files in the `app` directory.
    *   Each route corresponds to a main application view (Home, History, Analytics, etc.).
3.  **Navigation UI**: Bottom tab navigation implemented as a custom component.
    *   Provides visual navigation between main screens.

The navigation system integrates with Clerk for authentication, showing different screens based on auth state.

```typescript
// Example: Root layout with Clerk and Currency providers
import { ClerkProvider } from '@clerk/clerk-expo';
import { CurrencyProvider } from '@/context/CurrencyContext';
// ... other imports

export default function RootLayout() {
  return (
    <ClerkProvider publishableKey={CLERK_PUBLISHABLE_KEY} tokenCache={tokenCache}>
      <CurrencyProvider>
        {/* ... rest of the layout */}
      </CurrencyProvider>
    </ClerkProvider>
  );
}
```

Sources:
*   `frontend/src/app/_layout.tsx`
*   `frontend/src/app/(app)/(drawer)/(tabs)/_layout.tsx`
*   `frontend/src/components/core/NavigatorIcons.tsx`

## API Integration

The frontend communicates with the backend through a service layer that abstracts API calls, transforming data between the UI and backend formats.

![API Integration Diagram](medias/frontend_architecture.api_integration.png)
*Interaction between frontend, service layer, and backend API*

The service layer:
*   Provides a clean API for UI components to interact with.
*   Handles API request formatting and error handling.
*   Uses React Query for data fetching, caching, and synchronization.
*   Transforms data between backend formats and frontend state.

Example services include:
*   **TransactionService** for CRUD operations on transactions.
*   **CategoryService** for managing transaction categories.
*   **InsightService** for AI-powered financial insights.

Sources:
*   `frontend/src/services/api.ts`
*   `frontend/src/services/transactions/transactions.ts`

## Conclusion

Spendee's frontend architecture follows modern React Native development practices, with a clear separation of concerns:
1.  **UI Components**: Following atomic design for reusability and composition.
2.  **State Management**: Using React Context for global state.
3.  **Navigation**: Implementing file-based routing with Expo Router.
4.  **API Integration**: Abstracting backend communication through services.

This architecture provides:
*   Maintainable code through component modularity.
*   Consistent data management across the application.
*   Flexible routing for screen navigation.
*   Clear separation between UI and data concerns.

For more detailed information about specific subsystems, see:
*   [Component System](Component%20System)
*   [Data Management](Data%20Management)
*   [Navigation & Screens](Navigation%20&%20Screens)

Sources:
*   `frontend/src/app/_layout.tsx`
*   `frontend/src/app/(app)/(drawer)/_layout.tsx`
*   `frontend/src/app/(app)/(drawer)/(tabs)/_layout.tsx`
