# CLAUDE.md — ELK Repository Guide

> This file provides context, conventions, and workflow guidance for AI assistants (Claude Code and similar) working in this repository. Keep this file up to date as the project evolves.

---

## Project Overview

**Repository:** `mannnaseeb/ELK`
**Purpose:** ELK Stack — Elasticsearch, Logstash, and Kibana configuration, deployment, and infrastructure management.

> **Current state:** The repository is freshly initialized and empty. This file will grow as code, configuration, and documentation are added.

---

## Repository Structure (Expected)

As the project is populated, the structure should follow this convention:

```
ELK/
├── CLAUDE.md                  # This file
├── README.md                  # Human-facing project overview
├── elasticsearch/             # Elasticsearch config & templates
│   ├── config/
│   └── templates/
├── logstash/                  # Logstash pipelines and config
│   ├── pipelines/
│   └── config/
├── kibana/                    # Kibana config and dashboards
│   ├── config/
│   └── dashboards/
├── docker-compose.yml         # Local development stack
├── .env.example               # Example environment variables
└── scripts/                   # Helper/automation scripts
```

Update this section as actual directories and files are created.

---

## Git Workflow

### Branch Naming

- AI-generated branches follow the pattern: `claude/<task-slug>-<session-id>`
  - Example: `claude/claude-md-mm3pfgpwyum0t849-S1XAM`
- Feature branches: `feature/<short-description>`
- Bug fix branches: `fix/<short-description>`
- Infrastructure changes: `infra/<short-description>`

### Commit Conventions

- Commits are GPG-signed with an SSH key (`/home/claude/.ssh/commit_signing_key.pub`)
- Write clear, imperative commit messages:
  ```
  Add Logstash pipeline for nginx access logs
  Fix Elasticsearch index template mapping conflict
  Update Kibana dashboard for APM metrics
  ```
- Reference issue numbers when applicable: `Fix memory limit in ES config (#42)`

### Push Rules

- Always push with tracking: `git push -u origin <branch-name>`
- Never force-push to `main`/`master` without explicit user approval
- Claude Code branches must match the session pattern or push will fail with HTTP 403

### Retry Logic for Network Issues

If `git push` or `git fetch` fails due to network errors, retry with exponential backoff:
- Attempt 1: immediate
- Attempt 2: wait 2s
- Attempt 3: wait 4s
- Attempt 4: wait 8s
- Attempt 5: wait 16s

---

## Development Workflows

### Local ELK Stack

Once `docker-compose.yml` is added, use:

```bash
# Start the full stack
docker compose up -d

# View logs
docker compose logs -f

# Stop and remove containers
docker compose down

# Rebuild after config changes
docker compose up -d --build
```

### Environment Variables

- Never commit secrets or credentials
- Use `.env.example` to document required variables
- Actual `.env` files should be in `.gitignore`

### Making Configuration Changes

1. Create a branch for the change
2. Edit the relevant config files
3. Validate config syntax before committing (e.g., `logstash --config.test_and_exit`)
4. Commit with a descriptive message
5. Push and open a PR for review

---

## Key Conventions

### Elasticsearch

- Index naming: `<app>-<environment>-<YYYY.MM.DD>` (e.g., `nginx-production-2026.02.26`)
- Always define explicit index mappings — avoid dynamic mapping in production
- Use Index Lifecycle Management (ILM) policies for log retention
- Shard count: start with 1 primary shard per index unless data volume requires more

### Logstash

- One pipeline file per data source
- Use `tags` field to track pipeline processing stages
- Always include a `@timestamp` field
- Handle parse failures with `_grokparsefailure` tag and route to a dead-letter index

### Kibana

- Export dashboards as JSON and store in `kibana/dashboards/`
- Use Saved Searches as building blocks for dashboards
- Document the data source and index pattern for each dashboard

---

## Security Considerations

- Do not store passwords, API keys, or certificates in this repository
- Use environment variables or secrets management (Vault, AWS Secrets Manager, etc.)
- Elasticsearch security features (TLS, authentication) should be enabled in all non-local environments
- Review Kibana role mappings before exposing dashboards externally

---

## AI Assistant Guidelines

When working in this repository:

1. **Read before editing** — always read existing files before modifying them
2. **Minimal changes** — make only the changes necessary to complete the task; avoid refactoring unrelated code
3. **No secrets** — never write credentials, tokens, or keys into any file
4. **Update this file** — if you add major new components, workflows, or conventions, update the relevant section in this CLAUDE.md
5. **Validate config** — when editing Elasticsearch/Logstash/Kibana configs, note any syntax validation commands available
6. **Branch discipline** — always work on the designated branch; confirm before pushing to shared branches
7. **Commit signing** — commits are configured to be signed; do not pass `--no-gpg-sign`

---

## Useful Commands (add as project grows)

```bash
# Validate Logstash config
logstash --config.test_and_exit -f /path/to/pipeline.conf

# Check Elasticsearch cluster health
curl -s http://localhost:9200/_cluster/health | jq

# List Elasticsearch indices
curl -s http://localhost:9200/_cat/indices?v

# Kibana health check
curl -s http://localhost:5601/api/status | jq .status.overall
```

---

## Changelog

| Date       | Author       | Change                              |
|------------|--------------|-------------------------------------|
| 2026-02-26 | Claude Code  | Initial CLAUDE.md created (empty repo baseline) |
