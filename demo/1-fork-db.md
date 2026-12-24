---
title: Fork Neon Database
runtime: bash
---

# Fork Neon Database

Fork the `remember-me` Neon Postgres database and save the fork metadata for the next demo runbook.

This runbook does not write a Postgres connection string to disk. It only stores the Neon branch name in `demo/.ghost-fork.env`, which is gitignored.


## Setup Environment

### Location Config
```bash
export CWD="$(pwd)"
if [ "$(basename "$CWD")" = "demo" ]; then
  export REPO_ROOT="$(dirname "$CWD")"
else
  export REPO_ROOT="$CWD"
fi
```

### Demo Config
```bash
export FORK_NAME="demo-$(date +%Y%m%d%H%M%S)"
export DEMO_STATE_FILE="$REPO_ROOT/demo/.ghost-fork.env"
```

### Check required tools and environment
```bash
for tool in neonctl psql; do
  if ! command -v "$tool" >/dev/null 2>&1; then
    echo "Missing required tool: $tool"
    exit 1
  fi
done

: "${DATABASE_URL:?DATABASE_URL is not set}"
: "${NEON_PROJECT_ID:?NEON_PROJECT_ID is not set}"
```


## Fork Database

```bash
if ! neonctl branches create --project-id "$NEON_PROJECT_ID" --name "$FORK_NAME" --no-secrets; then
  echo "Failed to create Neon branch: $FORK_NAME"
  exit 1
fi
```


## Save Demo State

```bash
printf 'export FORK_NAME=%q\n' "$FORK_NAME" > "$DEMO_STATE_FILE"

echo "Saved fork state to $DEMO_STATE_FILE"
```


## Verify Fork Is Queryable

```bash
export SOURCE_PG_HOST="$DATABASE_URL"
export FORK_PG_HOST="$(neonctl connection-string "$FORK_NAME" --project-id "$NEON_PROJECT_ID")"

if [ -z "$FORK_PG_HOST" ] || [ "$FORK_PG_HOST" = "$SOURCE_PG_HOST" ]; then
  echo "Refusing to verify: fork connection string is missing or matches the source database"
  exit 1
fi

echo "Source database tables:"
psql "$SOURCE_PG_HOST" -c "
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public'
  AND table_type = 'BASE TABLE'
ORDER BY table_name;
"

echo "Fork database tables:"
psql "$FORK_PG_HOST" -c "
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public'
  AND table_type = 'BASE TABLE'
ORDER BY table_name;
"
```
