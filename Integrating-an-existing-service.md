# Pick the integration that fits your router

Install the preview with `go get github.com/mikegorelikoff/unexposed@main`. Configure the externally visible origin in `WithService`, including HTTPS in production. That origin determines the absolute links clients follow.

### If you already have OpenAPI

Pass a 3.1 JSON document and the exact operation IDs you want to publish to `WithOpenAPI`. An empty selection exposes zero operations. Create a capability for the user-facing task. Call `Compile` and handle the error before starting the server. The SDK resolves supported local references offline. Bundle or adapt documents outside the supported profile before import. [Working code](https://github.com/mikegorelikoff/unexposed/blob/main/examples/openapi-first/example_test.go) · [Import profile](https://github.com/mikegorelikoff/unexposed/blob/main/docs/openapi-profile.md)

### If your handlers are the source of truth

Register the method, path and stable ID explicitly. Supply the OpenAPI Operation Object as the contract and add semantics you can substantiate. An operation may appear in diagnostics with missing contract information. Clients need a complete contract to construct its inputs reliably.

### Choose who owns the mounts

| Situation | Integration |
|---|---|
| You own a Go ServeMux | Iterate over `snapshot.Routes()` and mount `snapshot.Handler()` on the same mux. Go reports conflicting mounts during registration. |
| An existing router already implements http.Handler | Use `snapshot.Wrap(router, reserved...)` after verifying path ownership. Reserve the exact discovery locations and the capability subtree. |
| Authentication middleware supplies identity | Place discovery inside the middleware that puts verified identity and tenant in request context. |

With default core paths the reservations are `/.well-known/api-catalog`, `/openapi.json`, `/capabilities` and `/capabilities/`. Enabling workflows or guides adds routes. Use the snapshot's actual route list when reviewing ownership. [Tested net/http, Chi, Gin and Echo integrations](https://github.com/mikegorelikoff/unexposed/blob/main/experiments/routers/sdk_test.go)
