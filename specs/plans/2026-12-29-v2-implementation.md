# v2: pure naming function Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship `secotron/resourcenamingtool` 2.0.0: one pure naming function fed by a context data source, on Terraform and OpenTofu.

**Architecture:** `internal/naming` holds all naming logic on plain Go types. `internal/provider` only translates between framework values and those types. No files, caches or global state.

**Tech Stack:** Go (module `terraform-provider-resourcenamingtool`), terraform-plugin-framework 1.19, terraform-plugin-testing 1.16, tfplugindocs, release-please, GoReleaser.

**Spec:** `specs/2026-12-29-v2-function-context-design.md`

## Global Constraints

- Terraform 1.8+ and OpenTofu 1.8+.
- Provider address `secotron/resourcenamingtool`. Function `generate_resource_name`. Data source `resourcenamingtool_context` with one computed attribute `value`.
- No hidden fallbacks between `full`, `short` and `char`.
- Ask the maintainer before every commit, push, repository creation, settings change or registry action.
- No `Co-Authored-By` trailer. Run `trunk check --no-fix <changed files>` before each commit.
- Conventional commits, Angular style: `type(scope): description`.
- Never handle the private signing key or passphrase; the maintainer does that.
- Generated files under `docs/` are only changed by `make generate`.

## Review Focus

1. A misspelled key in an override (`enviroment = "dev"`): it is ignored, because component names are free, and the name keeps the default. Test in Task 3 pins this. **Ask the maintainer whether this is acceptable.**
2. A number as a component (`instance = 1`): an error that names the key and says to quote it (`"01"`). Task 5.
3. The provider-block shape passed as a layer (`{ components = {...} }`): an error that says layers are flat. Task 5.
4. Component values containing `{`, `}`, `[` or `]`: inserted as written, never expanded again. Task 2.
5. No provider block at all: the data source returns an empty layer and hand-written overrides still work. Task 6.

---

### Task 1: New repository (maintainer gates)

No code. Tasks 2 to 4 are pure Go and may run on a local branch before this is done.

- [ ] **Step 1:** Commit `ci/release-please-alignment` (CI, security files, README notice, `specs/`), open a PR, merge when `CI gate` passes. release-please then proposes a v1 patch; the maintainer merges it.
- [ ] **Step 2:** Create public `SECOTRON/terraform-provider-resourcenamingtool`; push `main` with history and **no tags** (`git push <new> main`). Verify: `gh api repos/SECOTRON/terraform-provider-resourcenamingtool/tags --jq length` prints `0`.
- [ ] **Step 3 (maintainer):** Create an RSA 4096 GPG key; set secrets `GPG_PRIVATE_KEY`, `GPG_PASSPHRASE`, `RELEASE_TOKEN` and variable `GPG_FINGERPRINT`. Verify: `gh secret list` and `gh variable list` show the four names.
- [ ] **Step 4:** In the new repository, replace `thomasgeens` with `SECOTRON` / `secotron` in `main.go`, `README.md` (also delete the moving notice), `SECURITY.md`, `.github/ISSUE_TEMPLATE/config.yml`, `examples/`, `GNUmakefile` `AUTHOR_SLUG`. Keep copyright holder, `CODEOWNERS` and `FUNDING.yml`.
- [ ] **Step 5:** In `release-please-config.json` set `bootstrap-sha` to the fork-point commit and add `website` to `exclude-paths`. Keep manifest `1.4.0`. Verify: `make generate && make test` pass; `grep -rn 'thomasgeens/resourcenamingtool' . --exclude-dir=.git --exclude-dir=specs --exclude=CHANGELOG.md` finds nothing.
- [ ] **Step 6:** Apply `.github/rulesets/*.json` after `CI gate` has run once. Commit `chore: move to SECOTRON`.

### Task 2: Render a pattern

**Files:** Create `internal/naming/naming.go`, `internal/naming/render.go`, `internal/naming/render_test.go`

**Produces:**

