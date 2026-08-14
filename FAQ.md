# FAQ

### Is Flowcode a programming language?

Not really, and not by intention. There is no arithmetic, no variables you assign
to, no expressions, and no user-defined functions. The accurate description is a
**declarative workflow orchestration language** — or plainly, an **automation
language**. See [Home](Home#is-flowcode-a-programming-language).

### What is it actually for?

Describing a sequence of automated work in a notation that non-programmers can
read and review, and executing that description deterministically. The work
itself is done by plugins written in C. Flowcode is the orchestration, not the
implementation.

### Why did my workflow print nothing?

That is success. Flowcode has no print statement, and the runtime logs only
warnings and errors. Check the exit code — `0` means it ran to completion.

### Where did my stored value go?

The state store is in-memory and destroyed when the process exits. There is no
flag to dump it and no way to read it back from the language. Reading results
requires embedding the runtime and calling `fc_state_get`. See
[Running Workflows](Running-Workflows#getting-results-out).

### Why does `http.get` not fetch anything?

The CLI registers no-I/O stubs for the standard integration names so the samples
run with no credentials and no side effects. Real behavior means writing a plugin
and embedding the runtime. Confirm what is stubbed by running with `--strict`.
See [Plugins and Integrations](Plugins-and-Integrations).

### Why did both branches of my `match` run?

Because `match` does not currently branch — it compiles to a jump to the next
instruction, and execution falls through every arm. This is the most consequential
gap in the language today. See [Current Limitations](Current-Limitations).

### Why did my `loop` run only once?

Same reason. `loop` compiles to a jump to the next instruction and does not
iterate. Put the iteration inside a plugin.

### Why does `store` after `http.get` say `FC_ERR_MISSING_TOKEN`?

Most likely nothing had produced a token *before* the call either — a call's
plugin result does become the token, but under the CLI's default stubs
`http.get` only ever echoes what it was given, so if nothing came before it
there is still nothing to store. Add an `emit` earlier, or load a real
`http.get` plugin. See [Plugins and Integrations](Plugins-and-Integrations).

### Why is my `{{ }}` template showing up literally?

Template substitution is not implemented. The braces are stored as characters.
Use static keys.

### Why are my `url = ...` parameters ignored?

The compiler discards them, and the plugin ABI has no parameter argument to
receive them. Only four things become arguments in the whole language: `emit`'s
`value`, `store`'s `key`, the name after `transform`, and a call's name. Write one
plugin per concrete job instead.

### Why did a chunk of my workflow disappear?

Likely a `stop` — everything up to the next `step` or the next `match` arm is
dropped as unreachable. If a section you expected to run is missing, check
whether it comes right after a `stop` with no `step`/`arrow` boundary in
between.
Look for `unreachable code after stop` warnings.

### `fcc` printed warnings but exited 0. Is that a bug?

No — it is the design. Warnings never fail a build; the offending lines are simply
dropped. Treat any `fcc` output as failure in scripts:

```bash
fcc w.fc w.fcb 2>&1 | grep -q . && exit 1
```

### How do I write a comment?

You cannot. Flowcode has no comment syntax, and any prose line warns on every
build. Use descriptive step names, and put explanation in a README.

### How do I see which instruction failed?

The error gives an instruction index, not a source line — there is no source
mapping. Count instructions in the bytecode, remembering that `step`, `use`,
`workflow:`, and `parallel:` produce none. See
[The Compiler](The-Compiler#inspecting-what-you-compiled).

### Is there a debugger, a formatter, an LSP, or syntax highlighting?

No. The toolchain is `fcc` and `flowcode`. For inspecting a compiled program,
`xxd` on the `.fcb` is genuinely readable — it is only seven opcodes.

### How do I run a workflow on a schedule?

With `cron`, or your own host program. The `cron` and `schedule` keywords in the
language are documentation; nothing in the runtime starts anything.

### How do I pass input into a workflow?

You cannot from the CLI. An embedding host can seed the initial token with
`fc_vm_set_default_token`.

### Can two workflows share state?

No. Each run gets a fresh in-memory store, destroyed at exit. Persistence across
runs is the host's job.

### Is it thread-safe / concurrent?

Single-threaded and deterministic. `parallel:` blocks run sequentially. Same
bytecode, same behavior, every time.

### Does it run on Windows?

Not officially. The source has a `LoadLibrary` path for plugins, but Windows is
not covered by releases or CI. Use WSL with the `linux-x64` archive.

### Is there a `--version` flag?

No. Neither binary reports a version.

### How big can a workflow be?

Roughly 1024 value-producing instructions per run — the token arena is 1024 slots
and nothing is reclaimed. Plugin and transform names, and store keys, are capped
at 255 bytes. In practice you will hit the language's expressiveness limits long
before these.

### Should I use this in production?

For a linear pipeline of plugin calls, embedded in an application you control:
that shape works reliably today. For anything where a wrong branch, a skipped
retry, or a literal `{{...}}` key would cause real damage: not yet. Read
[Current Limitations](Current-Limitations) and decide with the specifics in
front of you.
