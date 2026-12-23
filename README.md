# My Remember Me - Personal Data Pipeline

This project collects personal data from various sources and loads it into a Neon Postgres database.

## Data Sources


- GitHub
- Google Bookmarks


## Quickstart

### Downloads (read below for more detail)

```bash
# install gh cli
brew install gh

# neon cli (neonctl)
npm i -g neonctl

# psql client
# uncomment to install
# brew install libpq

# workbooks
# so you can run markdown as code
# https://docs.workbooks.dev/cli/installation
curl -fsSL https://get.workbooks.dev | sh

```


### Create Neon Database
```bash
neonctl auth
neonctl projects create --name remember-me

# set these in your shell (use the project id from the output above)
export NEON_PROJECT_ID="<your-neon-project-id>"
export DATABASE_URL="$(neonctl connection-string --project-id "$NEON_PROJECT_ID")"
```

### Login to GitHub
```bash
gh auth login
```

### Clone the repo
```bash
mkdir -p ~/dev/remember-me
cd ~/dev/remember-me
git clone https://github.com/codingforentrepreneurs/remember-me .
```

### Run the github runbook
```bash
wb run runbooks/1-github.md
```

### Verify the data
```bash 
psql "$DATABASE_URL" -c "SELECT name, stargazers_count FROM github_top_repos ORDER BY stargazers_count DESC LIMIT 10;"
```

## Neon Fork Demo

Use these runbooks to show how an agent can make a destructive Postgres mistake against a forked Neon database while the source `remember-me` database stays intact.

```bash
wb demo/1-fork-db.md
wb demo/2-ai-deletes-postgres.md
```

The first runbook creates a Neon branch of `remember-me` and stores the branch name in `demo/.ghost-fork.env`. The second runbook uses the branch's Postgres connection string, drops the branch's public tables, and then prints exact row counts from both the branch and the source database.
