# Files

- [Destructive guard, account operations and organization scope](destructive-guard.md) - How every state-changing call is gated: dry_run default, the ACTION1_ALLOW_DESTRUCTIVE, ACTION1_ALLOW_ACCOUNT_OPS and ACTION1_DESTRUCTIVE_AUTO_CONFIRM switches, per-call confirm, the ACTION1_ALLOWED_ORG_IDS organization allowlist with ACTION1_ALLOW_ENTERPRISE_OPS, the refusal reasons, and the audit events each decision emits.
- [Logging, redaction, PII masking and audit trail](redaction-and-audit.md) - How action1-mcp keeps secrets and personal data out of logs, errors, previews and tool results: JSON-line logger on stderr, credential redaction layers, ACTION1_REDACT_PII, CSV formula defence, and the audit events (destructive_executed and related) with their caller correlation.