```go
type Component struct{ Full, Short, Char string } // Full == "" means not set
type Layer struct {
    ResourceType *string // nil: not given
    Patterns     map[string]string
    Components   map[string]Component
}
func Render(l Layer, builtins map[string]string) (string, error)
```

- [ ] **Step 1: Write the failing test** `TestRender`, table driven. Base layer: resource type `x`; `basename` `{payroll}`, `environment` `{production, prd, p}`, `region` `{westeurope, we}`.

| pattern                                                  | result or error substring       |
| -------------------------------------------------------- | ------------------------------- |
| `{basename}-{environment}`                               | `payroll-production`            |
| `{basename:full}-{environment:short}-{environment:char}` | `payroll-prd-p`                 |
| `{resource_type}-{basename}`                             | `x-payroll`                     |
| `vm-{basename}[-{instance}]`                             | `vm-payroll`                    |
| `vm[-{environment:short}-{region:short}]`                | `vm-prd-we`                     |
| `vm[-{environment}-{instance}]`                          | `vm`                            |
| `{instance}`                                             | `no component "instance"`       |
| `{region:char}`                                          | `"region" has no char`          |
| `a[-{region:char}]`                                      | `"region" has no char`          |
| `{basename:long}`                                        | `unknown suffix "long"`         |
| `{resource_type:short}`                                  | `resource_type takes no suffix` |
| `a[-b]`, `a[-{basename}`, `a]`, `[[{basename}]]`         | `optional part`                 |
| `a{basename`, `a}`                                       | `brace`                         |
| `[{instance}]`                                           | `empty`                         |

Further cases: nil or `""` resource type → `no resource_type`; no pattern → message contains `no pattern for "x"`, `patterns` and `/guides/built-in-patterns`; `patterns["x"]` beats `builtins["x"]`; builtins used when no user pattern; a component value `a[{region}]` is inserted unchanged; `instance = Component{Short: "1"}` counts as not set.

- [ ] **Step 2:** `go test ./internal/naming/` → FAIL, undefined `Render`.
- [ ] **Step 3: Implement** a single left-to-right scan of the pattern (no regex replace over already inserted values). Errors name the pattern and the component.
- [ ] **Step 4:** `go test ./internal/naming/` → PASS.
- [ ] **Step 5:** Commit `feat(naming): render patterns with optional parts`.

### Task 3: Merge layers

**Files:** Create `internal/naming/merge.go`, `internal/naming/merge_test.go`

**Produces:** `func Merge(layers ...Layer) Layer` (does not modify its inputs).

- [ ] **Step 1: Failing test** `TestMerge`: later component replaces the whole component (`{production, prd}` then `{dev, "", ""}` leaves `Short == ""`); `Component{}` clears a default, so `[-{instance}]` drops; nil `ResourceType` keeps the earlier one and `""` replaces it; patterns merge key by key; inputs unchanged; a key `enviroment` is kept beside `environment` and `environment` stays as it was.
- [ ] **Step 2:** Run → FAIL. **Step 3:** Implement. **Step 4:** Run → PASS.
- [ ] **Step 5:** Commit `feat(naming): merge layers`.

### Task 4: Built-in patterns

**Files:** Create `internal/naming/builtin.go` (`azureBuiltins`, `awsBuiltins`, `googleBuiltins`, `func Builtins() map[string]string` returning a copy), `internal/naming/builtin_test.go`, `templates/guides/built-in-patterns.md`

**Source:** the commented map `builtinNamingPatterns` in `internal/provider/config_manager.go`.

