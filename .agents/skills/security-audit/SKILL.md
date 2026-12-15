# Security audit

Use for code, dependency, notebook, workflow, data, and deployment reviews.

1. Search relevant files/history for credentials without printing values.
2. Inspect auth, validation, uploads, rendering, error output, and workflow permissions.
3. Review dependency sources and third-party actions.
4. Check sensitive data, notebook outputs, logs, and serialized model loading.
5. Recommend rotation for exposed credentials; deleting from HEAD does not erase history.
6. Document severity, evidence, mitigation, and owner actions.

Never transmit secrets/private data or weaken security controls.