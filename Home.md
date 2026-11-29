# From a base URL to a working API call

Unexposed lets a Go service publish the information a client needs to choose and call an operation. The standard catalog answers the first question: where should a client look? The service can then offer a compact capability, the complete OpenAPI contract, or a workflow describing several calls.

| I want to… | Start here |
|---|---|
| Follow a request from discovery to a confirmed record | [Run the demo](Quickstart) |
| Add discovery to an existing Go service | [Choose an integration](Integrating-an-existing-service) |
| Describe effects, approval and business intent | [Model a capability](Modeling-capabilities) |
| Serve different views to different callers | [Configure visibility](Visibility-and-deployment) |
| Decide whether progressive discovery helps my API | [Read the experiments](Evidence-and-limitations) |

**First integration?** Pick one operation whose audience and effects you can describe. Give it a stable ID, publish a capability that references it, and run one request as a caller who should see it and one as a caller who should not.

[Source repository](https://github.com/mikegorelikoff/unexposed) · [Compatibility matrix](https://github.com/mikegorelikoff/unexposed/blob/main/docs/compatibility.md)
