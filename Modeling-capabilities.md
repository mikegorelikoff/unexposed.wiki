# Model an outcome a client can choose

A capability can represent several HTTP operations. In the demo, “inspect the current record” includes reading the record and confirming its state. The stable capability ID survives a change to the underlying HTTP paths. Clients follow the published contract URI.

1. **Name the intent.** Use a phrase or identifier that separates this task from its alternatives. The demo uses `inspect-record`.
2. **List its operations.** Preserve the membership needed to complete the outcome. If you name a workflow, include its operations in the capability.
3. **Declare what you know.** State effects, permissions, approval, retry guarantees and prerequisites explicitly. An omitted permissions list means unknown. An explicitly empty list declares that the operation needs no permissions.
4. **Describe sequencing.** Put parameter mappings, success criteria and ordered steps in Arazzo. Let the application return any follow-up action that depends on live resource state.

For example, a public preview operation can declare `effects: ["read"]`, `approval: "not-required"` and `permissions: []`. A similarly named “prepare” operation might send a message or update an external system. The HTTP method alone cannot distinguish these cases.

The capability index supports exact filters for intent, domain, tags, operation membership, effect, visibility, permissions and workflow. For a single tag use the query name `tag`; for a permission use `permission`. Each result includes a link to its expanded detail.

[Wire contract and exact query names](https://github.com/mikegorelikoff/unexposed/blob/main/spec/capabilities.md) · [Versioned semantics](https://github.com/mikegorelikoff/unexposed/blob/main/spec/vocabulary.md)
