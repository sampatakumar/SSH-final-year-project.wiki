<html><head></head><body><h1><span>API Documentation</span></h1><h2><span>1. Overview</span></h2><p><span>Smart Skill Hub (SSH) provides a REST API built with Node.js and Express 5.</span></p><p><span>The API connects the frontend to application services, including user profiles, skill evaluation, learning roadmaps, coding assessments, GitHub intelligence, EduTube, Smart Mentor, resume management, portfolio publishing, and analytics.</span></p><p><strong><span>Base URL for local development:</span></strong></p><pre><code><span>http://localhost:8000/api/v1</span></code></pre><p><span>The deployed base URL depends on the backend hosting configuration.</span></p><h2><span>2. API Conventions</span></h2>
Property | Description
-- | --
Architecture | REST API
Backend framework | Express 5
Data format | JSON for typical request and response bodies
API version prefix | /api/v1
Authentication | Firebase ID token using Bearer authentication for protected routes
Database | MongoDB
Error handling | Centralized API error handling

<p><span>Use the actual response body and server logs to diagnose a specific failure.</span></p><h2><span>7. Rate Limiting</span></h2><p><span>The backend README documents a configured limit of </span><strong><span>500 requests per 15-minute window per IP address</span></strong><span>.</span></p><p><span>The effective limit may differ by environment or configuration. Clients should avoid unnecessary retries and handle HTTP 429 responses gracefully.</span></p><h2><span>8. API Security</span></h2><p><span>The documented backend security controls include:</span></p><ul><li><p><span>Firebase token verification.</span></p></li><li><p><span>Server-side authorization checks.</span></p></li><li><p><span>User-data ownership isolation.</span></p></li><li><p><span>HTTP security headers through Helmet.</span></p></li><li><p><span>CORS configuration.</span></p></li><li><p><span>Request body-size limits.</span></p></li><li><p><span>Rate limiting.</span></p></li><li><p><span>Docker isolation for code execution.</span></p></li><li><p><span>Server-side storage of external service credentials.</span></p></li></ul><p><span>Do not trust user IDs or administrative roles supplied only by the client. Protected resources must be authorized by the backend.</span></p><h2><span>9. Testing the API</span></h2><p><span>Recommended workflow:</span></p><ol start="1"><li><p><span>Start MongoDB or configure a reachable MongoDB Atlas database.</span></p></li><li><p><span>Configure the backend environment variables.</span></p></li><li><p><span>Start the backend.</span></p></li><li><p><span>Call the health-check endpoint.</span></p></li><li><p><span>Test public endpoints where available.</span></p></li><li><p><span>Authenticate through the supported Firebase flow.</span></p></li><li><p><span>Test protected endpoints using a valid Bearer token.</span></p></li><li><p><span>Verify that users cannot access other users' private records.</span></p></li><li><p><span>Review the backend logs and automated tests when a request fails.</span></p></li></ol><p><span>The documented backend test command is:</span></p><pre><code><span>cd backend
npm test</span></code></pre><h2><span>10. Related Documentation</span></h2><ul><li><p><a href="https://github.com/sampatakumar/SSH-final-year-project"><span>Smart Skill Hub Repository</span></a></p></li><li><p><a href="https://github.com/sampatakumar/SSH-final-year-project/blob/main/backend/README.md"><span>Backend README</span></a></p></li><li><p><a><span>Installation and Setup</span></a></p></li><li><p><a><span>System Architecture</span></a></p></li><li><p><a><span>Security</span></a></p></li><li><p><a><span>Testing</span></a></p></li></ul><h2><span>11. Important Note</span></h2><p><span>This page is a high-level API reference derived from the project's documentation. It is not a guarantee that every listed endpoint is currently registered or behaves exactly as described.</span></p><p><span>For implementation-level accuracy, consult the current route definitions, controllers, middleware, validation schemas, and module-specific documentation in the backend source code.</span></p></body></html># API Documentation

## 1. Overview

Smart Skill Hub (SSH) provides a REST API built with Node.js and Express 5.

