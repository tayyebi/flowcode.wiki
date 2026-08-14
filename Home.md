# Flowcode

**Flowcode is an automation language.** You describe a piece of work as a
sequence of named steps — fetch this, ask a human that, save the result — and
the Flowcode toolchain compiles your description into bytecode and runs it on a
small, predictable virtual machine.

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

Two commands turn that into a running program:

```bash
fcc greeting.fc greeting.fcb
flowcode run greeting.fcb
```

## Start here

If you have never used Flowcode, read these three pages in order. Half an hour
gets you from nothing to a workflow of your own.

1. **[Installation](Installation)** — get `fcc` and `flowcode` onto your machine.
2. **[Getting Started](Getting-Started)** — write, compile, and run your first workflow.
3. **[Language Guide](Language-Guide)** — the complete syntax.

## Reference

| Page | What it covers |
|------|----------------|
| [Language Guide](Language-Guide) | Every keyword, with what each one compiles to |
| [Execution Model](Execution-Model) | Tokens, steps, the state store — how a run actually proceeds |
| [The Compiler](The-Compiler) | Using `fcc`, reading its diagnostics |
| [Running Workflows](Running-Workflows) | Using `flowcode run`, strict mode, exit codes |
| [Plugins and Integrations](Plugins-and-Integrations) | Making a workflow do real work |
| [Errors and Troubleshooting](Errors-and-Troubleshooting) | Every error code, and what to do about it |
| [Sample Workflows](Sample-Workflows) | The shipped examples, and what each one teaches |
| [Current Limitations](Current-Limitations) | What the language does not do yet — **read this before you build anything real** |
| [FAQ](FAQ) | Short answers to common questions |

## Is Flowcode a programming language?

Not in the usual sense, and it is not trying to be. Flowcode has no arithmetic,
no variables you assign to, no user-defined functions, and no expressions. You
cannot write a sort routine in it. That is deliberate.

What it has instead is a vocabulary for the shape of automated work:

- a **step** — a named unit of work
- a **token** — the value handed from one step to the next
- a **call** — handing that value to an outside system
- a **transform** — reshaping the value
- a **store** — keeping the value somewhere it can be read later

The most accurate label is **declarative workflow orchestration language**, and
the honest short version is **automation language** — which is what this wiki
calls it. Flowcode is to a workflow what SQL is to a query or what a Dockerfile
is to an image: a small declarative notation for one domain, deliberately
missing the general-purpose machinery, and readable by people who would not call
themselves programmers.

The practical consequence: Flowcode does not do the work. It *describes and
sequences* the work, and plugins do it. A Flowcode file is the orchestration; the
`http.get` behind it is ordinary code in an ordinary language. See
[Plugins and Integrations](Plugins-and-Integrations).

## A caution about maturity

Flowcode is new, and the gap between what its syntax *expresses* and what the
runtime *executes today* is real and wide. `match` currently falls through every
branch rather than choosing one. `loop` does not iterate. `{{ }}` templates are
not substituted. None of this is hidden in this wiki — every page states what a
construct compiles to, and [Current Limitations](Current-Limitations) collects
the gaps in one place.

Read that page before you write a workflow you intend to depend on.
