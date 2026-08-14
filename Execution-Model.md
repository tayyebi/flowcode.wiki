# Execution Model

How a Flowcode program actually runs. Understanding this makes the language's
behavior — including its surprises — predictable.

## The token

There is exactly **one value in flight at a time**, called the token. Every
instruction either produces it, consumes it, transforms it, or passes it along.

```
step a:
    emit
        value = "hello"     ← token is now "hello"
end

step b:
    transform upper         ← token is whatever `upper` returned
end

step c:
    store set
        key = "greeting"    ← that token is written to the store
end
```

This is the mental model that matters most. When you read a Flowcode file, trace
one value moving down the page. There are no variables, no scopes, and no way to
hold two values at once and combine them later.

That is why `step c` can store the result of `step b` without naming it: there is
nothing else it *could* store.

It also explains a limitation that catches people out. This does not do what it
looks like:

```
step crmRecord:
    crm.createCustomer
end

step welcomeEmail:
    email.send
end

step combined:
    transform combine
        crm = crmRecord            ← not real; params are discarded
        email = welcomeEmail       ← not real
end
```

By the time `combined` runs, `crmRecord`'s output is gone — `email.send`
replaced it. A step cannot reach backwards for an earlier step's result. The
samples are written in this style to show the intended eventual shape of the
language, not a working data-flow feature.

### Where the token starts

At the start of a run there is no token. The first `emit` creates one.

The `flowcode` CLI softens this by seeding an empty `{}` token, so a workflow
that stores before it emits still runs. `--strict` removes the seed, and then a
leading `store` fails with `FC_ERR_MISSING_TOKEN`.

## The instruction pointer

A run is a single frame with an instruction pointer starting at 0. The VM loops:
read the instruction at `ip`, execute it, advance.

Most instructions advance by one. `FC_OP_ROUTE` and `FC_OP_LOOP` set `ip`
directly to their target instead. The run ends when `ip` walks off the end of the
program — that is the only normal exit.

There is no call stack. Nothing returns anywhere.

### Why `match` falls through

`match` compiles to a `ROUTE` whose target is the next instruction. So the jump
is a no-op, and the branches below it are simply the instructions that follow —
all of them, one after another.

The bytecode from a two-branch `match`:

| # | Opcode | Argument | |
|---|--------|----------|---|
| 0 | `EMIT` | `first` | |
| 1 | `ROUTE` | → 2 | the `match` |
| 2 | `EMIT` | `yes-branch` | first arm |
| 3 | `EMIT` | `no-branch` | second arm — **also runs** |
| 4 | `STORE` | `result` | |

The stored value is `no-branch`, from the last arm, whatever the data said. The
routing machinery in the VM is real and bounds-checked; the compiler simply has
no conditional targets to give it yet.

## The state store

The store is a flat key-value map, held in memory, created fresh for each run and
destroyed when the run ends.

```
store set
    key = "greeting"
```

Keys are strings. Values are raw bytes — whatever the token held. Entries support
a TTL, though the language has no syntax to set one, so from `.fc` source
everything is stored without expiry.

**There is no way to read from the store in Flowcode.** There is no `load` or
`get` directive. The store is write-only from the language's point of view.

This is the point that most changes how you should think about the CLI. Reading
values back is done in C by the host application embedding the runtime:

```c
const void *value;
uint32_t size;
fc_state_get(state, "greeting", &value, &size);
```

So `flowcode run` is a *validation* tool — it proves a workflow compiles and
executes without error. It is not how you get results out. A real deployment
embeds the runtime and reads the store itself.

### The error key

When a plugin call fails, the runtime writes a record to the store under
`__error.<instruction_index>`, in the form `FC_ERR_PLUGIN_NOT_FOUND: http.get`.
The intent is that a workflow could inspect its own failure — errors as state
rather than as an opaque exit code. Since the language cannot read the store yet,
this is currently only visible to an embedding host.

## The scheduler

The runtime has a deterministic FIFO queue of frames, 128 slots.

`await` pushes the current frame onto it. Nothing pops it, and execution
continues to the next instruction immediately. So the queue is machinery waiting
for the language to use it: today `await` is effectively a no-op that documents
intent.

Everything runs on one thread, in the order written. `parallel:` blocks included.

## Plugins

Calls and transforms are resolved by name against a plugin registry at the moment
the instruction executes.

A plugin is a C function:

```c
fc_plugin_result_t my_call(const fc_token_t *in, fc_token_t *out);
```

It receives the current token and produces the next one. That is the entire
interface — which is why call parameters do not matter to the runtime: there is
nowhere in the ABI to put them.

The two instruction types differ in two ways that matter a great deal:

| | Result | Plugin missing |
|---|---|---|
| `FC_OP_CALL` | **Discarded** — token unchanged | **Halt** — `FC_ERR_PLUGIN_NOT_FOUND` |
| `FC_OP_TRANSFORM` | Becomes the new token | Pass token through, continue |

The first row is easy to miss and hard to debug. The VM invokes a call's plugin
and then throws away what it returned. A call is a side effect; it cannot produce
a value.

So the intuitive pipeline does not work:

```
step page:
    http.get          ← runs, result discarded
end
step saved:
    store set         ← FC_ERR_MISSING_TOKEN
        key = "page"
end
```

Only `emit` and `transform` put a value into the token. Anything that needs to
produce data for a later step must be written as a `transform`.

See [Plugins and Integrations](Plugins-and-Integrations).

## Limits

| Limit | Value |
|-------|-------|
| Tokens per run | 1024 |
| Scheduler queue | 128 frames |
| Plugin/transform name length | 255 bytes |
| Store key length | 255 bytes |

Exceeding the token arena gives `FC_ERR_ARENA_FULL`. Since each `emit` and each
successful `transform` takes one slot and nothing is reclaimed, a run is capped at
roughly 1024 value-producing instructions.

## The bytecode file

`.fcb` is a flat binary: a 16-byte header, a packed instruction array, then one
blob holding every argument.

```
magic   "FCB1"           4 bytes
version 1                2 bytes, little-endian
reserved                 2 bytes
instruction_count        4 bytes, little-endian
arg_blob_size            4 bytes, little-endian

instructions             9 bytes each:
    opcode               1 byte
    arg_offset           4 bytes, little-endian
    arg_length           4 bytes, little-endian

arg_blob                 raw bytes
```

Each instruction points into the blob rather than carrying its argument. The
runtime validates the header and every offset before running anything, so a
truncated or corrupt file is rejected up front rather than mid-run.

The opcodes:

| Value | Opcode |
|-------|--------|
| `0x01` | `FC_OP_EMIT` |
| `0x02` | `FC_OP_AWAIT` |
| `0x03` | `FC_OP_CALL` |
| `0x04` | `FC_OP_TRANSFORM` |
| `0x05` | `FC_OP_ROUTE` |
| `0x06` | `FC_OP_LOOP` |
| `0x07` | `FC_OP_STORE` |

Seven instructions is the whole machine. `xxd` on a small `.fcb` is genuinely
readable, and it is the fastest way to check what your source actually became.
