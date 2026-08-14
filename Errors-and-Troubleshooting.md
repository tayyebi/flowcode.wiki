# Errors and Troubleshooting

Flowcode reports failures as named codes rather than opaque exit statuses. This
page lists every one and what to do about it.

## How to read a runtime failure

```
[flowcode:ERROR] ip=1 FC_ERR_PLUGIN_NOT_FOUND: http.get
error: workflow failed at instruction 1: FC_ERR_PLUGIN_NOT_FOUND — http.get
```

- `ip=1` / `instruction 1` — the **instruction index**, not a source line. There
  is no source mapping. Count instructions in the bytecode to locate it, and
  remember that `step`, `use`, `workflow:`, `trigger:`, and `parallel:` produce
  none.
- `FC_ERR_PLUGIN_NOT_FOUND` — the code.
- `http.get` — the detail, usually the offending name.

The run stops at the first failure. There is no recovery, and `on_error` does not
currently change this.

---

## Runtime errors you are likely to hit

### `FC_ERR_PLUGIN_NOT_FOUND`

No plugin is registered under that name.

```
error: workflow failed at instruction 0: FC_ERR_PLUGIN_NOT_FOUND — acme.doThing
```

- Running with `--strict`? That is expected — strict mode removes the built-in
  stubs. This is strict mode doing its job of listing what you have not wired up.
- Not using `--strict`? Then the name is outside the stubbed set. The stubs cover
  an exact list — `http.get` is stubbed, `http.patch` is not. See
  [Plugins and Integrations](Plugins-and-Integrations).
- Check for a typo in the name. `email.sends` will not resolve.

### `FC_ERR_MISSING_TOKEN`

A `store` ran before anything produced a value.

```
error: workflow failed at instruction 0: FC_ERR_MISSING_TOKEN — store requires a token
```

Add an `emit` before the `store`, or drop `--strict` — the CLI's default mode
seeds an empty `{}` token that satisfies this.

A call or transform's plugin returning `FC_PLUGIN_OK` with an empty `out` (no
`value` set) also leaves this unresolved — the VM keeps whatever token existed
before the call rather than clearing it, so this specific error from *after* a
call usually means nothing had produced a token even earlier in the run.

Embedders see this more often, since `fc_vm_*` gets no default token. Call
`fc_vm_set_default_token` if you need one.

### `FC_ERR_PLUGIN_CALL`

The plugin was found, ran, and returned `FC_PLUGIN_ERR`. The failure is inside
your plugin, not in Flowcode. The detail is the plugin name.

### `FC_ERR_ARENA_FULL`

The run produced more than 1024 tokens. Each `emit` and each successful
`transform` consumes one slot and nothing is reclaimed, so this caps a run at
roughly 1024 value-producing instructions. In practice you will only see this
from a genuine runaway.

### `FC_ERR_ROUTE_OOB`

A `match` or `loop` jump target is past the end of the program. The compiler
normally catches this and appends a trailing no-op, so at runtime it generally
means a hand-built or corrupted `.fcb`.

### `FC_ERR_ARG_OVERFLOW`

An argument exceeded its buffer — a plugin, transform, or store key longer than
255 bytes, or a `route`/`loop` argument that is not exactly 4 bytes. Shorten the
name, or suspect a corrupt file.

### `FC_ERR_INVALID_OPCODE`

The bytecode contains an opcode outside `0x01`–`0x07`. The file is corrupt or was
not produced by `fcc`.

---

## Bytecode loading errors

These happen before execution starts, and print a load failure:

```
[flowcode:ERROR] cannot open bytecode file: nope.fcb
error: failed to load bytecode file: nope.fcb
```

| Code | Cause |
|------|-------|
| `FC_ERR_FILE_OPEN` | File does not exist or is unreadable. Check the path — did `fcc` write where you think? |
| `FC_ERR_INVALID_MAGIC` | Not a `.fcb` file. Its first four bytes are not `FCB1`. Most often you passed the `.fc` **source** by mistake. |
| `FC_ERR_INVALID_VERSION` | Built by a different `fcc` version. Recompile from source. |
| `FC_ERR_TRUNCATED` | File shorter than its header claims. Recompile; check for a full disk or an interrupted write. |
| `FC_ERR_INVALID_ARG_REF` | An instruction points outside the argument blob. Corrupt file. |