The API connects the frontend to application services, including user profiles, skill evaluation, learning roadmaps, coding assessments, GitHub intelligence, EduTube, Smart Mentor, resume management, portfolio publishing, and analytics.

**Base URL for local development:**

```text
http://localhost:8000/api/v1
```

The deployed base URL depends on the backend hosting configuration.

## 2. API Conventions

| Property | Description |
|---|---|
| Architecture | REST API |
| Backend framework | Express 5 |
| Data format | JSON for typical request and response bodies |
| API version prefix | `/api/v1` |
| Authentication | Firebase ID token using Bearer authentication for protected routes |
| Database | MongoDB |
| Error handling | Centralized API error handling |

The `API_PREFIX` environment variable controls the route prefix.

## 3. Authentication

Protected endpoints require a valid Firebase ID token in the HTTP `Authorization` header.

### Request Header

```http
Authorization: Bearer <FIREBASE_ID_TOKEN>
```

### Authentication Flow

1. The user signs in through the configured Firebase authentication flow.
2. The frontend obtains a Firebase ID token.
3. The frontend sends the token with requests to protected endpoints.
4. The backend verifies the token and its claims.
5. The backend associates the authenticated identity with the corresponding application user.
6. The request proceeds if the required authentication and authorization checks succeed.

**Important:** A Firebase ID token is not the same as a Firebase API key. Never expose private credentials or share another user's token.

## 4. API Endpoint Reference

The following endpoint groups are documented in the project README. Confirm exact routes, request parameters, and response schemas against the current backend implementation before integrating with them.

### 4.1 Health Check

**Base path:** `/api/v1/healthcheck`

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| GET | `/api/v1/healthcheck` | Checks the documented server and database health status. | None, according to the README |

A successful response indicates that the health-check handler completed. Verify the actual response format and whether database health is included in the current implementation.

### 4.2 Authentication and User Profile

**Base path:** `/api/v1/auth`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/auth/firebase/sign-in` | Synchronizes a Firebase user with the application database. |
| GET | `/api/v1/auth/me` | Retrieves the current authenticated user's profile. |
| PUT | `/api/v1/auth/profile` | Updates profile information. |
| PUT | `/api/v1/auth/sync-profile` | Synchronizes master profile fields. |
| GET | `/api/v1/auth/stats` | Retrieves user onboarding or statistics information. |

These routes are documented as authenticated endpoints. Check the implementation for the exact requirements of the Firebase sign-in synchronization flow.

### 4.3 Skill Profile

**Base path:** `/api/v1/skills`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/skills/profile` | Retrieves the user's skill profile. |
| POST | `/api/v1/skills/evaluate` | Re-evaluates or scores skills. |
| GET | `/api/v1/skills/history` | Retrieves skill progress history. |

The skill profile may combine self-reported skills and evidence obtained from supported resume, GitHub, and coding-assessment workflows.

### 4.4 Skill Gap Analysis

**Base path:** `/api/v1/gaps`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/gaps/target-roles` | Lists supported career-role benchmarks. |
| GET | `/api/v1/gaps/analysis` | Retrieves the current role's skill-gap analysis. |
| POST | `/api/v1/gaps/analyze` | Runs an analysis for a selected role. |

The analysis is intended to identify missing skills, proficiency gaps, and areas for improvement.

### 4.5 Learning Roadmap and Recommendations

**Base path:** `/api/v1/recommendations`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/recommendations/roadmap` | Retrieves the active learning roadmap. |
| POST | `/api/v1/recommendations/generate` | Generates a roadmap based on skill gaps. |

The generated roadmap may connect skill-development priorities with learning resources and coding exercises.

### 4.6 Coding Assessment

**Base path:** `/api/v1/coding`

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| GET | `/api/v1/coding/tasks` | Lists coding tasks. | None, according to the README |
| GET | `/api/v1/coding/tasks/:taskId` | Retrieves task details and sample tests. | None, according to the README |
| POST | `/api/v1/coding/submit` | Submits code for sandboxed execution. | Required |
| GET | `/api/v1/coding/submissions` | Lists the current user's submissions. | Required |
| GET | `/api/v1/coding/submissions/:id` | Retrieves submission details and test results. | Required |

