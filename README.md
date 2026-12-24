# AI Data Pipeline

A personal data pipeline that gathers the things I follow into one Postgres database, where AI agents can query them.

My GitHub stars, bookmarks and reading sources live in different places. This project brings them together, so an agent can search saved, structured data instead of fetching and reading web pages again for every question. That means less repeated work and fewer tokens.

## Features

- **Several sources, one database:** GitHub repositories, Chrome bookmarks and Hacker News stories.
- **Runnable documentation:** each collector is a Markdown file that explains its steps and contains the code that runs them.
- **Cloud automation:** GitHub Actions can collect data without my computer being on.
- **Plain-language queries:** agents reach the database through Neon MCP.
- **Safe experiments:** database branches give an agent a separate copy to work on.

## Architecture

```mermaid
flowchart LR
    A[GitHub] --> R[Runbooks]
    B[Hacker News] --> R
    C[Chrome bookmarks] --> R
    R --> D[(Neon Postgres)]
    D --> M[Neon MCP]
    M --> E[AI agent]
```

A runbook downloads or reads the source data, converts it to CSV, loads it into Postgres, removes duplicates and checks the result.

## Built with

Bash, jq, Python, PostgreSQL on [Neon](https://neon.com), GitHub CLI, GitHub Actions, [Workbooks](https://workbooks.dev) and the Model Context Protocol.

## Data collected

| Source | What is saved | Tables |
|---|---|---|
| My GitHub account | Starred and owned repositories | `github_stars`, `github_repos` |
| GitHub search | Most-starred and recently trending repositories | `github_top_repos`, `github_trending_recent` |
| Chrome | Bookmarks from a manual export | `google_bookmarks` |
| Hacker News | Current top stories | `hacker_news_top_stories` |

## Getting started

**Requirements:** a Neon account, `psql`, `jq`, `curl`, Python, Node.js and the GitHub CLI.

```bash
npm install -g neonctl
neonctl auth
gh auth login
neonctl projects create --name Ai_data_pipeline
```

Add a `.env` file in the project root. Git ignores it.

```bash
export NEON_PROJECT_ID='your-project-id'
export DATABASE_URL='your-connection-string'
```

## Usage

On Linux or macOS:

```bash
source .env
wb run runbooks/4-hacker-news.md --bail
```

| Runbook | Purpose |
|---|---|
| `1-github.md` | Sync GitHub repositories |
| `2-google-bookmarks.md` | Import Chrome bookmarks (export them to `raw/chrome/` first) |
| `3-top-repos.md` | Collect popular repositories from the past week |
| `4-hacker-news.md` | Collect Hacker News top stories |

**Windows:** Workbooks does not run natively. Run the Bash blocks in order in one Git Bash window, or ask a coding agent to do it, after running:

```bash
source .env
unalias psql 2>/dev/null
export PGCLIENTENCODING=UTF8
```

## Automation

| Workflow | Trigger | Secrets |
|---|---|---|
| Daily Hacker News | Manual | `DATABASE_URL` |
| My GitHub Sync | Manual | `DATABASE_URL`, `GH_PERSONAL_ACCESS_TOKEN` |
| Weekly Top Repos | Mondays at 06:00 UTC, or manual | `DATABASE_URL` |

Secrets are set under **Settings → Secrets and variables → Actions**. The GitHub token is fine-grained, with read-only metadata and starring permissions.

## Querying with an AI agent

For OpenCode, add the Neon server to `~/.config/opencode/opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "neon": {
      "type": "remote",
      "url": "https://mcp.neon.tech/mcp?readonly=true&projectId=YOUR-PROJECT-ID",
      "enabled": true
    }
  }
}
```

Run `opencode mcp auth neon`, then ask questions such as:

- Which repositories have I starred that use Python?
- What did I bookmark about databases?
- What are today's highest-scoring Hacker News stories?

## Database branching

The `demo/` folder shows how to let an agent make destructive changes without risking the original data:

1. `1-fork-db.md` creates a copy of the database as a Neon branch.
2. `2-ai-deletes-postgres.md` drops every table on that branch, then confirms the original is intact.

## Security

- Credentials stay in `.env` locally and in GitHub Secrets for workflows.
- The MCP connection above is read-only. This does not restrict what an agent can do in a terminal.
- Exported bookmarks are ignored by Git.

## Project structure

```
.github/workflows/   automated jobs
runbooks/            data collectors
demo/                database branching demo
raw/                 exported and downloaded data
```