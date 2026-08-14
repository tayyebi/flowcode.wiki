# Language Guide

The complete Flowcode syntax. Every section states what a construct **compiles
to**, because in Flowcode that gap matters: several keywords are documentation
for the reader and generate no instruction at all.

## The shape of a file

```
use http                    ← module declarations (optional)
use email

workflow: OrderPipeline     ← the workflow name (optional)

trigger:                    ← what starts it (optional, documentation only)
    webhook "/orders/new"
end

step validate:              ← the actual work
    transform validate.order
end

step saved:
    store set
        key = "order"
end
```

## Lexical rules

Flowcode is **line-oriented**. The compiler reads one line at a time, trims the
whitespace off both ends, and decides what that line means on its own.

Three consequences worth knowing up front:

- **Indentation is cosmetic.** It is trimmed before anything is examined. Indent
  for readability; it carries no meaning.
- **There are no comments.** Flowcode has no comment syntax. A line the compiler
  does not recognize produces a `warning: unrecognized line` and is skipped, so a
  stray note technically survives compilation — but it makes noise every build.
  Put explanation in step names and in a README instead.
- **One construct per line.** You cannot put two directives on one line.

## Values and quoting

Values are written `key = value`:

```
url = "https://example.com"
retry = 3
model = gpt-4
```

Surrounding double quotes are stripped; everything else is taken literally as
text. There are no numbers, booleans, or expressions — `retry = 3` stores the
two characters `3` if it is stored at all, and `retry = 1 + 2` stores the literal
text `1 + 2`.

### `{{ }}` templates are not substituted

You will see this style throughout the samples:

```
key = "order.{{validated.id}}"
```

It reads as interpolation, and it is intended to become interpolation. **Today it
is not.** The braces are stored as literal characters — that key is written to
the state store as the 22-character string `order.{{validated.id}}`, not as
`order.4711`.

Use the syntax if you want your workflows to read the way they eventually will
behave, but do not write a workflow whose correctness depends on substitution
happening. See [Current Limitations](Current-Limitations).

---

## Declarations

### `use`

```
use http
use email
```

Declares that the workflow depends on a module. **Compiles to nothing.** It is
documentation: it tells a reader, and eventually a packaging tool, which
integrations this file needs. Omitting `use` does not stop you from calling
`http.get`, and including it does not make `http.get` available.

The useful discipline is to list every module you call, so the head of the file
is an accurate dependency list.

### `workflow:`

```
workflow: OrderPipeline
```

Names the workflow. **Compiles to nothing** — the name does not appear in the
bytecode. One per file by convention.

### `trigger:`

```
trigger:
    webhook "/orders/new"
end
```

Describes what starts this workflow. The `trigger:` line itself compiles to
nothing, but note that **`webhook` inside it does compile to a call
instruction** — it is treated as a plugin call like any other. Under the CLI's
built-in stubs that call is a harmless no-op.

Flowcode has no built-in scheduler or listener. Nothing in the runtime reads a
trigger block and starts serving HTTP. Actually triggering a workflow is the host
application's job.

`cron` and `schedule` are recognized as keywords and likewise compile to nothing.

---

## Steps

```
step validate:
    transform validate.order
end
```

A `step` gives a name to the work inside it. **It compiles to nothing.** Only the
directives *inside* it produce instructions.

Step names must be unique within a file — a duplicate is one of only two hard
compile errors:

```
error: line 8: duplicate step name "a" (first defined at line 3)
```

Names are for readers. Nothing at runtime can look a step up by name, and no
instruction can jump to one.

The `end` keyword closes a block and compiles to nothing. Blocks are not really
nested by the compiler — `end` is skipped wherever it appears — so a missing or
extra `end` usually will not produce an error. It will just quietly change which
lines a parameter lookup scans.

---

## Directives

These are the six things that actually produce instructions.

### `emit` — produce a value

```
step greeting:
    emit
        value = "hello, world"
end
```

Compiles to **`FC_OP_EMIT`** carrying the text of `value`. That text becomes the
current token, which every later step operates on.

If you omit `value`, the token is the literal string `complete`:

```
step done:
    emit          ← token becomes "complete"
end
```

