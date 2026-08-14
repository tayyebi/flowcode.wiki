# Current Limitations

Flowcode's syntax expresses more than its runtime executes. This page collects
every gap in one place.

None of this is hidden or shameful — it is what an early language looks like. But
you should know it before writing a workflow you intend to depend on, because
several of these fail **silently**: the workflow compiles, runs, exits 0, and
does something other than what it reads like.

## The short version

| You write | It reads as | It actually does |
|-----------|-------------|------------------|
| `match x` | Choose a branch | Runs **every** branch in order |
| `loop x in y` | Iterate | Runs the body **once** |
| `await form.submit` | Suspend until submitted | Continues immediately |
| `parallel:` | Run concurrently | Runs sequentially |
| `on_error retry = 3` | Retry on failure | Records the intent; never retries |
| `url = "…"` | Pass a parameter | Discarded at compile time |
| `http.get` then `store` | Save what was fetched | Call's result is discarded; store fails |
| `key = "x.{{y.id}}"` | Interpolate | Stores the literal braces |
| `stop` | End this path | Discards the **rest of the file** |
| `trigger: webhook "…"` | Listen for requests | Nothing listens |

## The details

### `match` does not branch

It compiles to a single jump whose target is the next instruction — a no-op. The
matched value and the branch labels are not compiled in at all. Execution falls
through every arm in sequence.

```
match reviewed.status
    approved ->
        step a:
            emit
                value = "approved"
        end
    rejected ->
        step b:
            emit
                value = "rejected"
        end
end
```

Both emits run. The surviving token is `rejected`, from the last arm, regardless
of any data.

**Working within it:** structure workflows so falling through all arms is
harmless. Do not use `match` to guard a destructive action — the guard does not
hold. If a real decision is needed today, make it inside a plugin.

### `loop` does not iterate

Same mechanism: a jump to the next instruction. The body executes once. The
iteration variable and collection are not compiled in. `continue` and `break`
compile to nothing.

**Working within it:** put the iteration inside a plugin. A single
`storage.uploadAll` that loops internally is honest; a Flowcode `loop` around
`storage.upload` is not.

### `await` does not wait

It compiles to an instruction that pushes the current frame onto the scheduler
queue and then continues immediately. Nothing dequeues it.

The scheduler is real — a deterministic FIFO of 128 frames — it is simply not
driven by anything yet. So a human-in-the-loop workflow does not pause for the
human; it runs straight through as if the form came back instantly.

**Working within it:** if you genuinely need to wait for an external event, split
the workflow into two files and let your host application run the second one when
the event arrives.

### `parallel` is sequential

The `parallel:` line compiles to nothing. Its steps run in written order on a
single thread.

**Working within it:** use it as documentation that ordering is not significant.
Never rely on it for throughput.

### Call parameters are discarded

This is the widest gap between how Flowcode reads and how it runs.

```
http.get
    url = "https://example.com"
    accept = "text/html"
```

compiles to one instruction whose entire content is the name `http.get`. Both
parameters are dropped by the compiler, and the plugin ABI
(`fn(const fc_token_t *in, fc_token_t *out)`) has no parameter argument to
receive them anyway.

Only four things become arguments in the whole language: `emit`'s `value`,
`store`'s `key`, the name after `transform`, and a call's name.

**Working within it:** one plugin per concrete job. `fetch.productPage` that
knows its own URL, rather than a general `http.get` you hoped to configure. Or
pass configuration through the token, which every plugin does receive.

### A plugin call's result is discarded

The VM invokes a call's plugin and then throws away the token it returned. Only
`emit` and `transform` change the current token.

So the most natural thing you would write does not work:

```
step page:
    http.get          ← runs, result discarded
end
step saved:
    store set         ← FC_ERR_MISSING_TOKEN — nothing produced a token
        key = "page"
end
```

Combined with discarded parameters, a call today is a bare name that triggers a
side effect and yields nothing. It cannot take input configuration or return
output.

**Working within it:** invoke anything that must produce data as a `transform`
instead of a dotted call. The same plugin function can be registered under both
names. Note that the CLI's `{}` default token hides this in the samples — they
store the seeded empty token rather than any fetched content, which is why they
run cleanly while doing nothing.

