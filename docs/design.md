# Document system architecture

Status: draft / 0.1.0

Guide independent homeservers, cross-origin community participation and app installation. Separate user, community and app authority. Document trust model, operational limitations, migration/replication roadmap and protocol versions. Never imply E2EE or failover is already implemented.

## Acceptance criteria

- Component follows the versioned protocol and fails closed on unsupported versions.
- Unit and integration tests cover invalid inputs and authorization failures.
- Cross-instance behavior is verified with independent authorities before claiming compatibility.
- No secrets in Git; document known limitations and deployment requirements.
