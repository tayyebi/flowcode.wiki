# Sample Workflows

Eight worked examples ship with Flowcode, in `samples/`. They are included in the
release archives too, so an unpacked release runs them with no further downloads.

Each directory holds one `.fc` file and a README explaining it.

## Running them

```bash
fcc samples/hello-world/hello.fc hello.fcb
flowcode run hello.fcb
```

From a source checkout, compile all of them at once:

```bash
make test-samples
```

```
=== Flowcode Sample Workflows ===

  PASS: approval-chain-escalation/approval.fc compiles and runs
  PASS: customer-onboarding/onboarding.fc compiles and runs
  ...
=== Results: 8/8 samples passed ===
```

That check is what keeps the examples honest: every one of them compiles and
executes with the shipped binaries.

## Suggested reading order

**1. [`hello-world`](https://github.com/tayyebi/flowcode/tree/main/samples/hello-world)** — two instructions, no plugins. Start here to confirm your
binaries work.

**2. [`url-to-markdown`](https://github.com/tayyebi/flowcode/tree/main/samples/url-to-markdown)** — a form takes a website address, the workflow fetches
the page, strips the HTML tags and page furniture, and stores the Markdown. The
smallest realistic "human input → work → persisted result" shape.

**3. [`customer-onboarding`](https://github.com/tayyebi/flowcode/tree/main/samples/customer-onboarding)** — the guided tour: validation, human review,
branching, loops, parallel work, state storage, and event emission in one file.

After those, the remaining five are variations on patterns rather than new
concepts:

| Sample | Pattern it shows |
|--------|------------------|
| `approval-chain-escalation` | Multi-stage human approval with escalation |
| `ecommerce-order-pipeline` | A long linear pipeline with many integrations |
| `iot-streaming-automation` | MQTT ingestion and event-driven reaction |
| `multi-agent-content-pipeline` | Five AI agents in sequence with human review |
| `saas-data-sync-engine` | Bidirectional sync with conflict handling |

## What the samples do *not* show

Read the samples as **illustrations of intended style**, not as working programs.
They are written in the language Flowcode is growing into, and a good deal of
what they express does not execute yet.

The clearest way to see this is to compare source size to compiled size:

| Sample | Source lines | Instructions | Lines dropped after `stop` |
|--------|-------------:|-------------:|---------------------------:|
| `hello-world` | 12 | 2 | 0 |
| `url-to-markdown` | 92 | 16 | 0 |
| `customer-onboarding` | 102 | 9 | 7 |
| `iot-streaming-automation` | 209 | 29 | 0 |
| `multi-agent-content-pipeline` | 201 | 19 | 11 |
| `ecommerce-order-pipeline` | 258 | 16 | 28 |
| `approval-chain-escalation` | 266 | 21 | 19 |
| `saas-data-sync-engine` | 273 | 38 | 0 |

Most of the shrinkage is expected and healthy — `step`, `use`, `end`, and every
`key = value` line are structural and produce no instruction.

But the last column is not. Those samples contain a `stop` inside a `match`
branch, and because the compiler's unreachable-code check never resets, **the
entire rest of the file is discarded.** `ecommerce-order-pipeline` compiles to 16
instructions from 258 lines and warns 28 times. Compile it yourself and you will
see them:

```bash
fcc samples/ecommerce-order-pipeline/order.fc /tmp/order.fcb
```

So when you run a sample and it exits 0, that means the surviving instructions
executed. It does not mean the workflow you read on screen ran.

Also remember, for every sample:

- The `http.*`, `email.*`, `ai.*` and friends are no-I/O stubs under the CLI.
  Nothing is fetched or sent.
- `match` falls through every branch; `loop` runs its body once.
- The `{{ }}` templates are stored literally.
- The results go into an in-memory store that is destroyed when the process
  exits.

See [Current Limitations](Current-Limitations).

## Using a sample as a starting point

Copy a directory and edit it:

```bash
cp -r samples/url-to-markdown my-workflow
cd my-workflow
```

Three habits worth adopting from the start:

1. **Read every compile warning.** `fcc` exits 0 regardless, so warnings are the
   only signal that lines were dropped.
2. **Check the instruction count** against what you wrote:
   `od -An -tu4 -j8 -N4 my-workflow.fcb`.
3. **Run with `--strict`** to get an accurate list of the integrations your
   workflow actually needs.
