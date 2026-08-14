# The Compiler (`fcc`)

`fcc` translates Flowcode source into bytecode.

```bash
fcc <input.fc> <output.fcb>
```

Both arguments are required and positional. There are no flags, no `--version`,
no `--out`, and no stdin support.

```bash
fcc greeting.fc greeting.fcb
```

## Exit codes

| Code | Meaning |
|------|---------|
| `0` | Compiled. **Warnings may have been printed.** |
| `1` | Hard error, or the input/output file could not be opened. |

## The one thing to understand about `fcc`

**It is permissive by design, and warnings do not fail the build.**

The compiler does not parse Flowcode into a syntax tree. It walks the file line
by line and pattern-matches each line on its own. A line it does not recognize
produces a warning and is dropped from the program — compilation still succeeds
with exit code 0.

```bash
$ fcc typo.fc typo.fcb
warning: line 4: unrecognized line: emmit
compilation completed with 1 diagnostic(s)
$ echo $?
0
```

You now have a `typo.fcb` that runs cleanly and does not contain your `emit`.

So: **a zero exit code does not mean `fcc` understood your file.** Read the
warnings. If you run `fcc` in a script or CI job, consider treating any output on
stderr as failure:

```bash
if fcc workflow.fc workflow.fcb 2>&1 | grep -q .; then
    echo "compiler produced diagnostics" >&2
    exit 1
fi
```

## Diagnostics

Both levels print to **stderr**, one per line:

```
warning: line 4: unrecognized line: emmit
error: line 8: duplicate step name "a" (first defined at line 3)
```

Line numbers are 1-based and refer to the source file.

### The two hard errors

Only these fail the build:

**Duplicate step name**

```
error: line 8: duplicate step name "a" (first defined at line 3)
compilation completed with errors
```

Step names must be unique within a file. Rename one.

**Jump target past the end of the program**

```
error: route/loop target instruction 12 exceeds program size 11
```

A `match` or `loop` whose target lands beyond the last instruction. The compiler
already appends a trailing no-op to absorb the common case of a `match` as the
final instruction, so seeing this in practice is unusual.

### The warnings

**`unrecognized line: <text>`**

The compiler had no rule for this line and dropped it. Causes, in order of
likelihood:

- A misspelled keyword — `emmit`, `stor`, `awit`.
- A plugin call with no dot in the name. `sendEmail` is not recognized as a call;
  `email.send` is. `webhook` is the only bare name accepted.
- A prose comment. Flowcode has no comment syntax; every note you leave in a file
  warns on every build.
- A continuation of a multi-line value that does not look like `key = value`.

**`unreachable code after stop`**

Everything between a `stop` and the next `step` or the next `match` arm
(`name ->`) is dropped — `stop` ends the branch it appears in. If you see this
warning, check that a `step` or arm boundary follows where you expect one; a
missing boundary is the only way this drops more than the intended branch.

**`on_error block with no strategy (retry, timeout, or fallback)`**

The block was empty or used a key the compiler does not know. Only those three
are recognized.

**`standalone retry outside on_error block; wrap in on_error for proper handling`**

Move it inside an `on_error` block.

## Output is written even on failure

`fcc` writes the `.fcb` file on a best-effort basis, **including when it reports
hard errors.** A file appearing on disk is not proof the compile succeeded. Check
the exit code.

## Inspecting what you compiled

There is no disassembler. The format is simple enough to read directly:

```bash
xxd greeting.fcb
```

```
00000000: 4643 4231 0100 0000 0200 0000 1400 0000  FCB1............
00000010: 0100 0000 000c 0000 0007 0c00 0000 0800  ................
00000020: 0000 6865 6c6c 6f2c 2077 6f72 6c64 6772  ..hello, worldgr
00000030: 6565 7469 6e67                           eeting
```

Reading it: after `FCB1`, version `1`, and reserved `0`, the counts say **2
instructions** and a **20-byte** (`0x14`) argument blob. Then each instruction is
nine bytes — opcode, offset, length:

- `01 00000000 0c000000` → `EMIT`, blob offset 0, length 12 → `hello, world`
- `07 0c000000 08000000` → `STORE`, offset 12, length 8 → `greeting`

The ASCII column on the right usually tells you what you need at a glance: if a
string you expected is missing from the blob, the compiler dropped it.

The quickest sanity check is the instruction count at offset `0x08`. If you wrote
twelve steps and it says three, go read your warnings.

## Common surprises

**"My parameters are not in the bytecode."**

Correct. Only four things become arguments: `emit`'s `value`, `store`'s `key`,
the name after `transform`, and the plugin name of a call. Everything else —
`url`, `model`, `bucket`, `to`, `subject` — is discarded.

**"My `{{ }}` template is in the output verbatim."**

Also correct. Templates are not substituted. See
[Current Limitations](Current-Limitations).

**"My file compiled but the program is smaller than I expected."**

Either a `stop` ended a branch earlier than you meant it to — check for a
missing `step`/arm boundary right after it — or most of your lines warned.
Both show up in the diagnostics.

## Next

- [Running Workflows](Running-Workflows) — executing what you just built.