- [ ] **Step 1: Failing test** `TestBuiltins`: 36 `azurerm_`, 35 `aws_`, 48 `google_` keys, 119 total; every pattern renders with `basename=app`, `environment={production,prd,p}`, `region={westeurope,we,w}`, `instance=01`, `version=v1`; the seven patterns that use `instance` also render without it, with no trailing or doubled `-`; every key appears in the guide.
- [ ] **Step 2:** Run → FAIL. **Step 3:** Copy all patterns unchanged; wrap `{instance}` and its separator in `[...]` (`[{instance}]` for `azurerm_storage_account`). Write the guide as one table per cloud. **Step 4:** Run → PASS.
- [ ] **Step 5: Failing test** `TestBuiltinNamesFollowCloudRules`: `rules map[string]struct{re string; max int; source string}` with one entry for **every** built-in key; the sample name must match `re` and be at most `max`. Take each rule from the cloud vendor's current documentation (Azure "Naming rules and restrictions for Azure resources", AWS and Google Cloud service pages) and put the URL in `source`. Never from memory or from the v1 description table. A key with no published rule gets `re: ""` and is listed in the guide as not verified.
- [ ] **Step 6:** Correct each failing pattern (for example, BigQuery dataset IDs do not allow `-`), and record old and new pattern for the upgrade guide. Keys that are not real resource types stay, and are reported to the maintainer.
- [ ] **Step 7:** `go test ./internal/naming/` → PASS. Commit `feat(naming): activate built-in patterns`.

### Task 5: Function and value conversion

**Files:** Create `internal/provider/layer.go`, `internal/provider/layer_test.go`, `internal/provider/name_function.go`. Old files stay until Task 6, so the package keeps compiling; the new function is registered there

**Consumes:** `naming.Layer`, `Merge`, `Render`, `Builtins`.
**Produces:** `func layerFromValue(v attr.Value) (naming.Layer, error)`; `func NewNameFunction() function.Function` with `DynamicParameter` `context` and variadic `DynamicParameter` `overrides`, `StringReturn`.

- [ ] **Step 1: Failing test** `TestLayerFromValue`: accepts Object and Map at every level (layer, `patterns`, component), unwraps nested Dynamic; string component → `Full`; null values ignored; a null layer → empty `Layer`. Errors: non-object layer; number or bool component → message contains the key and `quote it`; object without `fullname`; unknown key in a component → names it; key `components` → message contains `flat`.
- [ ] **Step 2:** Run → FAIL. **Step 3:** Implement. Function errors use `function.NewArgumentFuncError` with the index of the offending argument. **Step 4:** Run → PASS.
- [ ] **Step 5:** Commit `feat(function): add layer-based naming function`.

### Task 6: Provider block and context data source

**Files:** Rewrite `internal/provider/provider.go`, `provider_test.go`; create `context_data_source.go`, `context_data_source_test.go`, `e2e/e2e_test.go`; register `NewNameFunction`; delete `zz_generate_resource_name_function.go` and its test, `componentvalue_type.go`, `resourcenamingparameters_type.go`, `config_manager.go`, `logging_helpers.go`, `provider_status_datasource*.go`, `provider_config_test.go`, the status example; `go mod tidy` drops `gofrs/flock`; `.github/workflows/ci.yml` tests `./...`

**Produces:** provider attributes `resource_type` (String), `components` (MapNested: `fullname` required, `shortcode`, `char`), `patterns` (Map of String), all optional. `Configure` sets `DataSourceData` to the `naming.Layer`. `value` is a Dynamic object holding only set keys; `patterns` is a map.

- [ ] **Step 1: Failing acceptance tests** (each builds its own provider server): literal defaults → `rg-payroll-prd-we`; the same with `environment` from a variable; override replaces a component; `{ instance = "" }` clears; hand-written layer without data source; no provider block gives an empty `value`; unknown override (from `terraform_data`) plans as unknown and applies; unknown provider setting → error naming `components`; a component named `patterns` or `resource_type` → error; a second plan is empty.
- [ ] **Step 2:** `TF_ACC=1 go test ./internal/provider/` → FAIL. **Step 3:** Implement. **Step 4:** → PASS, then again with `TF_ACC_TERRAFORM_PATH=$(which tofu) TF_ACC_PROVIDER_HOST=registry.opentofu.org TF_ACC_PROVIDER_NAMESPACE=hashicorp`.
- [ ] **Step 5: e2e test for two aliases.** The in-process test server is shared by all aliases, so it cannot prove separation. `TestAliasesStaySeparate` (skipped unless `TF_ACC=1`) builds the binary into `t.TempDir()`, writes a CLI config with `dev_overrides` for `secotron/resourcenamingtool`, applies two aliased blocks with different `environment` using `TF_ACC_TERRAFORM_PATH` or `terraform`, and asserts both names over five runs.
- [ ] **Step 6:** `go test ./...` with both tools → PASS; `golangci-lint run` → `0 issues`. Commit `feat(provider)!: add context data source, remove file cache`.

