# Security Policy

MAC7 is designed for campus AI, local tools, online model keys, and shared compute. Security is part of the architecture, not a later add-on.

## Report a Vulnerability

Until a dedicated security contact is published, report vulnerabilities through the repository's private security advisory workflow when available, or contact the project owner:

```text
mbmuniversity2026
```

Do not publicly disclose vulnerabilities before the maintainer has had a reasonable chance to investigate.

## Security Rules

- Restricted campus data must not leave campus unless policy explicitly allows it.
- User API keys must be stored only in approved secret stores.
- Normal users must not get unrestricted host shell access on worker PCs.
- Agent tools must be capability-gated and audited.
- Worker jobs must use leases, timeouts, cancellation, and idempotency.
- Model/provider routing must respect data classification.
- MCP/local tools must be permissioned by role and workspace.
- Logs must not expose secrets, tokens, private files, or sensitive student/faculty data.

## Sensitive Areas

- Gateway daemon
- Worker daemon
- Cluster enrollment
- Terminal and compiler execution
- MCP/tool connectors
- API key storage
- RAG document permissions
- Academic records
- Attendance and exam data
- Online provider routing
