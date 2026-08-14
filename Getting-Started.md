# Getting Started

This page takes you from an empty file to a workflow you wrote yourself. It
assumes `fcc` and `flowcode` are on your `PATH` — see [Installation](Installation)
if not.

## Your first workflow

Create a file called `greeting.fc`:

```
workflow: Greeting

step hello:
    emit
        value = "hello, world"
end

step saved:
    store set
        key = "greeting"
end
```

Compile it:

```bash
fcc greeting.fc greeting.fcb
```

Silence means success. Now run it:

```bash
flowcode run greeting.fcb
```

Silence again, and an exit code of 0. That is a successful run.

```bash
echo $?   # 0
```

## Why did nothing print?

This surprises everyone once. Flowcode has no print statement, and the runtime
logs only warnings and errors by default, so a healthy run says nothing at all.

More importantly: **the state store is in-memory and dies with the process.**
When the run ends, the value you stored under `greeting` is gone. There is no
file to inspect and no command that dumps the store.

That is not a bug you need to work around — it reflects what Flowcode is for. A
workflow is meant to be run by a host application that supplies real plugins and
reads the results out of the store itself. The `flowcode` CLI is a way to check
that a workflow *compiles and executes*, not a way to see what it produced. See
[Running Workflows](Running-Workflows) for the full picture.

So the way to read a run is its **exit code**, not its output.

## Reading what you built

You can see the instructions your source became. The `.fcb` file is small and
regular:

```bash
xxd greeting.fcb
```

```
00000000: 4643 4231 0100 0000 0200 0000 1400 0000  FCB1............
00000010: 0100 0000 000c 0000 0007 0c00 0000 0800  ................
00000020: 0000 6865 6c6c 6f2c 2077 6f72 6c64 6772  ..hello, worldgr
00000030: 6565 7469 6e67                           eeting
```

Two instructions came out of it:

| # | Opcode         | Argument       | Meaning                                |
|---|----------------|----------------|----------------------------------------|
| 0 | `FC_OP_EMIT`   | `hello, world` | Produce a token carrying that text     |
| 1 | `FC_OP_STORE`  | `greeting`     | Write the current token under that key |

Notice what is *not* in there: the words `workflow`, `step`, `hello`, `saved`,
or `set`. Step names are labels for you and other readers — they generate no
instruction. This is worth internalizing early, because it explains a lot of
Flowcode's behavior. See [Execution Model](Execution-Model).

## The two-command loop

Every Flowcode session is the same two commands:

```bash
fcc workflow.fc workflow.fcb   # compile
flowcode run workflow.fcb      # run
```

If you find yourself doing this constantly, a shell function helps:

```bash
fcrun() { fcc "$1" /tmp/out.fcb && flowcode run /tmp/out.fcb; }
```

Then `fcrun greeting.fc`.

## Making it do something real

Add a step that calls out to the world. Change `greeting.fc` to:

```
use http

workflow: Greeting

step page:
    http.get
        url = "https://example.com"
end

step saved:
    store set
        key = "page"
end
```

Compile and run it. It succeeds — but **it did not fetch anything.**

The `flowcode` CLI registers no-I/O stubs for the standard integration names.
`http.get` here logged the call and passed the token through. A shipped binary
that actually made network requests when you ran an example would be a nasty
surprise, so the stubs are the deliberate default.

To get real behavior you load a plugin library that exports `http.get`. That is
covered in [Plugins and Integrations](Plugins-and-Integrations).

There is a second, subtler thing to notice here. Even with a real `http.get`
plugin, that `store` would **not** save the fetched page: the runtime discards a
call's return value. What it stores is the empty `{}` token the CLI seeds at
startup. Only `emit` and `transform` set the token — see
[Execution Model](Execution-Model#the-token). This is the kind of gap that makes
[Current Limitations](Current-Limitations) worth reading early.

To prove to yourself that the stubs are what ran, use strict mode, which turns
them off:

```bash
flowcode run greeting.fcb --strict
```

```
[flowcode:ERROR] ip=0 FC_ERR_PLUGIN_NOT_FOUND: http.get
error: workflow failed at instruction 0: FC_ERR_PLUGIN_NOT_FOUND — http.get
```

`--strict` is the honest check: it tells you exactly which integrations your
workflow needs and has not been given.

## When you make a mistake

Typo a keyword:

```
step a:
    emmit
        value = "x"
end
```

```
warning: line 4: unrecognized line: emmit
compilation completed with 1 diagnostic(s)
```

**It is a warning, and compilation still succeeds** with exit code 0. The
compiler skips the line and produces a program without it. This is the single
most important thing to know about `fcc`: it is permissive, and a clean exit code
does not mean it understood everything you wrote.

Get in the habit of reading every warning. See [The Compiler](The-Compiler).

Two things *are* hard errors that fail the build:

```
error: line 8: duplicate step name "a" (first defined at line 3)
compilation completed with errors
```

and a `match` or `loop` whose jump target lands past the end of the program.

## Where to go next

- **[Language Guide](Language-Guide)** — the full syntax, keyword by keyword.
- **[Current Limitations](Current-Limitations)** — read before building anything
  you intend to rely on. `match` does not yet branch and `loop` does not yet
  iterate, and you want to know that now rather than later.
- **[Sample Workflows](Sample-Workflows)** — eight worked examples.
