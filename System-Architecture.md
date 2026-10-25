# System Architecture

## 1. Overview

Smart Skill Hub (SSH) follows a client-server architecture. The frontend provides the user interface, while the backend handles API requests, application logic, and communication with configured services.

The system integrates database storage, authentication, AI assistance, educational content discovery, code execution, and portfolio publishing.

The exact availability of each integration depends on the current implementation and environment configuration.

## 2. High-Level Architecture

```text
+-------------------------------+
|          User / Student       |
|      Browser or Web Client    |
+---------------+---------------+
                |
                v
+-------------------------------+
|       Frontend Application    |
|       React + TypeScript      |
|             Vite              |
|         Tailwind CSS          |
+---------------+---------------+
                |
                | HTTP / API requests
                v
+-------------------------------+
|         Backend API           |
|       Node.js + Express       |
|                               |
| - Request handling            |
| - Application logic           |
| - Validation and access checks|
| - Integration coordination    |
+---------------+---------------+
                |
       +--------+---------+------------------+
       |                  |                  |
       v                  v                  v
+--------------+  +---------------+  +----------------+
|   MongoDB    |  | Firebase Auth |  |   Groq API     |
| Application  |  | Authentication|  | AI assistance  |
| data         |  |               |  |                |
+--------------+  +---------------+  +----------------+
       |
       | Other configured integrations
       |
       +------------------+-------------------+
       |                  |                   |
       v                  v                   v
+--------------+  +---------------+  +----------------+
| Docker-based |  | YouTube Data  |  | Supabase /     |
| Code Sandbox |  | API           |  | Cloudflare     |
|              |  | Video search  |  | Integrations   |
+--------------+  +---------------+  +----------------+
```

**Important:** This is a conceptual architecture diagram. Individual integrations may be accessed directly by the frontend or through the backend depending on the implementation. Confirm the actual request flow in the source code before treating this diagram as a deployment specification.

## 3. Frontend Layer

**Technologies:** React, TypeScript, Vite, and Tailwind CSS.

The frontend provides the application's user-facing interface.

Responsibilities include:
- Rendering dashboards and feature pages.
- Collecting user input.
- Displaying learning resources and profile information.
- Providing the coding editor interface.
- Communicating with backend APIs.
- Presenting results, recommendations, and validation messages.

The frontend should not expose private API keys or other server-side secrets.

## 4. Backend Layer

**Technologies:** Node.js and Express.

The backend provides API endpoints and coordinates application operations.

Responsibilities include:
- Receiving and validating HTTP requests.
- Applying application and business logic.
- Reading and writing application data.
- Coordinating supported external integrations.
- Handling errors and returning structured responses.
- Enforcing server-side authorization for protected operations.

The backend is responsible for enforcing permissions even when the frontend hides restricted controls.

## 5. Database Layer

**Technologies:** MongoDB and Mongoose.

MongoDB stores application data according to the implemented data models. Mongoose provides schema-based modeling and database interaction where used.

Potential data categories include:
- User profiles.
- Learning and skill information.
- Project or portfolio details.
- Assessment results.
- Other application-specific records.

The exact collections and schemas should be documented from the current backend models rather than inferred from feature names.

## 6. Authentication and Authorization

**Technology:** Firebase Authentication.

Firebase Authentication supports user authentication flows configured for the application.

The system should distinguish between:

- **Authentication:** Verifying who the user is.
- **Authorization:** Determining what the authenticated user is allowed to access.

Protected backend endpoints must validate identity and enforce appropriate permissions. Administrative access must not rely solely on client-side flags or values stored in browser storage.

## 7. AI Integration

**Technology:** Groq API, with deterministic local fallback logic where implemented.

The AI integration supports selected features such as mentoring, learning assistance, and profile-related recommendations.

A typical flow is:

1. The user submits a request.
2. The application validates the request.
3. The relevant AI-enabled component processes the input.
4. The configured AI service generates a response, or a supported fallback is used.
5. The application returns the result to the user.

AI responses should be treated as suggestions and validated where correctness is important. Private API credentials should remain on the server.

## 8. Coding Execution Environment

**Technologies:** Monaco Editor and a Docker-based JavaScript sandbox.

The editor allows users to write code in the browser. The configured execution service can run supported JavaScript code in an isolated container.

A conceptual execution flow:

1. The user writes code in the editor.
2. The frontend submits the code to the execution service.
3. The backend validates the request.
4. The sandbox executes the code under configured restrictions.
5. The service returns execution output or an error.
6. The frontend displays the result.

The execution environment should use appropriate isolation, resource limits, timeouts, and restrictions. Do not execute untrusted user code directly inside the main backend process.

## 9. External Integrations

### YouTube Data API
Supports educational video discovery where configured. Results depend on API access, quotas, and the application's filtering logic.

### Supabase
Supports configured storage-related functionality. The exact storage workflows depend on the application's implementation.

### Cloudflare Pages
Can support portfolio publishing where the corresponding publishing workflow is implemented and configured.

### GitHub
Provides repository or profile information for supported GitHub intelligence features. Access depends on the application's integration method and permissions.

## 10. Typical Request Flow

A typical authenticated application request follows this conceptual sequence:

1. A user interacts with the frontend.
2. The frontend sends a request to the appropriate API or configured service.
3. The application validates the input and identity where required.
4. The backend executes the relevant application logic.
5. The backend reads from or writes to the database or calls an external service as necessary.
6. The backend returns a response.
7. The frontend renders the result.

Some integrations may use a different flow; consult the corresponding implementation before documenting an endpoint or security boundary.

## 11. Deployment Considerations

A deployment may require configuration for:
- Frontend hosting.
- Backend hosting.
- MongoDB connectivity.
- Firebase Authentication.
- AI provider credentials.
- YouTube Data API access.
- Docker and the code execution service.
- Supabase storage.
- Portfolio publishing integration.

Only configure the integrations required for the features being deployed. Store secrets in the hosting provider's environment configuration and never commit production credentials to the repository.

## 12. Summary

The Smart Skill Hub architecture combines a React-based client, a Node.js and Express backend, MongoDB persistence, authentication, AI-assisted features, and selected external integrations.

Its modular structure helps separate the user interface, application logic, data storage, and specialized services, making the platform easier to maintain and extend.