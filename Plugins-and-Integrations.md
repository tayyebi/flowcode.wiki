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

### A call's output is thrown away

Worth stating on its own, because it shapes how you must write plugins: **when a
plugin is invoked by a call instruction (`http.get`), the VM discards whatever you
write to `out`.** The token is unchanged and the next step sees whatever came
before.

Only `transform` installs a plugin's result as the new token.

The practical rule: if a plugin needs to *produce* data for later steps, the
workflow must invoke it as a `transform`, not as a dotted call. A plugin can be
registered under both names if you need both behaviors.

### Loading and registering

```c
#include "flowcode.h"
#include "fc_builtins.h"

fc_plugin_registry_t *plugins = fc_plugins_create();

fc_plugins_load(plugins, "./libhttp.so");        /* from a shared library */
fc_plugins_register(plugins, "acme.doThing", my_fn);  /* directly, no library */
```

`fc_plugins_load` reads the library's descriptor and adds every name it exports.
`fc_plugins_register` adds a single function you already have — simpler, and
worth preferring when your integrations are compiled into the host anyway.

### Ordering matters more than you would expect

The two functions do not behave the same way about names that already exist:

- **`fc_plugins_register` replaces** an existing entry with the same name.
- **`fc_plugins_load` appends** without checking for duplicates.

And name resolution returns the **first** match in registration order.

The consequence is a trap. This does *not* give you a real `http.get`:

```c
fc_plugins_register_builtins(plugins);      /* stubs occupy the early slots */
fc_plugins_load(plugins, "./libhttp.so");   /* appended after — never resolved */
```

The stub was registered first, so the stub is what runs. Your library is loaded
and ignored. (The project README currently shows this exact ordering and
describes it as the real plugin winning. It does not.)

Swapping the order does not help either — `fc_plugins_register_builtins` uses
`register`, so calling it *after* `load` replaces your loaded plugin instead. A
loaded library never beats the builtins in either order.

Two approaches that do work:

```c
/* 1. Skip the builtins entirely and provide every name yourself. */
fc_plugins_load(plugins, "./libhttp.so");
```

```c
/* 2. Keep the builtins for the names you don't implement, and use
      register — which replaces — for the ones you do. */
fc_plugins_register_builtins(plugins);
fc_plugins_register(plugins, "http.get", my_http_get);   /* wins */
```

The dependable rule: **`fc_plugins_register` always wins; `fc_plugins_load` only
wins over a name nothing else has claimed.** If you are loading libraries, do not
register the builtins at all.

## Transforms

`transform validate.order` resolves against the same registry as a call. Write
one exactly as above, exporting the name `validate.order`.

The two differences:

| | Result | Plugin missing |
|---|---|---|
| Call (`http.get`) | **Discarded** | **Halt** |
| Transform | Becomes the new token | Pass token through, continue |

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
