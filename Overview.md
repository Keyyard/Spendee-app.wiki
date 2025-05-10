# Overview
Spendee is a cross-platform personal finance management application designed to help users track expenses, analyze spending patterns, and receive AI-powered financial insights. This document provides a high-level overview of the system architecture, key components, and their interactions.

## Purpose and Scope
Spendee stands out from other personal finance applications through its conversational AI financial assistant and modern technology stack that enables a seamless experience across mobile and web platforms. The application provides the following core functionality:

* Expense and income tracking with categorization
* Budget management and visualization
* Analytical insights through charts and calendar views
* Natural language financial insights via AI assistant
* Cross-platform availability (iOS, Android, web)

For detailed information about specific components, refer to their respective wiki pages: 
[Frontend Architecture](./), [Backend Architecture](./), or [Key Features](./).

## System Architecture
The application follows a client-server architecture with clear separation of concerns between frontend and backend components.
![Overview - System Architecture](https://github.com/Keyyard/Spendee/blob/master/wiki/overview.system_architecture.png?raw=true)

The architecture implements several design patterns:
* **Atomic Design** for component organization
* **Provider Pattern** for state management
* **Repository Pattern** for data access
* **Service Layer** for business logic

## Frontend Components
The frontend is built with React Native (Expo) to ensure cross-platform compatibility. It follows the Atomic Design pattern for component organization and uses Context API for state management.

Key frontend components include:
* **Context Providers**: Manage application state for users, transactions, categories, and currency settings
* **Atomic Components**: Reusable UI elements following atomic design principles
* **Feature Components**: Combine atomic components into functional features
* **Screens**: Implement the main application views (Home, Analytics, Settings, AI Assistant)
* **API Client**: Handles communication with the backend services

## Backend Components
The backend is built with FastAPI and follows a layered architecture with routes, services, and repositories.

Key backend components include:

* **Routes**: Define API endpoints for authentication, transactions, categories, and insights
* **Services**: Implement business logic for each feature area
* **Repositories**: Handle data access and persistence through Prisma ORM
* **Middleware**: Manage cross-cutting concerns like authentication and rate limiting
* **External Integrations**: Connect to OpenAI for AI insights and Prisma for database access

## Transaction Data Flow
Transactions are the core entity in Spendee. The following diagram illustrates how transaction data flows through the system.
![Overview - Transaction Data Flow](https://github.com/Keyyard/Spendee/blob/master/wiki/overview.trasaction_flow.png?raw=true)

The transaction flow demonstrates how the application maintains separation of concerns:
1. UI components capture user input
2. Context providers manage state and API communication
3. API routes handle HTTP requests
4. Services implement business logic
5. Repositories abstract database operations
6. Database stores persistent data

## AI Insight Feature
One of Spendee's key differentiators is its AI-powered financial assistant, which allows users to ask natural language questions about their finances.

![Overview - AI Flow](https://github.com/Keyyard/Spendee/blob/master/wiki/overview.ai_flow.png?raw=true)

The AI feature workflow:
1. User submits a natural language question
2. Backend extracts relevant context (date ranges, categories)
3. System retrieves necessary transaction data
4. A prompt is constructed with the question and relevant financial data
5. OpenAI API processes the prompt and generates insights
6. The response is formatted and returned to the user

## Technical Stack Summary
The application employs a modern technology stack to enable cross-platform compatibility and rich features.

<table>
  <thead>
    <tr>
      <th>Component</th>
      <th>Technology</th>
      <th>Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Frontend</td>
      <td>React Native (Expo)</td>
      <td>Cross-platform mobile &amp; web UI</td>
    </tr>
    <tr>
      <td>Styling</td>
      <td>NativeWind</td>
      <td>Tailwind CSS for React Native</td>
    </tr>
    <tr>
      <td>Navigation</td>
      <td>Expo Router</td>
      <td>File-based navigation system</td>
    </tr>
    <tr>
      <td>State Management</td>
      <td>React Context API</td>
      <td>Global state management</td>
    </tr>
    <tr>
      <td>Authentication</td>
      <td>Clerk</td>
      <td>User authentication and management</td>
    </tr>
    <tr>
      <td>Backend</td>
      <td>FastAPI</td>
      <td>High-performance async API</td>
    </tr>
    <tr>
      <td>Database</td>
      <td>PostgreSQL (Supabase)</td>
      <td>Data persistence</td>
    </tr>
    <tr>
      <td>ORM</td>
      <td>Prisma</td>
      <td>Type-safe database access</td>
    </tr>
    <tr>
      <td>AI Integration</td>
      <td>OpenAI</td>
      <td>Natural language processing</td>
    </tr>
    <tr>
      <td>API Communication</td>
      <td>Fetch API</td>
      <td>Frontend-backend communication</td>
    </tr>
    <tr>
      <td>Charts</td>
      <td>Various charting libraries</td>
      <td>Data visualization</td>
    </tr>
  </tbody>
</table>

## Relationship to Other Wiki Pages
This overview provides a high-level understanding of the Spendee application. For more detailed information about specific aspects of the system, refer to these wiki pages:

* [Frontend Architecture](./): Detailed explanation of the React Native frontend
* [Backend Architecture](./): In-depth coverage of the FastAPI backend
* [Key Features](./): Comprehensive documentation of main application features
* [Transaction Management](./): Details on the core transaction functionality
* [Analytics & Visualization](./): Information about data visualization features
* [AI Financial Assistant](./): Deep dive into the OpenAI-powered financial assistant
* [Development & Testing](./): Documentation on development processes and testing

