# DevPilot

Connect GitHub, index any repository, and chat with your codebase using retrieval-augmented generation (RAG) answers, streaming responses, and source citations.

## What It Does

1. **GitHub OAuth Sign-In & Encrypted Token Storage**
   - Authenticates users via GitHub OAuth2 (`read:user`, `repo`) using HTTP session cookies (`DEVPILOT_SESSION`) and encrypts the GitHub access token at rest using Spring Security `TextEncryptor`.
2. **Repository Sync**
   - Fetches and syncs the user's GitHub repositories (public and private) into PostgreSQL, tracking default branch, language, and indexing state (`PENDING`, `INDEXING`, `READY`, `FAILED`).
3. **Asynchronous Code Indexing & Vector Storage**
   - Fetches the repository file tree from GitHub on a background executor (`indexingExecutor`), filters eligible source/config/doc files (skipping directories like `node_modules`, `.git`, `target`, `.next`, lockfiles, dotfiles, and files over `app.indexing.max-file-bytes`), splits code into token-based chunks with `filePath` and `language` metadata, and stores embeddings in **PgVector** while reporting live file/chunk progress.
4. **RAG Codebase Chat with Streaming & Citations**
   - Creates persistent chat sessions per indexed repository, retrieves the top 8 semantically matching code chunks (`TOP_K_CHUNKS = 8`) filtered by `repoId`, prompts OpenAI to answer strictly from the retrieved context, and streams tokens to the Next.js UI over Server-Sent Events (`text/event-stream`) alongside source file citations.

## Tech Stack

- **Backend:** Java 21, Spring Boot 4.1.0, Spring Security (GitHub OAuth2), Spring Data JPA, Spring AI 2.0.0 (OpenAI chat/embeddings + PgVector store)
- **Frontend:** Next.js 16.2.12, React 19.2.4, TypeScript, Tailwind CSS v4, TanStack React Query, Streamdown
- **Database:** PostgreSQL 16 with `pgvector` (`docker-compose.yml`)

## Project Structure

```text
.
├── backend/                  # Spring Boot REST & SSE API
│   ├── pom.xml
│   └── src/main/java/devPilot/backend/
│       ├── config/           # App, CORS, Crypto, and Security configuration
│       ├── controllers/      # Auth, Repo, and Chat endpoints
│       ├── dto/              # Request/response payloads
│       ├── entity/           # JPA entities (User, Repository, ChatSession, ChatMessage)
│       ├── repository/       # Spring Data JPA repositories
│       ├── security/         # GitHub OAuth2 user service & principal helpers
│       └── services/         # GitHub client, indexing/chunking, RAG retrieval & streaming
├── client/                   # Next.js frontend application
│   ├── app/                  # App Router pages (/, /login, /auth/callback, /dashboard, /chat/[repoId])
│   ├── components/           # Chat, dashboard, layout, and UI components
│   ├── hooks/                # React Query & auth/chat/repo hooks
│   └── lib/                  # API client, SSE streaming, query keys
├── docker/postgres/          # Postgres extension initialization SQL
└── docker-compose.yml        # PostgreSQL + pgvector container
```

## Prerequisites

- **Java 21** (Maven Wrapper `mvnw` / `mvnw.cmd` is included in `backend/`)
- **Node.js & npm**
- **Docker** (for PostgreSQL + `pgvector`)
- A **GitHub OAuth App** (callback URL: `http://localhost:8080/login/oauth2/code/github`)
- An **OpenAI API key**

## Configuration

### 1. Backend (`backend/src/main/resources/application.properties`)

`backend/src/main/resources/application.properties` is gitignored. Create it with your local settings and credentials:

```properties
server.port=8080
server.servlet.session.cookie.name=DEVPILOT_SESSION

# PostgreSQL (matches docker-compose.yml)
spring.datasource.url=jdbc:postgresql://localhost:5433/devpilot
spring.datasource.username=postgres
spring.datasource.password=postgres
spring.jpa.hibernate.ddl-auto=update

# GitHub OAuth2
spring.security.oauth2.client.registration.github.client-id=YOUR_GITHUB_CLIENT_ID
spring.security.oauth2.client.registration.github.client-secret=YOUR_GITHUB_CLIENT_SECRET
spring.security.oauth2.client.registration.github.scope=read:user,repo

# Spring AI / OpenAI & PgVector
spring.ai.openai.api-key=YOUR_OPENAI_API_KEY
spring.ai.vectorstore.pgvector.initialize-schema=true

# App settings
app.frontend-url=http://localhost:3000
app.cors.allowed-origins=http://localhost:3000
app.token-encryptor-password=CHANGE_ME_STRONG_PASSWORD
app.token-encryptor-salt=deadbeefcafebabe

# Optional indexing & GitHub rate-limit tuning (defaults shown)
# app.github.api-delay-ms=50
# app.indexing.chunk-size=800
# app.indexing.max-file-bytes=102400
```

> **Note:** `app.token-encryptor-salt` is passed to Spring Security's `Encryptors.text(password, salt)` and must be a valid hex-encoded string.

### 2. Frontend (`client/.env.local`)

By default, the client targets `http://localhost:8080`. To override it, create `client/.env.local`:

```env
NEXT_PUBLIC_API_BASE_URL=http://localhost:8080
```

## Running Locally

### 1. Start PostgreSQL with pgvector

```bash
docker compose up -d
```

This starts `devpilot-postgres` on `localhost:5433` (database `devpilot`, user `postgres`, password `postgres`) and enables the `vector`, `hstore`, and `uuid-ossp` extensions.

### 2. Start the Backend

```bash
cd backend
# macOS / Linux
./mvnw spring-boot:run

# Windows (PowerShell / CMD)
.\mvnw.cmd spring-boot:run
```

### 3. Start the Frontend

```bash
cd client
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## API Overview

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/auth/login-url` | Returns the GitHub OAuth2 login path |
| `GET` | `/api/auth/me` | Returns the authenticated user |
| `POST` | `/api/auth/logout` | Clears the session and `DEVPILOT_SESSION` cookie |
| `GET` | `/api/repos?refresh=true` | Lists (and optionally syncs) GitHub repositories |
| `GET` | `/api/repos/{id}` | Gets repository details |
| `POST` | `/api/repos/{id}/index` | Starts asynchronous repository indexing |
| `GET` | `/api/repos/{id}/status` | Polls indexing progress and chunk count |
| `POST` | `/api/chat/sessions` | Creates a chat session for a repository |
| `GET` | `/api/chat/sessions?repositoryId={id}` | Lists chat sessions for a repository |
| `GET` | `/api/chat/sessions/{id}` | Retrieves messages for a chat session |
| `POST` | `/api/chat/sessions/{id}/messages` | Streams an AI response (`text/event-stream`) with citations |
