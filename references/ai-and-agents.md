# AI, Agents, MCP and RAG Security

### AI Agent Security
- Scope tools with path allowlists like `allowed_paths`; block `*.env`, `*.key`, `*.pem`, `*secret*`; never wildcard commands.
- Fail closed on unknown tools; keep allowlists and auto-approval in config the agent cannot write.
- Enforce authorization in the executor; a `user_confirmed` flag is not enough.
- Bind approval to actor, tool, target, normalized parameters and expiry; consume it atomically.
- Pass Git `-c core.fsmonitor=false`, `-c safe.bareRepository=explicit`, `--no-ext-diff`, `--no-textconv`.

### LLM Prompt Injection Prevention
- Never concatenate user text into the instruction string.
- Screen an NFKC-normalized copy; cap length before normalizing or decoding.
- Never let client content create `system`, `developer` or `assistant` turns.
- Treat `tool` output as data; a transcript approval never authorizes the next call.

### MCP Security
- Hash-pin tool definitions including `inputSchema`, `outputSchema` and `annotations`; verify before each execution.
- Use strict JSON Schema: `additionalProperties: false` and `pattern` on strings.
- Validate token audience on every request; never forward an MCP token upstream.
- Bind local HTTP servers to localhost, validate `Host`, and reject present-but-invalid `Origin` with 403.

### RAG Security
- Filter by access before similarity search, not only after.
- Separate namespaces per tenant; cross-tenant test queries must return zero results.
- Wrap retrieved text in untrusted-data delimiters; restate instructions after it.
- Fail closed: return an error on retrieval failure, not a model-memory answer.

### Secure AI Model Ops
- Treat model files like `.pt` and `.pkl` as code that executes on load.
- Block serving containers from host paths, container sockets and cloud metadata services.

### Secure Coding with AI
- Verify every AI-suggested package exists and is credible before installing.
- Pin GitHub Actions to a full commit SHA.
- Exclude `.env*`, `*.pem` and `*.key` via the tool's ignore file, not `.gitignore`.