The coding execution service uses the configured JavaScript sandbox.

**Security:** User-submitted code must be executed only within the intended isolated environment. Submission history and results must be scoped to the authenticated user.

### 4.7 GitHub Intelligence

**Base path:** `/api/v1/github`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/github/analysis` | Retrieves available repository analysis. |
| POST | `/api/v1/github/analyze` | Initiates repository analysis. |
| GET | `/api/v1/github/insights` | Retrieves repository-related recommendations. |
| POST | `/api/v1/github/sync` | Synchronizes supported repository information. |

These endpoints support repository intelligence features, subject to GitHub integration configuration and access permissions.

### 4.8 EduTube

**Base path:** `/api/v1/edutube`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/edutube/search` | Searches curated educational videos. |
| GET | `/api/v1/edutube/recommendations` | Retrieves learning recommendations. |
| GET | `/api/v1/edutube/history` | Retrieves watch history. |
| POST | `/api/v1/edutube/history` | Records a watched video. |
| GET | `/api/v1/edutube/saved` | Lists saved videos. |
| POST | `/api/v1/edutube/saved` | Saves a video. |
| DELETE | `/api/v1/edutube/saved/:videoId` | Removes a saved video. |
| GET | `/api/v1/edutube/playlists` | Lists user playlists. |
| POST | `/api/v1/edutube/playlists` | Creates a playlist. |
| GET | `/api/v1/edutube/playlists/:id` | Retrieves playlist details. |
| POST | `/api/v1/edutube/report` | Reports potentially misclassified content, as documented by the backend README. |

Most documented EduTube endpoints require authentication.

The backend README also documents video-classification checks at search and direct-video lookup. Confirm the relevant route and playback-gating implementation before relying on this behavior in another application.

### 4.9 Smart Mentor

**Base path:** `/api/v1/mentor`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/mentor/insights` | Retrieves proactive insights. |
| POST | `/api/v1/mentor/chat` | Submits a message and retrieves mentor guidance. |
| GET | `/api/v1/mentor/conversation` | Retrieves conversation history. |
| DELETE | `/api/v1/mentor/conversation` | Clears conversation history. |
| GET | `/api/v1/mentor/suggestions` | Retrieves suggested conversation prompts. |

The mentor can use available user-profile, skill-gap, repository, and coding-assessment information to provide contextual guidance.

AI requests depend on the configured provider. The documented implementation includes a local fallback for supported mentor operations.

### 4.10 Resume Management

**Base path:** `/api/v1/resumes`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/resumes/` | Lists the user's resumes. |
| POST | `/api/v1/resumes/` | Creates a resume record. |
| GET | `/api/v1/resumes/:id` | Retrieves a resume. |
| PUT | `/api/v1/resumes/:id` | Updates a resume. |
| DELETE | `/api/v1/resumes/:id` | Deletes a resume. |
| POST | `/api/v1/resumes/upload` | Uploads and parses a supported resume document. |
| POST | `/api/v1/resumes/tailor` | Tailors a resume against a job description. |

Resume processing may use document extraction, OCR, AI assistance, and configured storage integrations.

Uploaded documents and resume records must be protected by authentication, validation, and ownership checks.

### 4.11 Portfolio

