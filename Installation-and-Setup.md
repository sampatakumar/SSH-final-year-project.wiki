<html><head></head><body><h1><span>Installation and Setup</span></h1><h2><span>1. Introduction</span></h2><p><span>This guide explains how to configure and run Smart Skill Hub (SSH) in a local development environment.</span></p><p><span>The project consists of a React and TypeScript frontend, a Node.js and Express backend, a MongoDB database, and optional integrations for authentication, AI services, educational video discovery, file storage, and sandboxed code execution.</span></p><p><span>Follow the steps in order. Some features require additional configuration before they can be used.</span></p><h2><span>2. Prerequisites</span></h2><p><span>Install or configure the following tools before starting.</span></p>
Requirement | Purpose
-- | --
Node.js 18 or later | Runs the frontend tooling and backend application.
npm 9 or later | Installs project dependencies and runs scripts.
Git | Clones the repository and manages source-code changes.
MongoDB or MongoDB Atlas | Stores application data.
Firebase project | Configures authentication.
Docker | Runs the isolated coding sandbox when required.

<p><span>Run each command from the appropriate project directory. The available scripts may vary with the current repository version.</span></p><h2><span>15. Further Documentation</span></h2><p><span>For additional implementation details, consult:</span></p><ul><li><p><a href="https://github.com/sampatakumar/SSH-final-year-project"><span>Project Repository</span></a></p></li><li><p><a href="https://nodejs.org/docs/latest/api/"><span>Node.js Documentation</span></a></p></li><li><p><a href="https://docs.npmjs.com/"><span>npm Documentation</span></a></p></li><li><p><a href="https://www.mongodb.com/docs/"><span>MongoDB Documentation</span></a></p></li><li><p><a href="https://firebase.google.com/docs"><span>Firebase Documentation</span></a></p></li><li><p><a href="https://docs.docker.com/"><span>Docker Documentation</span></a></p></li></ul><h2><span>16. Conclusion</span></h2><p><span>Following this guide provides the foundation for running Smart Skill Hub in a local development environment.</span></p><p><span>Successful setup depends on correct dependency installation, database connectivity, authentication configuration, environment variables, and any external integrations required by the selected features.</span></p></body></html># Installation and Setup

## 1. Introduction

This guide explains how to configure and run Smart Skill Hub (SSH) in a local development environment.

The project consists of a React and TypeScript frontend, a Node.js and Express backend, a MongoDB database, and optional integrations for authentication, AI services, educational video discovery, file storage, and sandboxed code execution.

Follow the steps in order. Some features require additional configuration before they can be used.

## 2. Prerequisites

Install or configure the following tools before starting.

| Requirement | Purpose |
|---|---|
| Node.js 18 or later | Runs the frontend tooling and backend application. |
| npm 9 or later | Installs project dependencies and runs scripts. |
| Git | Clones the repository and manages source-code changes. |
| MongoDB or MongoDB Atlas | Stores application data. |
| Firebase project | Configures authentication. |
| Docker | Runs the isolated coding sandbox when required. |

Additional accounts or credentials may be needed for Groq, YouTube Data API, Supabase, GitHub OAuth, and Cloudflare Pages.

Check the repository's `package.json` files and environment templates for the precise requirements of the current version.

## 3. Clone the Repository

Open a terminal and run:

```bash
git clone https://github.com/sampatakumar/SSH-final-year-project.git
cd SSH-final-year-project
```

Inspect the repository structure:

```bash
ls
```

The project should contain the frontend and backend directories, along with the root README and other project configuration files.

If the directory names differ in your checked-out version, follow the actual repository structure.

## 4. Configure the Backend

Navigate to the backend directory:

```bash
cd backend
```

Install the backend dependencies:

```bash
npm install
```

Create a local environment file from the provided template:

```bash
cp .env.example .env
```

Open `.env` in a text editor and configure the required values.

### Important backend settings

