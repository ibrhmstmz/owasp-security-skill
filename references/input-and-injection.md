# Business Logic, Input Validation, Injection, File/HTTP Handling and Logging

### Transaction Authorization
- Never let one OTP serve both login and transaction approval.
- Never take the authorization method from a request parameter.
- On any transaction data change, invalidate OTPs and challenges and reset the flow.

### Mass Assignment
- Bind requests to an input DTO of caller-editable fields, never onto domain or persistence entities.
- Spring MVC: call `binder.setAllowedFields(...)` in `@InitBinder`, not `setDisallowedFields`.
- Laravel: use `$fillable`, not `$guarded`.

### Multi Tenant Security
- Derive tenant from server-verified identity plus membership; treat `X-Tenant-ID` as a selector only.
- PostgreSQL: use `ENABLE` and `FORCE ROW LEVEL SECURITY`; request role neither superuser nor `BYPASSRLS`.
- Set context with `SET LOCAL` or `set_config(..., true)`; plain `SET` leaks across pooled requests.
- Look up by resource ID plus verified tenant; return 404, not 403.

### Business Logic Security
- Accept only product IDs and quantities; never price, total, tax, shipping or discount.
- Update balances conditionally with `WHERE balance >= :amt`, then check affected rows.
- Enforce one-per-user grants with a unique constraint on `(user_id, bonus_type)`.

### Bot Management and Anti-Automation
- Give login two independent buckets, per username and per IP; never a combined `login:<ip>:<user>` key.
- Return a generic 429; hide which bucket fired, remaining attempts and precise `Retry-After`.
- Turnstile: verify server-side, require `success: true`, check hostname and action.

### Denial of Service
- Never let user input set allocation size, loop counts or thread use.
- Prefer linear-time regex engines: RE2, Go `regexp`, .NET `RegexOptions.NonBacktracking`.

### Third Party Payment Gateway Integration
- Never fulfil from browser redirect or return-URL parameters.
- Authenticate every callback with the gateway's HMAC signature or secret token.
- Never retain card verification codes or PIN data after authorization, even encrypted.

### Email Validation and Verification
- Lowercase the domain and convert IDN domains to punycode; no provider-specific rewrites like Gmail dot removal.
- Use single-use, time-limited CSPRNG tokens; do not activate accounts before verification.

### Input Validation
- Treat `Host`, `Forwarded` and `X-Forwarded-*` as client-controlled; build absolute URLs from configuration.
- Set Django `ALLOWED_HOSTS`, ASP.NET Core `AllowedHosts`, Rails `config.hosts`; never `*`.
- Reject, do not strip, header values containing CR, LF or NUL.

### Bean Validation
- Constraints do nothing until the object is passed with `@Valid`; put it on nested references too.
- In Spring MVC take a `BindingResult` and return HTTP 400 on `hasErrors()`.
- Do not use `@SafeHtml`; sanitise HTML with a dedicated library.

### Injection Prevention
- Prefer an API that avoids the interpreter or offers a parameterized interface.
- Never feed unvalidated input to `eval` or similar calls.

### SQL Injection Prevention
- Keep SQL structure fixed and bind every data value, including values read from the database.
- Map table names, column names and `ASC`/`DESC` to application-owned literals.
- PostgreSQL: use `EXECUTE ... USING` for values and `format('%I', ...)` for identifiers.

### Query Parameterization
- Bind on the server side; some client libraries emulate prepared statements by concatenation.
- T-SQL: use `sp_executesql` with parameters, never `EXEC` on a concatenated string.

### NoSQL Security
- Never pass client JSON through as a filter or field value.
- Block client-controlled `$where`, `$regex` and `$expr` unless required and validated.

### LDAP Injection Prevention
- Use a library encoder per context: RFC 4514 for DNs, RFC 4515 for filters.
- Java: use the JNDI search overload with `{0}` placeholders and an argument array.
- Reject empty passwords before binding; they can succeed as anonymous binds.

### OS Command Injection Defense
- Pass the program and each argument as separate elements through a process API.
- Never route untrusted input through `cmd.exe`, `powershell.exe` or `sh -c`.
- Use `--` to end option parsing; values starting with `-` are read as options.
- Java: use `ProcessBuilder` or `Runtime.exec(String[])`, never `Runtime.exec(String)`.
- .NET: set `UseShellExecute = false` and use `ProcessStartInfo.ArgumentList`.