The most common of these by far is passing the wrong file:

```bash
flowcode run greeting.fc     # wrong — that is the source
flowcode run greeting.fcb    # right
```

---

## Other codes

You will not normally see these from the CLI. They exist for embedders.

| Code | Meaning |
|------|---------|
| `FC_ERR_OK` | No error. |
| `FC_ERR_ALLOC` | Out of memory. |
| `FC_ERR_NULL_ARG` | A required argument was `NULL`. |
| `FC_ERR_QUEUE_FULL` | Scheduler queue past 128 frames. |
| `FC_ERR_QUEUE_EMPTY` | Dequeue on an empty queue. |
| `FC_ERR_KEY_NOT_FOUND` | State key does not exist. |
| `FC_ERR_KEY_EXPIRED` | State key existed but its TTL passed. |
| `FC_ERR_PLUGIN_LOAD` | `dlopen`/`LoadLibrary` failed — bad path, or a dependency missing. |
| `FC_ERR_PLUGIN_INIT` | Library has no `fc_plugin_init` symbol. Check it is exported. |
| `FC_ERR_PLUGIN_DESCRIPTOR` | `fc_plugin_init` returned `NULL` or an empty descriptor. |
| `FC_ERR_VM_RUN` | Generic execution failure. |

---

## Compile-time problems

See [The Compiler](The-Compiler) for the full treatment. In short:

| Message | Level | Effect |
|---------|-------|--------|
| `duplicate step name "x"` | error | Build fails |
| `route/loop target instruction N exceeds program size M` | error | Build fails |
| `unrecognized line: X` | warning | **Line dropped, build succeeds** |
| `unreachable code after stop` | warning | **Line dropped, build succeeds** |
| `on_error block with no strategy` | warning | Build succeeds |
| `standalone retry outside on_error block` | warning | Build succeeds |

---

## "My workflow runs but does nothing"

The most common report, and usually not an error at all. Work through this list:

**1. It ran, and there is simply nothing to see.** A successful run prints
nothing, and the state store is destroyed when the process exits. Silence plus
exit code 0 is success. See
[Running Workflows](Running-Workflows#getting-results-out).

**2. The stubs ran instead of real integrations.** By default every `http.*`,
`email.*`, and friend is a no-op pass-through. Confirm with `--strict`: if the
run suddenly fails with `FC_ERR_PLUGIN_NOT_FOUND`, stubs were doing the work.

**3. Your lines were dropped at compile time.** Re-read the warnings. `fcc` exits
0 even when it did not understand most of your file.

**4. A `stop` ended the branch you were reading, and you missed the sibling
branch or step that runs instead.** Check the instruction count at offset
`0x08` of the `.fcb` against the number of directives you wrote.

**5. A transform silently passed through.** An unregistered transform name is not
an error — the token flows on unchanged and the run succeeds. Nothing warns.

**6. A call or transform's plugin is a stub.** The built-in `http.get` and
friends always return the incoming token unchanged — under the default CLI
plugins, `http.get` cannot produce new data no matter how it's invoked, because
nothing real is registered under that name. Confirm with `--strict`.

**7. You expected a feature that is not implemented.** `match` falls through all
branches, `loop` runs its body once, `await` does not wait, `{{ }}` is not
substituted, call/transform parameters are discarded, and `parallel` runs
sequentially. See
[Current Limitations](Current-Limitations).

## Getting more detail

There is no verbose or debug flag. The runtime logs at WARN and above and the CLI
cannot lower the threshold, so the DEBUG lines the stubs emit are not reachable
from the command line.

For real visibility, embed the runtime, call `fc_log_set_level(FC_LOG_DEBUG)`,
and inspect the store directly.