### Task 7: Documentation

**Files:** `examples/`, `internal/provider/descriptions/`, `templates/guides/upgrade-v2.md`, `README.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `docs/` (generated)

- [ ] **Step 1:** Replace examples with the spec's Public interface example; add one for a child module that receives a layer.
- [ ] **Step 2:** Rewrite the description files to one short page each, following the spec's Layer, Resolution, Optional parts and Built-in patterns sections.
- [ ] **Step 3:** Upgrade guide: new `source`; `terraform state replace-provider thomasgeens/resourcenamingtool secotron/resourcenamingtool` (and `tofu`); table from each `default_*` / `additional_*` attribute and `provider_instance_id` to v2; each removed placeholder abbreviation with its replacement, taking the form (`full`, `short`, `char`) from the v1 code in git; corrected built-ins from Task 4; compare outputs before apply, since a changed name can replace resources.
- [ ] **Step 4:** README and `CLAUDE.md`: new usage and architecture; CAF / WAF / GCP wording only as far as `TestBuiltinNamesFollowCloudRules` verifies it.
- [ ] **Step 5:** `make generate && git status --porcelain docs` shows the intended pages; run it twice, second run changes nothing. Commit `docs!: document v2`.

### Task 8: Documentation site

**Files:** Create `website/index.md`, `website/quickstart.md`, `website/patterns.md`, `website/built-in-patterns.md`, `website/upgrade-v2.md`, `website/sidebar.json`, `.github/workflows/docs-dispatch.yml`. In `SECOTRON/docs`: `products.json`, `.github/workflows/deploy.yml`, `src/content/docs/index.mdx`

- [ ] **Step 1:** Pages with `title` and `description` frontmatter, no level-1 heading, relative `.md` links. `sidebar.json` lists every page.
- [ ] **Step 2:** Workflow copied from the KSP repository's `docs-dispatch.yml`, with `paths: ['website/**']` and `product=naming`; pinned actions only.
- [ ] **Step 3:** In a `SECOTRON/docs` branch add product `{"id": "naming", "label": "Resource Naming Tool", "repo": "SECOTRON/terraform-provider-resourcenamingtool", "ref": "main", "docs": "website"}`, the checkout step and the card.
- [ ] **Step 4:** `NAMING_DOCS_DIR=<provider checkout>/website npm run build` → succeeds with the links validator. Open both PRs; the portal PR merges after the provider's `website/` is on `main`.

### Task 9: Release (maintainer gates)

- [ ] **Step 1:** Merge to `main` with footer `Release-As: 2.0.0-beta.1`; merge the release PR. Verify the release has zips, `SHA256SUMS`, signature and manifest.
- [ ] **Step 2 (maintainer):** Add the provider and RSA public key on the Terraform Registry.
- [ ] **Step 3:** In an empty directory, `terraform init` and `apply` the quickstart with `version = "2.0.0-beta.1"`.
- [ ] **Step 4:** Release `2.0.0` with `Release-As: 2.0.0`.
- [ ] **Step 5:** Draft the registry support request for `moved_to` (maintainer sends); change the old README notice to "moved".
- [ ] **Step 6 (maintainer):** Submit provider and key through the OpenTofu registry's GitHub issue forms. Then verify `tofu init` resolves `secotron/resourcenamingtool`.