| Variable | Purpose |
|---|---|
| `PORT` | Port on which the backend listens. |
| `NODE_ENV` | Runtime environment, such as development or production. |
| `API_PREFIX` | API route prefix, documented as `/api/v1`. |
| `MONGODB_URI` | MongoDB connection string. |
| `FIREBASE_PROJECT_ID` | Firebase project identifier used for authentication verification. |
| `GROQ_API_KEY` | Enables configured Groq-powered AI functionality. |
| `GROQ_MODEL` | Selects the configured AI model. |
| `YOUTUBE_API_KEY` | Enables YouTube Data API functionality. |
| `SUPABASE_URL` | Supabase project URL. |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-side storage service credential. |
| `SUPABASE_STORAGE_BUCKET` | Storage bucket used by the application. |
| `GITHUB_CLIENT_ID` | Optional GitHub OAuth application identifier. |
| `GITHUB_CLIENT_SECRET` | Optional GitHub OAuth secret. |
| `CF_ACCOUNT_ID` | Optional Cloudflare account identifier. |
| `CF_API_TOKEN` | Optional Cloudflare publishing credential. |

Refer to `backend/.env.example` for the complete list of supported variables.

**Security:** Never commit `.env` files or real credentials to GitHub. Keep server-side secrets private, especially the Supabase service-role key, OAuth secrets, and API tokens.

## 5. Configure MongoDB

Smart Skill Hub uses MongoDB for application data.

You can use either a local MongoDB instance or a configured MongoDB Atlas cluster.

For a local instance, the connection string may resemble:

```env
MONGODB_URI=mongodb://localhost:27017/smartskillhub
```

For MongoDB Atlas, use the connection string provided by your Atlas deployment.

Before starting the backend:

1. Confirm the database service is available.
2. Verify the connection string in `backend/.env`.
3. Ensure network access and database permissions are configured correctly.
4. Start the backend and inspect the logs for connection errors.

Do not assume the database is connected simply because the application starts.

## 6. Configure Firebase Authentication

1. Create or open the Firebase project used by your application.
2. Configure the authentication providers supported by the current frontend.
3. Register the web application in Firebase if necessary.
4. Copy the appropriate configuration values into `frontend/.env`.
5. Configure the matching project identifier in the backend environment.
6. Verify that frontend authentication and backend token verification use the same Firebase project.

Use the variable names provided by `frontend/.env.example` and `backend/.env.example`.

## 7. Configure the Frontend

Open a second terminal from the project root and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create the frontend environment file:

```bash
cp .env.example .env
```

Configure the variables listed in `frontend/.env.example`.

Typical settings include:

| Variable | Purpose |
|---|---|
| `VITE_API_URL` | Backend API base URL, commonly `http://localhost:8000/api/v1` for local development. |
| `VITE_FIREBASE_API_KEY` | Firebase web application API key. |
| `VITE_FIREBASE_AUTH_DOMAIN` | Firebase authentication domain. |
| `VITE_FIREBASE_PROJECT_ID` | Firebase project identifier. |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | Firebase messaging sender identifier. |
| `VITE_FIREBASE_APP_ID` | Firebase web application identifier. |
| `VITE_FIREBASE_MEASUREMENT_ID` | Optional Firebase Analytics measurement identifier. |

Only use variable names supported by the current frontend configuration.

Remember that Vite exposes variables prefixed with `VITE_` to frontend code. Never place private server-side credentials in frontend environment variables.

## 8. Start the Backend

In the backend terminal:

```bash
cd backend
npm run dev
```

The documented local backend address is:

```text
http://localhost:8000
```

The API prefix is documented as `/api/v1`.

Check the terminal output for startup errors, database connection problems, or missing configuration values.

If `npm run dev` is unavailable, inspect the scripts section of `backend/package.json` and use the development command defined there.

## 9. Start the Frontend

In another terminal:

```bash
cd frontend
npm run dev
```

The documented Vite development address is:

```text
http://localhost:5173
```

Open the address printed by Vite in your browser.

Keep the backend running while testing features that depend on its API.

## 10. Configure the Coding Sandbox

The coding assessment feature uses a Docker-based JavaScript execution environment.

If you want to use this feature locally:

1. Install Docker using the official documentation for your operating system.
2. Start the Docker service.
3. Verify that Docker is available:

```bash
docker --version
docker info
```

4. Review the coding sandbox setup in the backend README and its configuration files.
5. Follow the project's documented procedure for building and running the execution environment.
6. Test code execution and verify that resource limits and isolation controls are applied.