A second `metadata = ...` parameter is conventional in the samples. It is
**ignored** — only `value` reaches the bytecode.

### `store` — save the value

```
step saved:
    store set
        key = "greeting"
end
```

Compiles to **`FC_OP_STORE`** using `key` as the state store key. The word `set`
after `store` is ignored; `store` alone works identically.

If you omit `key`, the value is stored under `last_token`.

Storing requires a token. If nothing has produced one yet, the run fails:

```
error: workflow failed at instruction 0: FC_ERR_MISSING_TOKEN — store requires a token
```

The CLI seeds an empty `{}` token to soften this, so a `store`-first workflow
still runs — unless you pass `--strict`, which removes the seed.

The store is **in-memory and per-run**. See [Execution Model](Execution-Model).

### Plugin calls — do outside work

Any dotted name is a call:

```
step page:
    http.get
        url = "https://example.com"
        accept = "text/html"
end
```

Compiles to **`FC_OP_CALL`** carrying the name `http.get`.

**The parameters do not reach the bytecode.** `url` and `accept` are discarded by
the compiler — the instruction is nothing but the name. A plugin has no way to
read `url = "https://example.com"`; if it needs that address, the address has to
be *in the token*, not in the source's parameters. See
[Plugins and Integrations](Plugins-and-Integrations) for what this means in
practice.

**The plugin's return value does become the next token**, the same as
`transform`:

```
step url:
    emit
        value = "https://example.com"
end

step page:
    http.get        ← whatever the plugin returns is now the token
end

step saved:
    store set
        key = "page"
end
```

The built-in stubs make this easy to miss: since a stub always echoes the token
it was given, a call to `http.get` under the default CLI plugins looks like a
no-op — it is, until a real plugin is loaded. See
[Plugins and Integrations](Plugins-and-Integrations) for a working `http.get`.

The name must contain a dot. `webhook` is the one exception, accepted bare
because it is the standard trigger name.

A call to a name with no registered plugin halts the run:

```
error: workflow failed at instruction 0: FC_ERR_PLUGIN_NOT_FOUND — acme.doThing
```

This happens for your own plugin names even without `--strict` — the built-in
stubs only cover the standard integration names listed in
[Plugins and Integrations](Plugins-and-Integrations).

### `transform` — reshape the value

```
step validated:
    transform validate.order
        input = extracted
end
```

Compiles to **`FC_OP_TRANSFORM`** carrying the name `validate.order`.

At runtime the name is looked up in the same plugin registry as a call, and its
result becomes the new token exactly like a call's does. The one difference is
what happens when the name is not registered:

- **A call with no matching plugin halts the run** with `FC_ERR_PLUGIN_NOT_FOUND`.
- **A transform with no matching plugin passes the token through and keeps
  going.** Transforms are safe by default; calls are not.

The flip side of that safety: an unregistered transform is completely silent. The
run succeeds and the step does nothing. If a `transform` seems to have no effect,
confirm the name is actually registered — nothing will tell you it was not.

Given that a call and a transform now behave the same way for the token, the
practical difference is which failure mode you want: `transform` for a step
that is fine being skipped, a dotted call for one that should halt the workflow
if the integration is missing.

Bare `transform` with no name is an explicit identity step.

As with calls, parameters like `input = extracted` are discarded.

### `await` — wait for something external

```
step reviewed:
    await form.submit
        form_id = "customer_review"
end
```

Compiles to **`FC_OP_AWAIT`**, with no argument. Note that the `form.submit`
after it is part of the same line and is *not* separately compiled into a call.

**`await` does not currently suspend the run.** It pushes the frame onto the
scheduler queue and immediately continues to the next instruction. Nothing
dequeues it. Write it to express intent; do not rely on it to block. See
[Current Limitations](Current-Limitations).

### `match` — branch on a value

```
match reviewed.status
    approved ->
        step approvedData:
            transform merge
        end

    rejected ->
        step notify:
            email.send
        end
end
```

Compiles to a single **`FC_OP_ROUTE`** whose jump target is *the next
instruction*. The value being matched (`reviewed.status`) is not compiled in, and
neither are the branch labels — `approved ->` and `rejected ->` lines compile to
nothing.

