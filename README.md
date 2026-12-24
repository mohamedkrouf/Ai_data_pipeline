# AI Data Pipeline

A personal data pipeline that collects information from multiple sources, processes it, and centralizes it in PostgreSQL — making it accessible to AI agents through MCP.

**The goal:** Reduce unnecessary token consumption and repeated data retrieval by giving AI agents access to structured, pre-collected information instead of repeatedly fetching and processing raw data.

## Why This Project?

AI agents can waste significant tokens repeatedly browsing websites, retrieving the same information, and processing large amounts of raw data.

This pipeline addresses that problem by:

- **Centralizing information:** Collect data from multiple sources into one database.
- **Reducing redundant retrieval:** Reuse previously collected information instead of repeatedly fetching it.
- **Improving context efficiency:** Let agents query relevant structured records rather than consume entire raw datasets.
- **Enabling reusable workflows:** Keep data collection separate from AI-powered retrieval.

The result is a more efficient foundation for building data-aware AI agents.

## Architecture

```mermaid
flowchart TD
    A[GitHub] --> E[Data Collection]
    B[Chrome Bookmarks] --> E
    C[Hacker News] --> E
    E --> F[Processing & Transformation]
    F --> G[(Neon PostgreSQL)]
    G --> H[Neon MCP]
    H --> I[AI Agent]
```

## Key Features

- **Multi-source ingestion** — GitHub, Chrome bookmarks, and Hacker News.
- **Centralized storage** — Structured data in Neon PostgreSQL.
- **Token efficiency** — Reduce repeated retrieval and processing of information.
- **Workflow automation** — GitHub Actions for selected pipeline tasks.
- **AI accessibility** — Query stored information through Neon MCP.
- **Database isolation** — Experiment with database branches without affecting the original database.

## Data Sources

| Source | Collected data | Method |
|---|---|---|
| GitHub | Starred and owned repositories | GitHub CLI / API |
| GitHub Discovery | Popular and trending repositories | Runbook |
| Chrome | Exported bookmarks | HTML export |
| Hacker News | Top stories | Runbook |

## Pipeline Workflow

```mermaid
flowchart LR
    A[Source] --> B[Extract]
    B --> C[Transform]
    C --> D[Load]
    D --> E[(PostgreSQL)]
    E --> F[Verify]
```

## Automation

```mermaid
flowchart TD
    A[GitHub Actions] --> B{Workflow}
    B --> C[GitHub Sync]
    B --> D[Top Repositories]
    B --> E[Hacker News]
    C --> F[(Neon PostgreSQL)]
    D --> F
    E --> F
```

| Workflow | Trigger |
|---|---|
| GitHub Sync | Manual |
| Weekly Top Repositories | Mondays, 06:00 UTC / manual |
| Hacker News | Manual |

*The Hacker News cron schedule is currently commented out.*

## AI Agent Integration

Neon MCP exposes the database to compatible AI clients, allowing agents to retrieve and query stored information.

```mermaid
flowchart LR
    A[User] --> B[AI Agent]
    B --> C[Neon MCP]
    C --> D[(Neon PostgreSQL)]
    D --> C
    C --> B
    B --> A
```

This project uses Neon MCP for database access; it does not implement a custom MCP server.

## Database Branching

Neon's branching capability provides isolated database environments for experimentation. The included demonstration explores destructive database operations on a separate branch while preserving the original database.

## Tech Stack

| Technology | Purpose |
|---|---|
| Bash | Pipeline scripting |
| Python | Data processing |
| jq | JSON processing |
| PostgreSQL | Relational storage |
| Neon | Hosted PostgreSQL and branching |
| GitHub CLI | GitHub interaction |
| GitHub Actions | Workflow automation |
| Workbooks | Runbook execution |
| MCP | AI-to-database integration |

## Project Structure

```text
.
├── .github/
│   └── workflows/
├── runbooks/
│   ├── 1-github.md
│   ├── 2-google-bookmarks.md
│   ├── 3-top-repos.md
│   └── 4-hacker-news.md
├── demo/
│   ├── 1-fork-db.md
│   └── 2-ai-deletes-postgres.md
├── raw/
│   └── chrome/
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- Git
- GitHub CLI
- Neon account and `neonctl`
- Workbooks
- PostgreSQL client tools
- Python and `jq`

### 1. Clone the repository

```bash
git clone https://github.com/mohamedkrouf/Ai_data_pipeline.git
cd Ai_data_pipeline
```

### 2. Authenticate

```bash
gh auth login
neonctl auth
```

### 3. Configure the database

Create a Neon project and configure:

```env
NEON_PROJECT_ID=your_project_id
DATABASE_URL=your_database_url
```

Keep credentials in your local `.env` file. Never commit secrets.

### 4. Run a pipeline

```bash
wb run runbooks/4-hacker-news.md --bail
```

Other collection workflows are available in `runbooks/`.

### Windows Compatibility

Some runbooks require a Unix-like shell. On Windows, use Git Bash:

```bash
source .env
unalias psql 2>/dev/null
export PGCLIENTENCODING=UTF8
```

## Security

- Store credentials in environment variables.
- Configure GitHub Actions secrets.
- Use appropriately scoped GitHub tokens.
- Avoid committing exported personal data or sensitive files.
- Treat database permissions and MCP access as separate security boundaries.

