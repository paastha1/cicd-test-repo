# CI/CD Security Test Repository

Intentionally vulnerable GitHub Actions workflows for testing CI/CD security audit tools.

**DO NOT use these patterns in production.**

## Vulnerable Patterns
1. Hardcoded secrets in env blocks
2. Secrets leaked to logs via echo/printenv
3. Bash debug mode (set -x) expanding secrets
4. Verbose HTTP (curl -v) with auth headers
5. Secrets as CLI arguments
6. Unsafe artifact uploads (.env, private keys)

## Clean Workflow
`clean-workflow.yml` uses proper `${{ secrets.X }}` patterns.