Docker is not a substitute for application-level authorization. Never expose an unrestricted Docker daemon to untrusted users.

If Docker is unavailable, other application features may still work, but sandbox-dependent functionality may fail.

## 11. Configure Optional Integrations

Some features depend on external services.

| Integration | Required configuration |
|---|---|
| Groq AI | API key and supported model configuration. |
| YouTube Data API | Google Cloud project and API key. |
| Supabase Storage | Project URL, service credentials, and bucket configuration. |
| GitHub OAuth | OAuth application credentials and callback configuration. |
| Cloudflare Pages | Account details and an appropriately scoped API token. |

Configure only the integrations you intend to test.

If the AI service is unavailable, the documented Smart Mentor implementation includes a local rule-based fallback. Other integrations may require valid credentials to function.

## 12. Verify the Installation

After configuring the project, check the following:

- [ ] Frontend dependencies install successfully.
- [ ] Backend dependencies install successfully.
- [ ] MongoDB is reachable.
- [ ] Frontend environment variables are configured.
- [ ] Backend environment variables are configured.
- [ ] Firebase authentication is configured.
- [ ] Backend starts without critical errors.
- [ ] Frontend starts without critical errors.
- [ ] The frontend can communicate with the backend.
- [ ] Required external services are configured.
- [ ] Docker sandbox execution works if that feature is being tested.

## 13. Common Setup Problems

### MongoDB connection failure

**Possible causes:**
- MongoDB is not running.
- The connection string is incorrect.
- Network access is blocked.
- Database credentials are invalid.

**Recommended action:** Check the database service, connection string, and backend logs.

### Frontend cannot reach the backend

**Possible causes:**
- The backend is not running.
- `VITE_API_URL` is incorrect.
- The frontend and backend ports differ.
- CORS configuration does not permit the frontend origin.

**Recommended action:** Verify the backend address and API prefix, then inspect the browser console and backend logs.

### Authentication errors

**Possible causes:**
- Incorrect Firebase configuration.
- Frontend and backend use different Firebase projects.
- Authentication providers are not enabled.
- The backend rejects an invalid or expired token.

**Recommended action:** Verify the Firebase project settings and backend authentication configuration.

### AI requests fail

**Possible causes:**
- The API key is missing or invalid.
- The selected model is unavailable.
- The provider returns a rate-limit or network error.

**Recommended action:** Check the backend environment and logs. Confirm whether the local fallback is operating as expected.

### Docker execution fails

**Possible causes:**
- Docker is not running.
- The required image has not been built.
- The backend cannot access the Docker daemon.
- The sandbox configuration is invalid.

**Recommended action:** Check Docker status and follow the coding module's setup instructions.

## 14. Useful Commands

| Task | Command |
|---|---|
| Install frontend dependencies | `cd frontend && npm install` |
| Start frontend development server | `cd frontend && npm run dev` |
| Build frontend | `cd frontend && npm run build` |
| Install backend dependencies | `cd backend && npm install` |
| Start backend development server | `cd backend && npm run dev` |
| Run backend tests | `cd backend && npm test` |
| Run frontend tests | `cd frontend && npm test` |

Run each command from the appropriate project directory. The available scripts may vary with the current repository version.

## 15. Further Documentation

For additional implementation details, consult:

- [[Project Repository](https://github.com/sampatakumar/SSH-final-year-project)](https://github.com/sampatakumar/SSH-final-year-project)
- [[Node.js Documentation](https://nodejs.org/docs/latest/api/)](https://nodejs.org/docs/latest/api/)
- [[npm Documentation](https://docs.npmjs.com/)](https://docs.npmjs.com/)
- [[MongoDB Documentation](https://www.mongodb.com/docs/)](https://www.mongodb.com/docs/)
- [[Firebase Documentation](https://firebase.google.com/docs)](https://firebase.google.com/docs)
- [[Docker Documentation](https://docs.docker.com/)](https://docs.docker.com/)

## 16. Conclusion

Following this guide provides the foundation for running Smart Skill Hub in a local development environment.

Successful setup depends on correct dependency installation, database connectivity, authentication configuration, environment variables, and any external integrations required by the selected features.