### `{{ }}` templates are not substituted

They are stored as literal characters.

```
store set
    key = "order.{{validated.id}}"
```

writes to the key `order.{{validated.id}}` — 22 characters, braces included —
not `order.4711`.

**Working within it:** use static keys. A workflow that stores every run under
the same key is at least predictable; one that stores under a literal
`{{...}}` key looks correct and is not.

### `stop` discards the rest of the file

After a `stop`, every subsequent line is dropped as unreachable — and the check
does **not** reset at the next `step`. So a `stop` inside one `match` branch
silently deletes the entire remainder of your workflow.

The shipped `customer-onboarding` sample hits this: it emits seven
`unreachable code after stop` warnings and compiles to far less than it appears
to contain.

**Working within it:** do not use `stop` unless it is genuinely the last thing in
the file. Watch for `unreachable code after stop` warnings — they are the symptom.

### There is no way to read state

The language has `store` but no corresponding load. The state store is write-only
from Flowcode; only an embedding C host can read it with `fc_state_get`.

This also means the `__error.<ip>` records the runtime writes on failure —
"errors as state" — cannot yet be inspected by the workflow that produced them.

### There is no data flow between steps

There is exactly one token in flight. A step cannot reference an earlier step's
output:

```
transform combine
    crm = crmRecord        ← not real; discarded
    email = welcomeEmail   ← not real; discarded
```

By the time this runs, both of those values are long gone. The samples are
written this way to show the intended eventual shape of the language.

### `on_error` installs no handler

Inline `on_error retry` compiles to a store under the key `on_error:retry`. The
block form stores under `__on_error.retry`, `__on_error.timeout`, and
`__on_error.fallback` — without their values. Nothing reads these keys. A failing
plugin call halts the run.

The VM source is explicit that this is pending: plugin failures are meant to
route to an error handler once handler targets exist in the bytecode.

### Triggers start nothing

`trigger:`, `cron`, `schedule`, and `webhook` describe what *should* start a
workflow. There is no daemon, listener, or scheduler in Flowcode. Starting a
workflow is entirely the host's job — in practice, `cron` calling `flowcode run`,
or your own program embedding the runtime.

### The compiler accepts almost anything

`fcc` is line-oriented pattern matching, not parsing. Unrecognized lines warn and
are dropped, with exit code 0. Only duplicate step names and out-of-range jump
targets fail a build. Malformed blocks, missing `end`s, and misspelled keywords
all compile "successfully".

**Working within it:** treat any `fcc` output as failure in scripts and CI.

### There is no comment syntax

Every explanatory line warns on every build. Use step names to carry meaning, and
put prose in a README beside the workflow.

## What does work, reliably

It is a short list, but it is solid:

- **`emit` → `transform` → `store`** — a single value flowing through a sequence
  of named steps is fully implemented and dependable. Note the shape: `transform`,
  not calls, is what carries data.
- **Plugin dispatch by name**, with a clear distinction between calls (halt if
  missing) and transforms (pass through if missing).
- **Bytecode validation** — headers, versions, opcodes, and every argument
  reference are checked before a single instruction runs. Corrupt files are
  rejected up front, not mid-run.
- **Structured errors** with codes, instruction indices, and messages.
- **Determinism** — same bytecode, same behavior, every time. No concurrency, no
  scheduling nondeterminism.

A linear pipeline of `emit` and `transform` steps is the shape Flowcode executes
faithfully today. Branching, iteration, waiting, parameterization, and
data-producing calls are the shape it currently only *describes*.

## Using Flowcode anyway

It is genuinely useful for:

- **Sketching automation** in a notation non-programmers can read and review.
- **Linear pipelines** where each data-carrying step is a `transform`.
- **Embedding a small deterministic sequencer** in a C application.

It is not ready for workflows where a wrong branch, a skipped retry, or a
literal `{{...}}` key would cause real damage. Read a workflow as *documentation
that also executes a subset of itself*, and you will not be caught out.
