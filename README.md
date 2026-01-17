# Terragon

> **Snapshot notice (January 16, 2026):** This repository is an open-source snapshot of Terragon at the time of shutdown. It is provided **as-is**, with no guarantees of maintenance, support, or completeness.

![Terragon](https://cdn.terragonlabs.com/dashboard-beRp.png)

Delegate work to coding agents in the cloud.

For trademark use, see `TRADEMARKS.md`.

## Features

- **Multi-Agent Support**: Use multiple coding agents, including [Claude Code](https://www.anthropic.com/products/claude-code), [OpenAI Codex](https://github.com/openai/codex), [Amp](https://ampcode.com/), and [Gemini](https://github.com/google-gemini/gemini-cli). Easily add support for more agents as needed.
- **Sandbox Isolation**: Each agent runs in an isolated sandbox container with its own copy of the repository. Agents can read files, make changes, and run tests without affecting other concurrent tasks or your local environment.
- **Seamless Git Workflow**: Tasks are automatically assigned unique branches, and agent work is checkpointed and pushed to GitHub with AI-generated commits and Pull Requests. The git workflow can be disabled as needed for maximum flexibility.
- **Local Handoff & MCP**: The `terry` CLI tool enables easy local task takeover and continuation. It also includes an MCP server for managing and creating tasks from MCP-compatible clients (e.g., Cursor, Claude Code).
- **BYO Subscription & API Keys**: Use your existing Claude or ChatGPT subscriptions to power coding agents, or configure Terragon with your own API keys.
- **Automations**: Create recurring tasks or event-triggered workflows (e.g., on new issues or pull requests) to automate repetitive development tasks.
- **Integrates with Existing Workflows**: @-mention Terragon tools like Slack or GitHub to kick off tasks directly where context already exists.
- **Real-time Management**: Task status and agent progress stream to your browser in real-time. Browser notifications keep you informed when tasks complete.

## Prerequisites

- **Node.js**: v20 or higher
- **pnpm**: v10.14.0 or higher
- **Docker**: Required for local development (PostgreSQL, Redis containers)
- **Stripe CLI**: Required for local webhook forwarding used in development

Install Stripe CLI via Homebrew (macOS):

```bash
brew install stripe/stripe-cli/stripe
```

## Setup

1. **Install dependencies**

```bash
pnpm install
```

2. **Environment Configuration**

Copy the example environment files and configure them with your credentials:

```bash
# Development environment
cp packages/dev-env/.env.example packages/dev-env/.env.development.local
# Main application
cp apps/www/.env.example apps/www/.env.development.local
# WebSocket service
cp apps/broadcast/.env.example apps/broadcast/.env
# Shared packages
cp packages/shared/.env.example packages/shared/.env.development.local
```

For each of these files, update the required variables with your credentials. A lot of these variables have development defaults but there are a few that require your own credentials / setup:

- A local tunnel for sandboxes to communicate with your local environment (Eg. ngrok, cloudflare tunnel, etc.)
- AI Provider API Keys (Task naming & Commit messages)
- Sandbox Provider
- GitHub App (For Auth)
- R2 (For Image, Attachments Storage)
- Slack App (For Slack Integration, optional)

3. **Push database schema**

Update the local database schema with the following command: (Whenever you make a change to the db schema, you'll need to run this command to push the schema to the development db.)

```bash
pnpm -C packages/shared drizzle-kit-push-dev
```

4. **Start development servers**

```bash
pnpm dev
```

This will start all the relevant services for development.

- Ensure postgres and redis are running
- Local tunnel
- Main app (`apps/www`) on port 3000
- WebSocket service (`apps/broadcast`)
- Docs site (`apps/docs`) on port 3001

## Architecture

Terragon is an AI-powered coding assistant platform that allows users to delegate coding work to multiple AI agents operating in parallel within isolated cloud sandboxes. Below is a comprehensive overview of how the system works.

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           FRONTEND LAYER                                 │
│   apps/www (Next.js 15)  |  apps/docs  |  apps/cli  |  apps/broadcast   │
└─────────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────────┐
│                        ORCHESTRATION LAYER                               │
│       State Machine (xstate)  |  Thread Management  |  Agent Machine    │
└─────────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────────┐
│                     SANDBOX ABSTRACTION LAYER                            │
│          E2B  |  Daytona  |  Docker  |  Daemon Communication            │
└─────────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────────┐
│                   REMOTE SANDBOX ENVIRONMENTS                            │
│       Isolated Node.js/bash environments with full repository copies    │
└─────────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────────┐
│                         EXTERNAL SERVICES                                │
│      PostgreSQL  |  Redis  |  GitHub  |  Stripe  |  Cloudflare R2      │
└─────────────────────────────────────────────────────────────────────────┘
```

### Monorepo Structure

The codebase is organized as a monorepo using pnpm workspaces and Turborepo:

#### Applications (`apps/`)

| App | Description |
|-----|-------------|
| `apps/www` | Main web application (Next.js 15) - User authentication, task management UI, real-time chat interface, webhook processing |
| `apps/broadcast` | WebSocket service (PartyKit) - Broadcasts live updates for sandbox status, agent messages, and task progress |
| `apps/cli` | Terry CLI tool (Ink) - Commands for auth, task creation, pulling tasks locally, and MCP server |
| `apps/docs` | Documentation site (Fumadocs + Next.js) - Setup guides and feature documentation |

#### Packages (`packages/`)

| Package | Description |
|---------|-------------|
| `@terragon/shared` | Core data & business logic - Drizzle ORM schemas, GitHub integration, feature flags, thread utilities |
| `@terragon/daemon` | Sandbox agent runtime - Runs inside sandboxes, spawns agent processes, captures output, handles socket communication |
| `@terragon/sandbox` | Multi-provider sandbox abstraction - Lifecycle management for E2B, Docker, and Daytona providers |
| `@terragon/agent` | Agent type definitions - Model configs, tool call normalization across different AI providers |
| `@terragon/mcp-server` | Model Context Protocol server - Tools for follow-up task suggestions and plan mode operations |
| `@terragon/r2` | Cloudflare R2 storage - Image and attachment storage |
| `@terragon/env` | Environment configuration management |
| `@terragon/types` | Shared TypeScript type definitions |
| `@terragon/utils` | Common utility functions |
| `@terragon/bundled` | Pre-bundled daemon and MCP-server for deployment |
| `@terragon/transactional` | React Email templates for transactional emails |
| `@terragon/sandbox-image` | Custom sandbox image building |
| `@terragon/dev-env` | Docker Compose setup for local development |

### Technology Stack

#### Frontend
- **Framework**: Next.js 15.4.5 (App Router), React 19.1.0
- **Styling**: Tailwind CSS v4
- **State Management**: Jotai, TanStack React Query
- **UI Components**: Radix UI + shadcn/ui
- **Real-time**: PartySocket (WebSocket client)
- **Rich Text Editor**: TipTap v2.14.0 (slash commands, mentions, image uploads)
- **Terminal UI**: XTerm.js (browser-based terminal)
- **CLI UI**: Ink (terminal-based interactive CLI)
- **Build Tool**: Turborepo

#### Backend & Data
- **Database**: PostgreSQL 16 + Drizzle ORM v0.43.1
- **Cache/Rate Limiting**: Redis + @upstash/ratelimit
- **Authentication**: Better Auth 1.3.25 (GitHub OAuth, Claude OAuth, magic-link)
- **API Communication**: ORPC (type-safe RPC for CLI), Server Actions, REST (webhooks)

#### AI & Agent Orchestration
- **Claude Integration**: @anthropic-ai/sdk v0.52.0
- **AI SDK**: Vercel AI SDK v5.0.59 (streaming, tool use)
- **OpenAI Integration**: @ai-sdk/openai (commit messages, Codex)
- **Sandbox Providers**: E2B, Daytona, Docker
- **GitHub Integration**: Octokit v5.0.2

### Data Flow: Task Execution

Here's how a task flows through the system from creation to completion:

```
User (Web/CLI/Slack/GitHub)
           ↓
┌──────────────────────────────────────────────────────────────────────┐
│ 1. TASK CREATION                                                      │
│    • Terry API / Server Action receives request                       │
│    • Create Thread, ThreadChat, Sandbox records in PostgreSQL         │
│    • Add to task queue with state = "queued"                         │
│    • Apply rate limiting and concurrency checks                       │
└──────────────────────────────────────────────────────────────────────┘
           ↓
┌──────────────────────────────────────────────────────────────────────┐
│ 2. SANDBOX PROVISIONING                                               │
│    • E2B/Daytona/Docker API creates isolated environment             │
│    • Clone repository into sandbox                                    │
│    • Inject environment variables                                     │
│    • Download daemon + MCP-server bundles                            │
└──────────────────────────────────────────────────────────────────────┘
           ↓
┌──────────────────────────────────────────────────────────────────────┐
│ 3. DAEMON STARTUP (inside sandbox)                                    │
│    • Load MCP configuration                                           │
│    • Establish Unix socket/HTTP connection back to server            │
│    • Wait for task messages                                           │
│    • State transition: queued → booting → working                    │
└──────────────────────────────────────────────────────────────────────┘
           ↓
┌──────────────────────────────────────────────────────────────────────┐
│ 4. AGENT EXECUTION                                                    │
│    • Spawn Claude/Gemini/Codex process with task context             │
│    • Agent reads files, makes edits, runs tests                      │
│    • Tool calls captured and normalized across providers             │
│    • Output streamed back via daemon socket                          │
└──────────────────────────────────────────────────────────────────────┘
           ↓
┌──────────────────────────────────────────────────────────────────────┐
│ 5. GIT WORKFLOW                                                       │
│    • Create feature branch from unique task ID                       │
│    • Commit changes with AI-generated message (OpenAI)               │
│    • Push to GitHub                                                   │
│    • Create PR with AI-generated description                         │
│    • Set up webhooks for status monitoring                           │
└──────────────────────────────────────────────────────────────────────┘
           ↓
┌──────────────────────────────────────────────────────────────────────┐
│ 6. REAL-TIME BROADCAST                                                │
│    • PartyKit notifies all connected clients via WebSocket           │
│    • Browser UI updates live with progress                           │
│    • Browser notification on completion                              │
└──────────────────────────────────────────────────────────────────────┘
           ↓
┌──────────────────────────────────────────────────────────────────────┐
│ 7. COMPLETION                                                         │
│    • Sandbox hibernated or cleaned up                                │
│    • Thread marked complete                                           │
│    • PR status polling continues for check updates                   │
└──────────────────────────────────────────────────────────────────────┘
```

### Key Architectural Patterns

#### State Machine-Based Task Lifecycle
Tasks progress through well-defined states managed by xstate:
- `queued` → `booting` → `working` → `done` / `error`
- Supports pause, resume, retry, and archive operations

#### Multi-Provider Sandbox Abstraction
The `@terragon/sandbox` package provides a unified interface for different sandbox providers:
- **E2B**: Primary production provider (cloud-based)
- **Docker**: Local development and testing
- **Daytona**: Alternative cloud provider (feature-flagged)

#### Agent Normalization Layer
Different AI agents use different tool naming conventions. The `@terragon/agent` package normalizes tool calls across:
- Claude Code (native format)
- Gemini CLI
- OpenAI Codex
- Amp
- OpenCode

#### Real-Time Architecture
- **PartyKit**: WebSocket broadcasting for live updates
- **Unix Sockets**: Daemon-to-server communication within sandboxes
- **Message Buffering**: Batching in daemon for efficiency

### Database Schema (Key Tables)

| Table | Purpose |
|-------|---------|
| `user` | User accounts with auth, roles, and credits |
| `thread` | Chat sessions with sandbox & GitHub info |
| `threadChat` | Individual agent chats within threads |
| `environment` | Repository configurations with env vars |
| `githubPR` | PR tracking with status polling |
| `userFlags` | Feature flags for A/B testing |
| `automation` | Scheduled/event-triggered workflows |
| `agentProviderCredentials` | Stored credentials for Gemini, Amp, OpenAI |

### Deployment Architecture

| Service | Platform | Purpose |
|---------|----------|---------|
| Frontend | Vercel | Next.js app (port 3000) |
| Documentation | Vercel | Docs site (port 3001) |
| Real-time | PartyKit | WebSocket infrastructure |
| Cron Jobs | Vercel | Task queue processing, automations, stale task recovery |
| Sandboxes | E2B/Daytona | Remote code execution environments |
| Database | PostgreSQL 16 | Primary data storage |
| Cache | Redis 7 | Rate limiting, sessions |
| Storage | Cloudflare R2 | Files and attachments |

### Security Considerations

- **Sandbox Isolation**: Each task runs in its own container with no access to other tasks or user environments
- **Credential Management**: API keys and OAuth tokens stored securely with encryption
- **Rate Limiting**: Redis-based limits on task creation and concurrent execution
- **GitHub App Permissions**: Scoped access to repositories via GitHub App installation
