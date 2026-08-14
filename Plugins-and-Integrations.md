# Plugins and Integrations

Flowcode describes work. Plugins do it.

Every `http.get`, `email.send`, and `transform validate.order` in your workflow is
a name that gets looked up in a plugin registry at the moment the instruction
runs. If a plugin is registered under that name, it is called. If not, the run
either halts (for a call) or passes the token through (for a transform).

Nothing in Flowcode itself opens a socket or writes a file.

## The default: harmless stubs

The `flowcode` CLI pre-registers no-I/O stubs for the standard integration names:

| Family | Names |
|--------|-------|
| HTTP | `http.get`, `http.post`, `http.put`, `http.delete` |
| Email | `email.send` |
| CRM | `crm.addNote`, `crm.createCustomer` |
| Storage | `storage.upload` |
| Forms | `form.render`, `form.submit` |
| AI | `ai.generate`, `ai.extract` |
| Memory | `memory.fetch`, `memory.store` |
| MQTT | `mqtt.publish`, `mqtt.subscribe` |
| Webhook | `webhook` |

Each one logs the call and returns the incoming token unchanged. That is the
whole implementation. They exist so workflows written against the standard names
run end to end with no credentials, no network, and no side effects.

**That list is exact.** `http.patch` is not stubbed. `slack.send` is not stubbed.
Your own `acme.doThing` is not stubbed. Calling an unstubbed name halts the run
with `FC_ERR_PLUGIN_NOT_FOUND`, with or without `--strict`.