**Base path:** `/api/v1/portfolio`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/portfolio/generate` | Generates a static portfolio bundle. |
| POST | `/api/v1/portfolio/deploy` | Initiates portfolio publishing. |
| GET | `/api/v1/portfolio/status/:id` | Retrieves deployment status. |

Publishing depends on the configured deployment integration and appropriate Cloudflare credentials.

### 4.12 Analytics and Administration

**Analytics base path:** `/api/v1/analytics`

**Administration base path:** `/api/v1/admin`

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | `/api/v1/analytics/personal` | Retrieves personal developer metrics. | Authenticated user |
| GET | `/api/v1/admin/stats` | Retrieves platform-level statistics. | Authorized administrator |
| GET | `/api/v1/admin/users` | Lists platform users. | Authorized administrator |

Administrative endpoints must enforce server-side role checks.

## 5. Making API Requests

Use an HTTP client such as `fetch`, Axios, or an API testing tool to call the documented endpoints.

### Example: Retrieve the Current User

```javascript
const response = await fetch(
  "http://localhost:8000/api/v1/auth/me",
  {
    method: "GET",
    headers: {
      Authorization: `Bearer ${firebaseIdToken}`,
      Accept: "application/json",
    },
  }
);

if (!response.ok) {
  throw new Error(`Request failed: ${response.status}`);
}

const user = await response.json();
console.log(user);
```

In this example, `firebaseIdToken` represents a valid token obtained through the application's configured Firebase authentication flow.

The response structure depends on the endpoint implementation.

### Example: Retrieve Coding Tasks

```javascript
const response = await fetch(
  "http://localhost:8000/api/v1/coding/tasks"
);

if (!response.ok) {
  throw new Error(`Request failed: ${response.status}`);
}

const tasks = await response.json();
console.log(tasks);
```

This example follows the public-access behavior documented for the coding task listing. Confirm the actual route configuration before using it.

## 6. Error Handling

The backend README documents centralized error handling through an application error handler.

A documented example of the error envelope is:

```json
{
  "statusCode": 400,
  "data": null,
  "message": "Validation Error description",
  "success": false,
  "errors": []
}
```

This is an illustrative schema; individual endpoints and error handlers may differ.

### Common HTTP Status Codes

| Status | General meaning |
|---|---|
| 400 | The request contains invalid input. |
| 401 | Authentication is missing or invalid. |
| 403 | The request is forbidden. |
| 404 | The requested resource was not found or is not accessible. |
| 429 | A rate limit has been reached. |
| 500 | An unexpected server error occurred. |

Use the actual response body and server logs to diagnose a specific failure.

## 7. Rate Limiting

The backend README documents a configured limit of **500 requests per 15-minute window per IP address**.

The effective limit may differ by environment or configuration. Clients should avoid unnecessary retries and handle HTTP 429 responses gracefully.

## 8. API Security

The documented backend security controls include:

- Firebase token verification.
- Server-side authorization checks.
- User-data ownership isolation.
- HTTP security headers through Helmet.
- CORS configuration.
- Request body-size limits.
- Rate limiting.
- Docker isolation for code execution.
- Server-side storage of external service credentials.

Do not trust user IDs or administrative roles supplied only by the client. Protected resources must be authorized by the backend.

## 9. Testing the API

Recommended workflow:

1. Start MongoDB or configure a reachable MongoDB Atlas database.
2. Configure the backend environment variables.
3. Start the backend.
4. Call the health-check endpoint.
5. Test public endpoints where available.
6. Authenticate through the supported Firebase flow.
7. Test protected endpoints using a valid Bearer token.
8. Verify that users cannot access other users' private records.
9. Review the backend logs and automated tests when a request fails.

The documented backend test command is:

```bash
cd backend
npm test
```

## 10. Related Documentation

- [[Smart Skill Hub Repository](https://github.com/sampatakumar/SSH-final-year-project)](https://github.com/sampatakumar/SSH-final-year-project)
- [[Backend README](https://github.com/sampatakumar/SSH-final-year-project/blob/main/backend/README.md)](https://github.com/sampatakumar/SSH-final-year-project/blob/main/backend/README.md)
- [Installation and Setup](Installation-and-Setup)
- [System Architecture](System-Architecture)
- [Security](Security)
- [Testing](Testing)

## 11. Important Note

This page is a high-level API reference derived from the project's documentation. It is not a guarantee that every listed endpoint is currently registered or behaves exactly as described.

For implementation-level accuracy, consult the current route definitions, controllers, middleware, validation schemas, and module-specific documentation in the backend source code.