# pgroll GitHub Action - AI Assistant Guidelines

## Project Overview

This is a GitHub Action for [pgroll](https://pgroll.com), a PostgreSQL zero-downtime migration tool by Xata.
The action is implemented as composite actions (YAML-based, no compiled code).

## Architecture

```
actions-pgroll/
├── action.yml          # Unified action (main entry point with command routing)
├── setup/action.yml    # Installs pgroll binary from GitHub releases
├── init/action.yml     # pgroll init - Initialize internal state
├── start/action.yml    # pgroll start - Start migration (dual schema)
├── complete/action.yml # pgroll complete - Complete active migration
├── rollback/action.yml # pgroll rollback - Roll back active migration
├── status/action.yml   # pgroll status - Get migration status
├── validate/action.yml # pgroll validate - Validate migration file
├── migrate/action.yml  # pgroll migrate - Apply all pending migrations
├── baseline/action.yml # pgroll baseline - Create baseline for existing DB
```

### Design Principles

1. **Thin wrappers** - Each action mirrors pgroll CLI exactly, no extra orchestration
2. **Unified action** - Single entry point with `command` input for convenience
3. **Modular actions** - Individual actions for complex workflows requiring granular control

## Key Technologies

- GitHub Actions (composite actions)
- Shell scripting (bash)
- pgroll CLI (Go binary from xataio/pgroll)
- YAML for action definitions

## Coding Standards

- Use YAML for action definitions
- Follow GitHub Actions best practices
- Keep shell scripts POSIX-compatible where possible
- Use `set -e` in shell scripts for fail-fast behavior
- Always mask sensitive values (database URLs) in logs

## Common Commands

```bash
# Test actions locally with act
act -j test-setup

# Validate action.yml syntax
python3 -c "import yaml; yaml.safe_load(open('action.yml'))"

# Run specific CI job
act -j test-integration --secret-file .secrets
```

## File Patterns

- `*/action.yml` - Action definitions
- `.github/workflows/*.yml` - CI workflows
- `examples/*.yml` - Example workflows for users

## pgroll CLI Reference

| Command | Description |
|---------|-------------|
| `pgroll init` | Initialize pgroll internal state |
| `pgroll start <file>` | Start a migration (creates dual schemas) |
| `pgroll complete` | Complete an active migration |
| `pgroll rollback` | Roll back an active migration |
| `pgroll status` | Show current migration status |
| `pgroll validate <file>` | Validate migration file syntax |
| `pgroll migrate <dir>` | Apply all pending migrations |
| `pgroll baseline <name>` | Create baseline for existing DB |

## Important Configuration

| CLI Flag | Environment Variable | Default | Description |
|----------|---------------------|---------|-------------|
| `--postgres-url` | `PGROLL_PG_URL` | - | Database connection URL |
| `--schema` | `PGROLL_SCHEMA` | `public` | Target schema |
| `--pgroll-schema` | `PGROLL_STATE_SCHEMA` | `pgroll` | Internal state schema |
| `--lock-timeout` | `PGROLL_LOCK_TIMEOUT` | `500` | Lock timeout (ms) |
| `--role` | `PGROLL_ROLE` | - | Postgres role for DDL |

## Security Notes

- **Never log database URLs or credentials** - Use `env:` to pass sensitive values
- **Always use GitHub Secrets** for `postgres-url` in real workflows
- Test against PostgreSQL 14+ (pgroll requirement)
- pgroll binary is downloaded from official GitHub releases with caching

## Testing

Integration tests run against PostgreSQL 16 service container in GitHub Actions.
Each action is tested both individually and through the unified action.

## Release Process

1. Semantic versioning (v1.0.0, v1.1.0, etc.)
2. Major version tags (v1, v2) for stability
3. Automated release workflow (to be added)
