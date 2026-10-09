# Sample Workflows

Eight worked examples live in this wiki, under [`examples/`](examples).
Each directory holds one `.fc` file and a README explaining it. The
[playground](https://github.com/tayyebi/flowcode-playground) runs them with
no toolchain at all — paste one into a project and press Run.

## Running them locally

```bash
git clone https://github.com/tayyebi/flowcode.wiki.git
fcc flowcode.wiki/examples/hello-world/hello.fc hello.fcb
flowcode run hello.fcb
```

## Suggested reading order

**1. [`hello-world`](examples/hello-world) — two instructions, no plugins. Start here to confirm your
binaries work.

**2. [`url-to-markdown`](examples/url-to-markdown) — a form takes a website address, the workflow fetches
the page, strips the HTML tags and page furniture, and stores the Markdown. The
smallest realistic "human input → work → persisted result" shape.

**3. [`customer-onboarding`](examples/customer-onboarding) — the guided tour: validation, human review,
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

| Sample | Source lines | Instructions |
|--------|-------------:|-------------:|
| `hello-world` | 12 | 2 |
| `url-to-markdown` | 92 | 16 |
| `customer-onboarding` | 102 | 16 |
| `multi-agent-content-pipeline` | 201 | 26 |
| `iot-streaming-automation` | 209 | 29 |
| `saas-data-sync-engine` | 273 | 38 |
| `approval-chain-escalation` | 266 | 37 |
| `ecommerce-order-pipeline` | 258 | 37 |

The shrinkage is expected and healthy: `step`, `use`, `end`, `workflow:`, and
every `key = value` line are structural and produce no instruction — a `match`
or `on_error` block full of parameters compiles down to just its directive
lines. Run `fcc` on any sample yourself and read the diagnostics; none of them
currently warn.

So when you run a sample and it exits 0, that means every directive in the file
compiled to an instruction and ran. What still does not match the *reading* of
the file:

- The `http.*`, `email.*`, `ai.*` and friends are no-I/O stubs under the CLI.
  Nothing is fetched or sent, so a call or transform to any of them just echoes
  its input token back.
- `match` falls through every branch; `loop` runs its body once.
- The `{{ }}` templates are stored literally.
- The results go into an in-memory store that is destroyed when the process
  exits.

See [Current Limitations](Current-Limitations).

## Using a sample as a starting point

Copy a directory and edit it:

```bash
cp -r flowcode.wiki/examples/url-to-markdown my-workflow
cd my-workflow
```

Three habits worth adopting from the start:

1. **Read every compile warning.** `fcc` exits 0 regardless, so warnings are the
   only signal that lines were dropped.
2. **Check the instruction count** against what you wrote:
   `od -An -tu4 -j8 -N4 my-workflow.fcb`.
3. **Run with `--strict`** to get an accurate list of the integrations your
   workflow actually needs.
