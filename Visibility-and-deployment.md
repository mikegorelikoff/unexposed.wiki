# Publish the view a caller is allowed to see

Start with an explicitly selected set of operations. Mark restricted operations before compiling. Use `WithVisibilityPolicy` to make the visibility decision from the verified identity in the host application's request context. When a callback is configured it decides visibility for each operation, including public ones. Keep it concurrency-safe.

A visible operation can mention another operation through its prerequisites, alternatives or compensation. The SDK considers those dependencies too. A capability appears only when its complete membership is visible. A hidden detail and an unknown detail both return 404.

### Check before exposing discovery

- Request the same capability as two different principals. Inspect detail, OpenAPI, generated guides and workflow output for names, paths and references.
- Replay the first user's ETag as the second user. A validator must never authorize access to a representation. Request-dependent views use private, no-store caching.
- Confirm the origin-level well-known endpoint is reachable through the proxy and that absolute links use the intended public origin.
- Exercise an ordinary application route and a missing route through the wrapper. Compare status, response body and headers to the original service.
- Review imported descriptions, literals and examples for information that should stay internal. The service owner controls the material being published.

The host still enforces permissions, approval and resource state when a client calls a business endpoint. [Security policy](https://github.com/mikegorelikoff/unexposed/blob/main/SECURITY.md) · [Threat model](https://github.com/mikegorelikoff/unexposed/blob/main/docs/threat-model.md)