### XPath Injection Prevention
- Write the XPath in application code and pass external values as variables.
- Java: set an `XPathVariableResolver`, then compile `//book[@id=$bookId]`.

### Server Side Template Injection Prevention
- Never build templates from input with `from_string()`, `render_template_string()` or `createTemplate()`.
- FreeMarker: set the `?new` resolver to `ALLOWS_NOTHING_RESOLVER` and keep `?api` disabled.

### Deserialization
- Python: never `pickle.load()` or `pickle.loads()` untrusted data.
- YAML: use `yaml.safe_load()` only, never `yaml.unsafe_load()` or `Loader=yaml.Loader`.
- Java: set a JEP 290 `ObjectInputFilter` with a class allowlist, ending patterns with `!*`.
- Json.NET: set `TypeNameHandling.None`, or use a custom `SerializationBinder` allowlist.

### XML External Entity Prevention
- `DocumentBuilderFactory`, `SAXParserFactory`: set `disallow-doctype-decl` true plus `XMLConstants.FEATURE_SECURE_PROCESSING`.
- `XMLInputFactory`: set `SUPPORT_DTD` and `IS_SUPPORTING_EXTERNAL_ENTITIES` false.
- `TransformerFactory`: set `ACCESS_EXTERNAL_DTD` and `ACCESS_EXTERNAL_STYLESHEET` to `""`.
- Python: use `defusedxml` with `forbid_dtd=True`.

### XML Security
- Never enable recovery mode for untrusted input: lxml `recover=True`, libxml2 `XML_PARSE_RECOVER`.
- Disable DTD processing; internal entities alone cause billion-laughs blow-up.
- Set a finite `maxOccurs`, never `unbounded`.

### Server Side Request Forgery Prevention
- Never accept a full URL; build it from a matched hostname with fixed scheme, port and path.
- Disable redirect following; allow only `http` and `https`.
- Allowlist domains by lowercase exact equality; no substring or suffix match.
- Resolve once, validate every A and AAAA record, then connect to the validated IP.

### Path Traversal Prevention
- Decode once, join to a fixed base, resolve symlinks, then check containment by path components.
- `os.path.join`, `Path.Combine` and `path.resolve` drop the base on an absolute argument.
- Python `tarfile`: pass `filter='data'`.

### File Upload
- Allowlist extensions after decoding the filename; reject double extensions and null bytes.
- Treat `Content-Type` as attacker-controlled; check magic bytes too, never alone.
- Generate a random filename; store outside the webroot.

### Unvalidated Redirects and Forwards
- Hardcode redirect targets, or map a short ID to the URL server-side.
- Local URLs: use ASP.NET Core `LocalRedirect` or `Url.IsLocalUrl`.
- External: compare scheme, canonical host and effective port against an allowlist; reject userinfo.

### Server Side Document and Media Rendering
- wkhtmltopdf: pass `--disable-local-file-access` and `--disable-javascript`.
- Chromium: never use `--no-sandbox`; set Playwright `chromiumSandbox: true`.
- Ghostscript: never use `-dNOSAFER`; `-dSAFER` is not a boundary.

### Prototype Pollution Prevention
- Use `Map` and `Set` instead of object literals for lookups and allowlists.
- Create plain objects with `Object.create(null)` or `{ __proto__: null }`.

### HTTP Request Smuggling Prevention
- Reject requests with both `Content-Length` and `Transfer-Encoding`.
- Return 400 and close when `chunked` is not the final `Transfer-Encoding` coding.

### Web Cache Security
- Send `Cache-Control: no-store` for sensitive data.
- Send `Cache-Control: private, no-cache` for per-user content that must revalidate.
- Authorise every request before returning an application cache hit.

### Error Handling
- Never send stack traces, versions, file paths or SQL text to the client.
- Return RFC 9457 problem details as `application/problem+json`.
- ASP.NET Core: use `UseDeveloperExceptionPage()` only in Development, otherwise `UseExceptionHandler("/api/error")`.

### Logging
- Never log passwords, session IDs, access tokens, keys, connection strings or card data.
- Strip or encode CR and LF; cap input length.

### Logging Vocabulary
- For `malicious_*` events log rule ID and parameter name, never the payload.
