# eider-tracing

**Distributed tracing for [Eider](https://github.com/eider-lang/eider-lang) services: see what each request did, and how long each step took.**

[Reference](docs/reference.md) · [Examples](#examples) · [Limits](#limits)

> [!WARNING]
> **Alpha.** The API changes with Eider's minor versions. A span has to be passed to the code that does the work, because there is no
> "current span", and the cost per span has not been measured.

- **One trace across services.** Requests carry the W3C `traceparent` header, so a trace goes on in the next service.
- **Ready for the servers and clients you use.** There is tracing for HTTP, JSON-RPC and gRPC, on both sides, and for eider-http's
  pooled client.
- **Works with OpenTelemetry collectors.** Finished spans go out as OTLP over HTTP, as JSON or Protobuf, with or without TLS.
- **Safe with tasks.** A span is a value that a closure captures, so it follows the work to any task or thread.
- **Sampling that agrees.** Services that use the same ratio keep the same traces, and a caller's decision is followed.
- **Easy to test.** Ids and times can be fixed, and a collector keeps spans in a list. Every example here is run by the tests.

## Get started

```sh
eider add tracing --git https://github.com/eider-lang/eider-tracing.git --version 0.11.1
```

This grants the package `clock`, `fs`, `io`, `net` and `threads`; [the reference](docs/reference.md#using-it) says which part needs
which. Then `import tracing`.

## Examples

### Spans

A span is a named piece of work. Spans that start from another span belong to the same trace. This program prints each finished span
as a line of JSON, which is handy during development.

```rust
import tracing
import tracing.jsonl

fn main() uses io, clock {
    // ids and times fixed so that the output is the same on every run;
    // a real program writes tracing.tracer(jsonl.stdout()) and nothing more
    let tr = tracing.tracer(jsonl.stdout()).with_ids(tracing.seeded(1)).with_clock(tracing.steps(1793536496000000000, 1000000))

    let order = tr.root("handle order")            // the first span of a new trace
    order.text("order.id", String.from("o-17"))

    let pay = order.child_kind("charge card", tracing.Client)
    pay.fail(String.from("card declined"))
    pay.end()                                      // ended spans go to the exporter
    order.end()
}
```

```output
{"name":"charge card","trace_id":"86d6fd953217ae03d5159b73432a2795","span_id":"b1441d254bd86cd7","parent_id":"bcd9dbb49673066b","kind":"client","start":"2026-11-01T12:34:56.001Z","duration_ns":1000000,"status":"error","error":"card declined"}
{"name":"handle order","trace_id":"86d6fd953217ae03d5159b73432a2795","span_id":"bcd9dbb49673066b","kind":"internal","start":"2026-11-01T12:34:56Z","duration_ns":3000000,"status":"unset","attributes":{"order.id":"o-17"}}
```

### An HTTP service

`httpmw.wrap` gives every request a span that continues the caller's trace. A handler starts its own spans under it.

```rust
import core.sys
import http
import http.router
import tracing
import tracing.httpmw

fn main() uses io, clock {
    let c = tracing.collector()                    // keeps spans in a list, for tests
    let tr = tracing.tracer(c.exporter())

    let mut r = router.new()
    r.get("/todos/:id", |req: http.Request| -> http.Response {
        let load = tr.start("load todo", httpmw.context(req))
        load.end()
        http.text(200, "a todo")
    })
    let app = httpmw.wrap(tr, router.handler(r))   // give this to http.server

    let mut req = http.request("GET", sys.lit("/todos/7"))
    req.set_header("traceparent", sys.lit("00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01"))
    print(app(req).status)
    for s in c.spans() {
        print("{s.name} ({tracing.kind_name(s.kind)}) trace={s.ctx.trace_id_text()}")
    }
}
```

```output
200
load todo (internal) trace=0af7651916cd43dd8448eb211c80319c
GET /todos/:id (server) trace=0af7651916cd43dd8448eb211c80319c
```

This example also needs eider-http in your package:
`eider add http --git https://github.com/eider-lang/eider-http.git --version 0.11.1`.

To send spans to a collector, queue them with `tracing.buffer` and run `otlp.run` in a task:
[Exporting to a collector](docs/reference.md#exporting-to-a-collector) has the program.

## Modules

| Module | For |
|---|---|
| `tracing` | Spans, the context, samplers, and buffers for exporters |
| `tracing.httpmw`, `tracing.poolmw` | [HTTP](docs/reference.md#http) servers and clients, and eider-http's pooled client |
| `tracing.rpcmw`, `tracing.grpcmw` | [JSON-RPC](docs/reference.md#json-rpc) and [gRPC](docs/reference.md#grpc) with eider-rpc |
| `tracing.otlp`, `tracing.otlppb`, `tracing.otlptls` | [Export to a collector](docs/reference.md#exporting-to-a-collector): JSON, Protobuf, and either over TLS |
| `tracing.jsonl` | Finished spans as JSON lines on stdout, for development |
| `tracing.logs` | [Trace and span ids](docs/reference.md#logs) on eider-logging records |
| `tracing.w3c` | The [W3C Trace Context](docs/reference.md#w3c-trace-context) headers by themselves |

[Why the context is passed explicitly](docs/reference.md#where-the-context-lives) and the other
[decisions](docs/reference.md#decisions) are in the reference, with how to move from eider-http's `http/trace`.

## Limits

- A span that is never ended is never exported, and nothing reports it. A handler that traps loses its span unless
  `middleware.recover` is inside the tracing layer.
- Spans still in the buffer when the process exits are lost unless you stop `otlp.run` and join it, or call `otlp.flush`.
- Export has no gzip, no gRPC transport and no backoff, and opens a new connection for each batch.
- JSON-RPC and gRPC methods are not handed the server span. A gRPC method can start spans in the caller's trace, but not under the
  server span.
- There are no span links, no baggage and no metrics. Streaming HTTP responses are outside the server span.

The full list is in [Limits and what is not done](docs/reference.md#limits-and-what-is-not-done).

## Development

```sh
sh scripts/build.sh     # fetch the dependencies, check every module
sh scripts/test.sh      # build, then the tests and the examples of README.md and docs/reference.md
```

[docs/development.md](docs/development.md) says which toolchain and dependencies the scripts use, and when a test is skipped.

## License

Copyright 2026 klxdev. Licensed under the [Apache License, Version 2.0](LICENSE).
