# Secret Scanning

[Betterleaks](https://github.com/betterleaks/betterleaks) is used to detect credentials and other secrets in the homelab repositories.

## Pre-commit hook

Both `homelab-iac` and `homelab-wiki` provide a version-controlled Git hook in `.githooks/pre-commit`.

After cloning either repository, install Betterleaks and enable the hook:

```sh
git config --local core.hooksPath .githooks
```

The hook scans staged changes, redacts detected secrets and blocks commits when findings are detected.

Credential validation and analysis are disabled to avoid sending credentials to external services.

## Manual scans

### homelab-iac

```sh
betterleaks git . --config .betterleaks.toml --redact
betterleaks fs . --config .betterleaks.toml --redact
```

The configuration excludes generated OpenTofu provider files and git internals from filesystem scans.
Previously reviewed historical findings are allowlisted by git blob and rule ID.

### homelab-wiki

```sh
betterleaks git . --redact
betterleaks fs . --redact
```

## Handling findings

- Investigate findings before adding exceptions.
- Revoke or rotate exposed active credentials.
- Keep local credential files excluded from git.
- Avoid disabling entire detection rules for false positives.