To turn the stubs off entirely, run with [`--strict`](Running-Workflows#strict-mode).

## Making a workflow do real work

Real behavior requires embedding the runtime in a C program. There is no way to
attach a plugin from the command line — `flowcode run` takes no plugin argument.

This is the current shape of a Flowcode deployment: your application owns the
process, registers the integrations it wants, runs the workflow, and reads the
results out of the state store.

### Writing a plugin

A plugin is a shared library exporting one symbol, `fc_plugin_init`, which
returns a descriptor listing the names it provides.

```c
/* http_plugin.c */
#include "flowcode.h"
#include <string.h>

static fc_plugin_result_t http_get(const fc_token_t *in, fc_token_t *out) {
    /* `in` is the current token. Do the real work here. */
    static char body[4096];
    size_t len = fetch_url_somehow(body, sizeof(body));   /* your code */
    if (len == 0) return FC_PLUGIN_ERR;                   /* halts the run */

    out->value = body;
    out->value_size = (uint32_t)len;
    out->context = NULL;
    out->metadata = 0;
    return FC_PLUGIN_OK;
}

static fc_plugin_export_t exports[] = {
    { "http.get", http_get },
};

static fc_plugin_descriptor_t descriptor = {
    sizeof(exports) / sizeof(exports[0]),
    exports
};

fc_plugin_descriptor_t *fc_plugin_init(void) {
    return &descriptor;
}
```

Build it as a shared library:

```bash
cc -shared -fPIC -Iinclude -o libhttp.so http_plugin.c
```

On macOS, `-dynamiclib -o libhttp.dylib`.

### The plugin contract

```c
fc_plugin_result_t (*fc_plugin_call_fn)(const fc_token_t *in, fc_token_t *out);
```

That is the entire interface. Note what is *not* in it: **there is no parameter
argument.** A plugin receives the current token and nothing else.

This is why `url = "https://example.com"` in your source does not reach the
plugin — the compiler discards it, and even if it did not, the ABI has nowhere to
put it. A plugin that needs configuration must get it from the token, from
environment variables, or from the host program that registered it.

Rules for the output token:

- Return `FC_PLUGIN_OK` on success, `FC_PLUGIN_ERR` to fail. A failure halts the
  run with `FC_ERR_PLUGIN_CALL`.
- `out->value` must stay alive for the rest of the run. The VM does not copy it.
  Static buffers, or memory owned by your host program, are the safe choices; a
  stack buffer is not.
- `in` may be `NULL` if nothing has produced a token yet. Check it.

### A call's output becomes the next token

Whether a plugin is invoked as a dotted call (`http.get`) or as `transform`,
what you write to `out` becomes the current token for the next step. The only
difference between the two instruction types is what happens when the name is
not registered — a call halts, a transform passes the incoming token through.
See [Execution Model](Execution-Model) for the full picture.

If your plugin leaves `out` empty (`out->value == NULL`), the VM leaves the
token as it was — that is what lets the built-in stubs be true pass-throughs.

### Loading and registering

```c
#include "flowcode.h"
#include "fc_builtins.h"

fc_plugin_registry_t *plugins = fc_plugins_create();

fc_plugins_load(plugins, "./libhttp.so");        /* from a shared library */
fc_plugins_register(plugins, "acme.doThing", my_fn);  /* directly, no library */
```

`fc_plugins_load` reads the library's descriptor and registers every name it
exports, one by one, through the same path as `fc_plugins_register` — so
loading a library **replaces** any existing registration under the same name.

That cuts both ways, and the order you call things in is what decides the
outcome. This gives you your real plugin:

```c
fc_plugins_register_builtins(plugins);      /* stubs registered first */
fc_plugins_load(plugins, "./libhttp.so");   /* http.get replaced by yours */
```

This silently gives it back to the stub:

```c
fc_plugins_load(plugins, "./libhttp.so");   /* your http.get registered */
fc_plugins_register_builtins(plugins);      /* http.get replaced by the stub —
                                              * register_builtins re-registers
                                              * every standard name it defines,
                                              * unconditionally */
```

The dependable rule: **whichever you call last wins, for every name it
defines.** Register the builtins first, then load real plugins over them — never
the other way around.

## Transforms

`transform validate.order` resolves against the same registry as a call, and its
result becomes the token exactly like a call's does. Write one exactly as above,
exporting the name `validate.order`.

The one difference is what happens when the name is not registered:

| | Plugin missing |
|---|---|
| Call (`http.get`) | **Halt** |
| Transform | Pass token through, continue |

So an unimplemented transform is invisible — the workflow runs and quietly does
nothing at that step. If a transform seems to have no effect, check that the name
is actually registered. Nothing will tell you it was not.

Transform names do not need a dot: `transform merge` is valid and looks up
`merge`.

## A complete host program

```c
#include "flowcode.h"
#include "fc_builtins.h"
#include <stdio.h>

int main(void) {
    fc_program_t program;
    if (fc_program_load_file("workflow.fcb", &program) != 0) {
        fprintf(stderr, "failed to load bytecode\n");
        return 1;
    }

    fc_state_store_t *state = fc_state_create();
    fc_plugin_registry_t *plugins = fc_plugins_create();

    fc_plugins_register_builtins(plugins);
    fc_plugins_register(plugins, "http.get", my_http_get);   /* replaces stub */

    fc_vm_t *vm = fc_vm_create(&program, state, plugins);

    if (fc_vm_run(vm) != 0) {
        const fc_error_t *err = fc_vm_last_error(vm);
        fprintf(stderr, "failed at instruction %u: %s — %s\n",
                err->instruction_index, fc_error_name(err->code), err->message);
    }

    const void *value;
    uint32_t size;
    if (fc_state_get(state, "greeting", &value, &size) == 0) {
        printf("%.*s\n", (int)size, (const char *)value);
    }

    fc_vm_destroy(vm);
    fc_plugins_destroy(plugins);
    fc_state_destroy(state);
    fc_program_free(&program);
    return 0;
}
```

Compile against the runtime sources:

```bash
cc -Iinclude -o host host.c src/*.c -ldl   # omit src/cli.c and src/compiler.c
```

An embedder gets **neither the stubs nor the default token** unless it asks for
them — both are CLI conveniences. A workflow that stores before it emits will
fail with `FC_ERR_MISSING_TOKEN` unless you call `fc_vm_set_default_token`.

## Practical advice

**Keep plugins dumb.** The token is one opaque byte buffer. Passing structured
data means agreeing on a format — JSON is the obvious choice — and every plugin
parsing and re-serializing it.

**Do not expect configuration to come from the workflow.** Until call parameters
are compiled in, everything a plugin needs must come from the token or from the
host. In practice this means one plugin per concrete job — `fetch.product_page`
rather than a general `http.get` you hoped to configure with a `url` parameter.

**Expect to write the host.** The CLI validates workflows. Running them for real
is a program you write.

## A worked example: `plugins/os/`

The repository ships one real, loadable plugin library —
[`plugins/os/`](https://github.com/tayyebi/flowcode/tree/main/plugins/os) —
built from two primitives: `os.print` writes the token to stdout, and `os.exec`
runs the token's text as a shell command and captures its output. `http.get`
and `webhook` are assembled on top of `os.exec`: `http.get` shells out to
`curl`, falling back to `wget`, falling back to `python3`, whichever is on
`PATH`; `webhook` does the same with `nc` and `python3` to wait for one
incoming request.

It is not linked into `flowcode` — build it separately with `make plugins` and
load it explicitly, exactly as shown above. See its README for why, and for the
shell-injection handling that matters once a plugin's argument is workflow data
rather than a fixed string.
