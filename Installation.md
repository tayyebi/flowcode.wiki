# Installation

Flowcode ships as two small native executables:

| Binary     | What it does                                  |
|------------|-----------------------------------------------|
| `fcc`      | The compiler. Turns `.fc` source into `.fcb` bytecode. |
| `flowcode` | The runtime. Executes a `.fcb` file.          |

They have no runtime dependencies — no interpreter, no package manager, no
service to install. Put them on your `PATH` and you are done.

## Option 1: download a release (recommended)

Every tagged version publishes archives for four platforms:

- `linux-x64`
- `linux-arm64`
- `darwin-x64` (Intel Mac)
- `darwin-arm64` (Apple Silicon Mac)

Download the archive for your platform from the
[Releases page](https://github.com/tayyebi/flowcode/releases), then:

```bash
tar -xzf flowcode-v0.1.0-darwin-arm64.tar.gz
cd flowcode-v0.1.0-darwin-arm64
```

Each archive contains `fcc`, `flowcode`, and a copy of `samples/`, so it runs
the examples without any further downloads:

```bash
./fcc samples/hello-world/hello.fc hello.fcb
./flowcode run hello.fcb
```

### Which archive do I need?

```bash
uname -sm
```

| Output          | Archive        |
|-----------------|----------------|
| `Darwin arm64`  | `darwin-arm64` |
| `Darwin x86_64` | `darwin-x64`   |
| `Linux aarch64` | `linux-arm64`  |
| `Linux x86_64`  | `linux-x64`    |

### macOS: "cannot be opened because the developer cannot be verified"

The release binaries are unsigned. macOS quarantines them on download. Clear the
quarantine flag:

```bash
xattr -d com.apple.quarantine ./fcc ./flowcode
```

## Option 2: build from source

You need a C11 compiler (`cc`, `gcc`, or `clang`) and `make`. Nothing else.

```bash
git clone https://github.com/tayyebi/flowcode.git
cd flowcode
make
```

This produces `./fcc` and `./flowcode` in the repository root. The build takes a
few seconds.

To confirm the build is sound:

```bash
make test          # unit tests
make test-samples  # compiles and runs every shipped example
```

`make test-samples` is the more useful check: it proves the binaries you just
built can execute the documented examples end to end.

## Putting the binaries on your PATH

So you can type `fcc` instead of `./fcc` from any directory:

```bash
sudo install -m 755 fcc flowcode /usr/local/bin/
```

Or, without `sudo`, into your own bin directory:

```bash
mkdir -p ~/.local/bin
install -m 755 fcc flowcode ~/.local/bin/
```

If `~/.local/bin` is not already on your `PATH`, add this to `~/.zshrc` or
`~/.bashrc`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

## Verifying the install

```bash
flowcode
```

Prints its usage and exits non-zero — that is the expected result with no
arguments:

```
usage: flowcode run <file.fcb> [--strict]
  --strict   do not register the built-in plugin stubs
```

And the compiler:

```bash
fcc
```

```
usage: fcc <input.fc> <output.fcb>
```

Neither binary has a `--version` flag yet.

## Windows

There is no released Windows archive. The source builds on Windows in principle
— the plugin loader has a `LoadLibrary` path alongside the Unix `dlopen` one —
but it is not covered by releases or CI, so treat it as untested. On Windows,
WSL with the `linux-x64` archive is the reliable route.

## Next

- [Getting Started](Getting-Started) — write your first workflow.
