# Running Workflows

`flowcode` executes a compiled `.fcb` file.

```bash
flowcode run <file.fcb> [--strict]
```

`run` is the only subcommand. There is no `--version`, no `--help` (running with
no arguments prints usage), and no way to pass input to a workflow.

```bash
flowcode run greeting.fcb
```

## Exit codes

| Code | Meaning |
|------|---------|
| `0` | The workflow ran to completion. |
| `1` | The bytecode failed to load, or execution failed. |

**The exit code is the result.** A successful run prints nothing.

## What a successful run looks like

```bash
$ flowcode run greeting.fcb
$ echo $?
0
```

Nothing. The runtime logs at WARN and above, and the CLI has no flag to lower
that threshold, so the INFO-level lifecycle messages (`vm starting, 2
instructions`) are not reachable from the command line. Silence is health.

## What a failed run looks like

Two lines — one from the runtime's logger, one from the CLI:

```
[flowcode:ERROR] ip=0 FC_ERR_PLUGIN_NOT_FOUND: acme.doThing
error: workflow failed at instruction 0: FC_ERR_PLUGIN_NOT_FOUND — acme.doThing
```

`ip=0` and `instruction 0` are the **instruction index**, not a source line
number. There is no mapping back to your `.fc` file. To find the offending step,
count instructions in the bytecode — remember that `step`, `use`, `workflow:`,
and `parallel:` produce none. See [The Compiler](The-Compiler) on reading `.fcb`.

Every code is listed in [Errors and Troubleshooting](Errors-and-Troubleshooting).

## Built-in plugin stubs

By default the CLI registers no-I/O stubs for the standard integration names:

```
http.get      http.post     http.put      http.delete
email.send
crm.addNote   crm.createCustomer
storage.upload
form.render   form.submit
ai.generate   ai.extract
memory.fetch  memory.store
mqtt.publish  mqtt.subscribe
webhook
```

Each logs the call at DEBUG level and passes the token through unchanged. They do
no I/O whatsoever.

This is why the shipped samples run out of the box with no credentials and no
network — and why **`flowcode run` never actually fetches, sends, or uploads
anything.** A released binary that made real network calls when you tried an
example would be a genuinely bad surprise.

Note that the stub list is exactly those names. Your own `acme.doThing` is not
stubbed and will halt the run with `FC_ERR_PLUGIN_NOT_FOUND`.

### The default token

The CLI also seeds an empty `{}` token so a workflow that stores before it emits
still runs. Without it, a leading `store` fails with `FC_ERR_MISSING_TOKEN`.

Both conveniences are CLI-level only. Code embedding `fc_vm_*` directly gets
neither.

## Strict mode

```bash
flowcode run workflow.fcb --strict
```

`--strict` turns off the stubs and the default token. Every call must resolve to a
real registered plugin or the run fails.

This is the useful check. Under it, the run tells you precisely which
integrations your workflow depends on and has not been given:

```bash
$ flowcode run onboarding.fcb --strict
[flowcode:ERROR] ip=1 FC_ERR_PLUGIN_NOT_FOUND: http.get
error: workflow failed at instruction 1: FC_ERR_PLUGIN_NOT_FOUND — http.get
```

It reports one at a time — the run halts at the first. Fix and re-run to find the
next.

Use the default mode to check that a workflow's *structure* executes. Use
`--strict` to check what it *needs*.

## Getting results out

You cannot, from the CLI. This is the thing to internalize.

The state store is created per run, lives in memory, and is destroyed when the
process exits. There is no flag to dump it, no output file, and no way to read a
key back from the language itself.

So `flowcode run` answers exactly one question: *does this workflow execute
without error?* That is a real and useful question — it is what `make
test-samples` uses — but it is not "what did my workflow produce?"

Producing results means embedding the runtime in a host program that registers
real plugins and reads the store directly:

```c
#include "flowcode.h"

fc_program_t program;
fc_program_load_file("workflow.fcb", &program);

fc_state_store_t *state = fc_state_create();
fc_plugin_registry_t *plugins = fc_plugins_create();
fc_plugins_load(plugins, "./libhttp.so");

fc_vm_t *vm = fc_vm_create(&program, state, plugins);
fc_vm_run(vm);

const void *value;
uint32_t size;
if (fc_state_get(state, "greeting", &value, &size) == 0) {
    printf("%.*s\n", (int)size, (const char *)value);
}
```

See [Plugins and Integrations](Plugins-and-Integrations).

## Running a workflow repeatedly

Each run is completely independent — fresh store, fresh token arena, no state
carried over. Running the same `.fcb` twice does the same thing twice.

There is no daemon, no scheduler, and nothing that watches for triggers. If you
want a workflow to run every hour, that is `cron`'s job, not Flowcode's — the
`cron` and `schedule` keywords in the language are documentation and start
nothing.

## Debugging checklist

When a workflow does not do what you expect:

1. **Re-read the compile warnings.** Most surprises originate at compile time,
   and `fcc` exits 0 despite them.
2. **Check the instruction count** in the `.fcb` header (offset `0x08`). Far
   fewer than expected usually means a `stop` ended a branch earlier than
   intended — check for a missing `step`/arm boundary right after it.
3. **Run with `--strict`** to see which integrations are missing rather than
   silently stubbed.
4. **Remember what does not happen yet**: `match` falls through all branches,
   `loop` runs its body once, `await` does not wait, `{{ }}` is not substituted,
   and call parameters are discarded. See
   [Current Limitations](Current-Limitations).
