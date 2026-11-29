# Follow the records workflow

Start the example on a machine with Go 1.25 or newer. It listens on loopback port 8080. The optional flag adds a catalog link to the example application's root.

```sh
go run github.com/mikegorelikoff/unexposed/examples/nethttp@main -root-link
```

### 1. Find the catalog

```sh
curl -i http://127.0.0.1:8080/
curl -s http://127.0.0.1:8080/.well-known/api-catalog
```

Look for the root's HTTP Link field and the catalog's two link contexts. The catalog context lists the service as a member. The service context provides the OpenAPI and capability links.

### 2. Choose the task

```sh
curl -s 'http://127.0.0.1:8080/capabilities?intent=inspect-record'
curl -s http://127.0.0.1:8080/capabilities/records.inspect
curl -s http://127.0.0.1:8080/arazzo.json
```

The capability detail names the two operations. The workflow specifies their order, maps the value `current` to the first call's `view` query parameter and expects HTTP 200 for each step.

### 3. Call the application

```sh
curl -s 'http://127.0.0.1:8080/current?view=current'
curl -s http://127.0.0.1:8080/confirmation
```

The first result has state `ready` and includes an action with the second URL. A client should inspect that action before following it. The second handler returns `{"state":"confirmed"}`. These read-only fixtures illustrate traversal. A real service must check authorization and current state again when it receives an execution request.

To repeat the full origin-only consumer check in a checkout, run `go test ./examples/nethttp -run TestOriginOnly -v`. [Consumer source](https://github.com/mikegorelikoff/unexposed/blob/main/examples/consumer/consumer.go)
