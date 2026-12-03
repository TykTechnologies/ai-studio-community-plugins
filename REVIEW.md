# Review brief (AI Studio community plugins)

The automated reviewer (`.github/workflows/claude-review.yml`) reads this on every pull request. Each directory under `plugins/` is its own Go module, built against AI Studio's plugin SDK (`pkg/plugin_sdk/` in the AI Studio checkout at the workspace root). Read AI Studio's `CLAUDE.md` too. Prefix each blocking comment with `BLOCKING:`. Name the file and line, and say what breaks.

## Block the PR for

- **Security on the request path.** These plugins run inside the gateway on live LLM traffic.
  - Block anything that leaks one App's or user's data to another, such as a cache key in `llm-cache` that drops the App, the model or the parts of the request that make responses differ.
  - Block a check in `llm-firewall` or `rate-limiter` that fails open on an error or timeout, unless that is documented, configurable behaviour.
  - Block secrets (vendor keys, the GitHub token in `github-rag-ingest`) reaching logs, metrics or responses, and outbound calls to URLs taken from requests or config without validation.
- **Plugin contract changes.** This means a changed `manifest.json` (capabilities, hooks, requested service scopes) or `config.schema.json`. Existing saved configs must still load, or the plugin's `CHANGELOG.md` must say how to migrate. A wider service scope needs a reason in the PR description.
- **Behaviour changes with no `CHANGELOG.md` entry** in that plugin's directory. Administrators read it when they upgrade.
- **Broken `replace` directives.** The `../../..` paths in `go.mod` must stay, so the module still builds inside AI Studio's `community/` submodule.
- **Dependence on unmerged core code.** If the plugin needs an AI Studio change, the PR description must link the core PR. CI builds against the same-named AI Studio branch.
- **New behaviour with no tests, or tests changed to fit broken behaviour.** Watch for weakened assertions, deleted cases and new `t.Skip` calls. Check the `AllocationIsBounded` tests too.
- **Prompt-cache breakage in `prompt-compressor`.** A change to which parts of a request it rewrites must keep the vendor's prompt-cache prefix stable.

## Comment, don't block

- Performance on the request path: allocations per request, a lock held across I/O, and response streaming (SSE) that is buffered whole.
- Logic duplicated from another plugin or from the SDK. Say where the existing implementation is.
- A `README.md` that the change makes wrong.

## Ignore

CI already checks `go build`, `go vet` and `go test -race` for every plugin module. `go.sum` is not committed (CI runs `go mod tidy`).

Don't comment on naming, wording or formatting.

## Things we've been burned by

<!-- Martin: add incidents here, one line each, with the PR or commit. -->
