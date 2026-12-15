# Infrastructure, CI/CD and Supply Chain

### Docker Security
- Never mount `/var/run/docker.sock`, even `:ro`, or expose the daemon with `-H tcp://0.0.0.0:...`.
- Run non-root (`-u 4000` or `USER`) with `--cap-drop all`; never `--privileged`.
- Always set `--security-opt=no-new-privileges`.
- Publish as `-p 127.0.0.1:8000:8000`; `-p 8000:8000` bypasses UFW.
- Never put secrets in `ARG`, `ENV` or `COPY`; use `RUN --mount=type=secret,id=<id>`.

### Kubernetes Security
- Set `--anonymous-auth=false` and `--authorization-mode` to `Node,RBAC`.
- Never grant `nodes/proxy` or bind a UI to `cluster-admin`.
- Label namespaces `pod-security.kubernetes.io/enforce: restricted`.
- Set `runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `automountServiceAccountToken: false`; drop `ALL` capabilities.

### Infrastructure as Code Security
- Never keep secrets in plain files or Git.
- Never modify infrastructure in place; provision new and retire the old.

### Secure Cloud Architecture
- Use workload identity with short-lived credentials; embed no keys.
- Replace the AWS default security group, Azure `AllowVNetInBound` and GCP `default-allow-internal`.
- Avoid `*FullAccess`, `Contributor` and GCP `Owner`/`Editor`.
- Gate `Delete*`/`Purge*` behind MFA break-glass roles.

### Serverless FaaS Security
- Give each function its own role; never `Action: "*"` or `Resource: "*"`.
- Fetch secrets at runtime from a vault; keep them out of env vars, globals and `/tmp`.
- On AWS Lambda set `UntrustedArtifactOnDeployment` to `Enforce`, not the default `Warn`.

### CI CD Security
- Require non-bypassable pull request review and protected branches; no auto-merge.
- Authenticate runners by OIDC workload identity federation, not static keys.
- Pin immutable dependency versions; enforce a lockfile with hash verification.

### GitHub Actions Security
- Set `permissions: {}` at workflow level and grant per job.
- Avoid `pull_request_target`; never check out or run PR code in it.
- Pass every `${{ }}` context into `run:` through an intermediate environment variable.
- Pin third-party actions to a full commit SHA.
- Use `actions/checkout` with `persist-credentials: false`; never use `secrets: inherit`.

### Software Supply Chain Security
- Build on ephemeral isolated builders destroyed after each run.
- Accept only signed components; never switch signature verification off during a migration.

### Dependency Graph SBOM
- Attach the SBOM to the artifact digest with a signed attestation.
- Verify signature, signer identity, artifact digest and attestation type; reject missing evidence.

### Vulnerable Dependency Management
- Fix CISA KEV entries first; order equal severities by EPSS.
- If a fix cannot be adopted, backport only the security change through the internal registry.
- Never treat a version-string bump or a silenced scanner as remediation.

### Virtual Patching
- Prefer allow-list rules scoped to the vulnerable path; never match only the reported payload.
- Require exactly one occurrence of the parameter, with a strict character set and length.
- Normalize before matching, for example `t:urlDecodeUni` and `t:lowercase`.