**The practical effect is that `match` does not choose.** Execution jumps forward
by one and then falls through *every* branch in order. In the example above, the
`transform merge` runs and then `email.send` runs too.

This is the most important thing to understand about the current language. Write
`match` for the reader, and structure workflows so that falling through all
branches is harmless, until real conditional routing lands.

### `loop` — repeat over a collection

```
step uploaded:
    loop doc in validated.documents
        storage.upload
            bucket = "customer-docs"
    end
end
```

Compiles to **`FC_OP_LOOP`** whose target is, again, the next instruction. The
iteration variable and the collection are not compiled in.

**`loop` does not iterate.** It jumps forward by one — the body runs exactly
once. `continue` and `break` are recognized keywords that compile to nothing.

---

## Error handling

### Inline form

```
step page:
    http.get
    on_error retry
end
```

Compiles to an **`FC_OP_STORE`** with the key `on_error:retry`. It records the
intent in the state store. It does not install a handler.

### Block form

```
step page:
    http.get

    on_error
        retry = 3
        timeout = 30
        fallback = "cached"
end
```

Compiles to one **`FC_OP_STORE`** per strategy present, under the keys
`__on_error.retry`, `__on_error.timeout`, and `__on_error.fallback`. The
*values* — `3`, `30`, `"cached"` — are not compiled in.

An `on_error` block with none of the three recognized strategies warns:

```
warning: on_error block with no strategy (retry, timeout, or fallback)
```

A bare `retry` outside an `on_error` block also warns:

```
warning: standalone retry outside on_error block; wrap in on_error for proper handling
```

**No retry is currently performed by the runtime.** A failing plugin call halts
the run regardless of what you declared. `timeout` and `compensate` are
recognized keywords that compile to nothing.

### `stop`

```
    rejected ->
        email.send
        stop
```

Marks the end of a path. **Compiles to nothing**, and everything after it up to
the next `step` or the next `match` arm (`name ->`) is treated as unreachable:

```
warning: line 61: unreachable code after stop
```

That reset point matters: `stop` ends the *current* branch, not the file. Code
in the next `step`, or the next arm of the same `match`, is reachable and
compiles normally.

```
match reviewed.status
    rejected ->
        email.send
        stop
    approved ->
        step approved:      ← reachable; stop only ended the rejected arm
            transform merge
        end
end
```

`else` and `default` are recognized keywords that compile to nothing.

---

## `parallel`

```
parallel:

    step crmRecord:
        crm.createCustomer
    end

    step welcomeEmail:
        email.send
    end

end
```

**Compiles to nothing.** The steps inside run sequentially, in the order written,
exactly as if the `parallel:` line were absent. The runtime is single-threaded
and its scheduler is a deterministic FIFO queue.

Use it to express that ordering does not matter. Do not use it expecting speed.

---

## Quick reference

| Syntax | Compiles to | Notes |
|--------|-------------|-------|
| `use X` | — | Documentation |
| `workflow: X` | — | Documentation |
| `trigger:` | — | But `webhook` inside compiles to a call |
| `step X:` | — | Label only; must be unique |
| `end` | — | Block close |
| `emit` | `FC_OP_EMIT` | Uses `value`; defaults to `complete` |
| `store` | `FC_OP_STORE` | Uses `key`; defaults to `last_token` |
| `a.b` | `FC_OP_CALL` | Params discarded; result becomes token; missing plugin halts |
| `transform X` | `FC_OP_TRANSFORM` | Params discarded; result becomes token; missing plugin passes through |
| `await` | `FC_OP_AWAIT` | Does not actually suspend |
| `match X` | `FC_OP_ROUTE` | Jumps to next instruction; does not branch |
| `loop X in Y` | `FC_OP_LOOP` | Jumps to next instruction; does not iterate |
| `on_error X` | `FC_OP_STORE` | Records intent only |
| `stop` | — | Discards the rest of the current branch |
| `parallel:` | — | Runs sequentially |
| `cron`, `schedule` | — | Documentation |
| `continue`, `break` | — | Documentation |
| `else`, `default` | — | Documentation |
| `timeout`, `compensate` | — | Recognized, no effect |

## Next

- [Execution Model](Execution-Model) — how a run proceeds.
- [Current Limitations](Current-Limitations) — the gaps, collected.
