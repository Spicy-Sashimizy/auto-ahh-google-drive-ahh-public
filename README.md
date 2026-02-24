# auto-ahh-google-drive-ahh — ClaudeBox development environment template for Google Drive automation applications

## Tech Stack

- **Python 3.13** — Primary development language with ruff and mypy for code quality
- **Node.js 20** — JavaScript/TypeScript runtime
- **Go & Rust** — Additional language support for polyglot development
- **Docker & Docker Compose** — Container orchestration and DevContainer infrastructure
- **PostgreSQL 16** — Relational database with persistent storage
- **Redis 7** — Caching and message broker layer
- **Pommel** — Semantic code search engine with vector embeddings

## Architecture

**DevContainer Infrastructure**
- Multi-container development environment orchestrated via Docker Compose
- VS Code DevContainer configuration with pre-installed extensions and language support
- Supervisor-based process management for background services
- Health checks and persistent volumes for data containers

**Semantic Code Search System**
- Dedicated Pommel container providing vector-based code search across the codebase
- Ollama proxy server for batch embedding request handling and API transformation
- MCP (Model Context Protocol) server exposing search tools to Claude Code
- Tree-sitter grammar support for 12+ programming languages

**Security & Authentication**
- Git-crypt transparent encryption for sensitive files and API credentials
- Persistent SSH key and OAuth token management for Git operations
- Git-safe directory configuration and known hosts management

**Service Layer**
- PostgreSQL container with health monitoring and data persistence
- Redis cache container for session and application data
- Optional Cloudflare tunnel for external development access
- Automated dependency update and service initialization scripts

## Key Features

- Multi-language development environment with Python, JavaScript/TypeScript, Go, and Rust support
- Natural language semantic code search across local and cross-project codebases
- Automatic encryption of API keys, credentials, and environment variables via git-crypt
- Persistent Git authentication surviving container restarts
- Pre-configured PostgreSQL and Redis services with health checks
- Code quality tooling with ruff linting and mypy type checking
- Claude Code integration with native installer and auto-update capability
- Cross-container Pommel search for multi-project code discovery

## Development Activity

Recent work includes migration to native Claude Code installer with auto-update capability, addition of CodePro quality tools (ruff, mypy) to the Dockerfile, OAuth configuration fixes, persistent SSH/Git authentication setup, and git-crypt encryption initialization. The project is currently in skeleton state with infrastructure complete and ready for application development.

---

*Auto-generated portfolio view by ClaudeBox*
