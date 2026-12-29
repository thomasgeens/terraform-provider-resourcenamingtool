# v2.0: pure naming function fed by a context data source

Status: approved 2026-12-29.

## Intent

Provider defaults must reach the generated name, reliably, on both Terraform and OpenTofu.

v1 cannot do this. Terraform calls provider functions without provider configuration, and the file cache under `.terraform/` that works around it drops values and mixes provider blocks. Reproduced with Terraform 1.15.8 and OpenTofu 1.12.1:

| v1 case                                   | Terraform                   | OpenTofu                 |
| ----------------------------------------- | --------------------------- | ------------------------ |
| Provider block + function, literal values | fails, block ignored        | works                    |
| Default taken from a variable             | fails, value lost           | fails, value lost        |
| Two aliased blocks, unaliased call        | result changes between runs | picks one alias's config |

The test suite passes because all tests share one in-process provider instance.

## Goals

- The same configuration gives the same name on every run, on both tools.
- Defaults set once in a provider block; several aliased blocks stay separate.
- No files, caches or global state in the provider.
- OpenTofu tested in CI and listed in the OpenTofu registry.
- Published as `secotron/resourcenamingtool` from a new repository. v1 keeps working at `thomasgeens/resourcenamingtool`.

## Non-goals

- Keeping v1 syntax. This is a major release.
- Resources, ephemeral resources, or anything stored in state by the provider.

## Anti-goals

- A name that differs silently from what the user wrote: no hidden fallbacks between `full`, `short` and `char`.

## Approaches

1. **Pure function plus context data source (chosen).** Provider defaults are read by a data source and passed into the function as a value. Works on both tools. Breaking change.
2. **Naming data source only.** Officially supported, but one block per name and no longer a function.
3. **Keep the signature, delete the cache.** Smallest change, but provider defaults would work only on OpenTofu.

## Public interface

```hcl
provider "resourcenamingtool" {
  resource_type = "azurerm_resource_group"   # optional
  components = {                             # optional
    basename    = { fullname = "payroll" }
    environment = { fullname = "production", shortcode = "prd", char = "p" }
    region      = { fullname = "westeurope", shortcode = "we" }
  }
  patterns = {                               # optional
    azurerm_resource_group = "rg-{basename}-{environment:short}-{region:short}"
  }
}

data "resourcenamingtool_context" "this" {}

output "name" {
  value = provider::resourcenamingtool::generate_resource_name(
    data.resourcenamingtool_context.this.value,
    { environment = { fullname = "development", shortcode = "dev" } } # optional, any number
  )
}
```

### Layer

The context and every override share one shape, called a layer: an object with flat keys.

- `resource_type`: string.
- `patterns`: map of resource type to pattern string.
- Every other key is a component. Its value is a string (the full name) or an object with `fullname` (required), `shortcode` and `char` (optional).

A layer can be written by hand, held in a `local`, or passed to a child module. No data source is needed for that. A child module that calls the function declares `required_providers` but no provider block.

### Function

`generate_resource_name(context dynamic, overrides dynamic...) string`

- Layers merge left to right.
- A later component replaces the earlier one as a whole; fields are not merged. So `environment = "dev"` has no `shortcode`, and `{environment:short}` then fails. This is intended: merging fields could pair a new `fullname` with an old `shortcode`.
- `patterns` merge key by key.
- A null key is ignored.
- Unknown values are handled by Terraform and OpenTofu: the result is `(known after apply)`.

### Data source

`resourcenamingtool_context` has no arguments and one computed attribute, `value`: the provider block as a layer, with unset keys left out. It is configured by its provider alias like any data source.

Provider settings must be known at plan time. A data source cannot return unknown values here, so the provider reports an error that names the setting and says to pass late values as a function override.

### Resolution

- The pattern is `patterns[resource_type]`: the merged layers first, then the built-in pattern.
- Placeholders: `{name}` and `{name:full}` use `fullname`; `{name:short}` uses `shortcode`; `{name:char}` uses `char`.
- `{resource_type}` is the resource type string. It takes no `:short` or `:char`.
- Component names are free. There is no fixed list.
- The abbreviations `{env}`, `{e}`, `{org}`, `{bu}` and the rest are removed.

Errors, each naming what is wrong:

- no `resource_type`
- no pattern for the resource type (says how to add one and links the list of built-ins)
- placeholder outside an optional part with no component, or an empty one
- unbalanced, nested or placeholder-free `[...]`
- requested form not set on the component
- unknown suffix, or unknown key inside a component object
- empty result

The v1 three-character minimum is dropped.

### Optional parts

`[...]` marks an optional part of a pattern, for example `vm-{basename}-{environment:short}[-{instance}]`.

- The part is rendered only when every component it names is set and not `""`. Otherwise all of it is left out, including its literal text.
- `""` means "not set". An override can therefore clear a default: `{ instance = "" }`. A null key is still ignored.
- A component that is set but lacks the requested form (`:short`, `:char`) is an error, also inside an optional part.
- Outside optional parts, a missing or empty component is an error.
- Parts cannot nest, and `[` and `]` cannot be literal text.

### Built-in patterns

All v1 patterns ship, as written in v1: 119 resource types (36 Azure, 35 AWS, 48 Google Cloud), now active.

- A user `patterns` entry for the same resource type wins.
- They name these components: `basename`, `environment`, `instance`, `region`, `version`. The user supplies the values.
- In the 7 patterns that use `{instance}`, it becomes optional together with its separator. (my call)
- They live in `internal/naming/builtin.go`, one map per cloud.
- Before 2.0, every pattern is tested against the cloud's published naming rules (allowed characters, case, length). A pattern that breaks a rule is corrected, not dropped, and each correction is listed in the upgrade guide. The length table in the v1 description is not taken as a source.
- After 2.0, changing a built-in pattern changes names, so it needs a major release. Adding one is a minor release.

The provider does not enforce cloud naming rules on the rendered name: component values and user patterns can still produce a name the cloud rejects.

## Code

| Unit                                       | Does                                                 | Depends on            |
| ------------------------------------------ | ---------------------------------------------------- | --------------------- |
| `internal/naming`                          | Merge layers and render a pattern, on plain Go types | standard library only |
| `internal/provider/provider.go`            | Schema, `Configure`                                  | framework             |
| `internal/provider/context_data_source.go` | Provider settings to layer value                     | framework             |
| `internal/provider/name_function.go`       | Dynamic values to `naming` types and back            | framework, `naming`   |

Removed: the file cache and `gofrs/flock`, `provider_instance_id`, all `default_*` and `additional_*` attributes, both custom types, the parameter cache, the `status` data source, and the logging helpers (use `tflog` directly).

## Testing

- Table tests for `internal/naming`, covering every rule under Resolution, optional parts, merging, and every built-in pattern with sample values.
- Acceptance tests, each with its own provider server: literal and variable defaults, two aliases, hand-written layer without a data source, unknown override, unknown provider setting, same result on a second plan.
- CI runs acceptance tests on Terraform 1.8 and later and on OpenTofu 1.8 and later. OpenTofu runs set `TF_ACC_TERRAFORM_PATH` and `TF_ACC_PROVIDER_HOST=registry.opentofu.org`.

## New repository and release

v2 is built and released in `SECOTRON/terraform-provider-resourcenamingtool`, a new public repository. The old repository is not transferred: v1 downloads and the old registry entry stay as they are, with no dependence on redirects.

|             | Old (`thomasgeens`) | New (`SECOTRON`)       |
| ----------- | ------------------- | ---------------------- |
| Versions    | 1.x                 | 2.0.0 and later        |
| Signing key | current Ed25519 key | new RSA 4096 key       |
| Registries  | Terraform           | Terraform and OpenTofu |

Order of work (who does it):

1. Add a "moving" notice to the old repository's README, naming the new address. (done on the branch, uncommitted)
2. At the same time: merge `ci/release-please-alignment` in the old repository, which releases a v1 patch with the fixed modules, **and** create the new repository with the same history and CI setup, **without** the v1 tags. (maintainer approves both)
3. Create the RSA 4096 key and store `GPG_PRIVATE_KEY`, `GPG_PASSPHRASE`, `GPG_FINGERPRINT` and `RELEASE_TOKEN` in the new repository. (maintainer only: private key material)
4. In the new repository, point everything at the new address: provider address in `main.go`, `source` in examples and docs, README badges, `SECURITY.md`, issue template links, `AUTHOR_SLUG` in `GNUmakefile`. Remove the moving notice. Apply the rulesets. Start the release-please manifest and changelog from the fork point.
5. Build v2. Publish `2.0.0-beta.1` with a `Release-As` footer, then `2.0.0`.
6. Add the `secotron` provider and public key on the Terraform Registry. (maintainer)
7. After `2.0.0`: ask registry support to set `moved_to` on the old entry (maintainer sends, I can draft), and change the old notice from "moving" to "moved".
8. Submit provider and key to the OpenTofu registry through its GitHub issue forms. The registry rejects automated submissions. Submit only under `secotron`: indexed versions are generally permanent. (maintainer)

## Documentation

- Upgrade guide (`templates/guides/`, so `tfplugindocs` generates it): change `source`, run `terraform state replace-provider thomasgeens/resourcenamingtool secotron/resourcenamingtool`, map each v1 attribute to v2. It warns that a changed name can force resource replacement: compare outputs before applying.
- Rewrite README, examples, descriptions and the architecture section of `CLAUDE.md`. Keep the CAF / WAF / GCP claim only as far as the pattern tests support it.

## Checked and not checked

Checked with a throwaway provider on Terraform 1.15.8 and OpenTofu 1.12.1: data source value into a variadic dynamic function, variable-backed settings, two aliases, hand-written layer, unknown override, and the error from unknown provider settings.

Also checked (2026-12-29, same two versions): a dynamic computed attribute holding a nested object, passed into the function, with a clean second plan.

Not checked: any version older than those two. CI covers 1.8 and later.

## Documentation site

docs.secotron.eu imports a folder of hand-written pages from each product repository. It cannot use `docs/` here: `tfplugindocs` generates that folder in the registry's layout and `make generate` deletes it. The pages go in `website/` (frontmatter `title` and `description`, `sidebar.json`), with:

- here: `website/` and a workflow that sends `repository_dispatch` to `SECOTRON/docs` (secret `DOCS_DISPATCH_TOKEN`);
- in `SECOTRON/docs`: an entry in `products.json` with `"docs": "website"`, a checkout step in `deploy.yml`, a card on the index page.

The site documents v2 only.

## Namespace move: what the research found

Researched 2026-12-29. No in-place rename of a registry address was found.

- Terraform Registry support handles a move by publishing under the new namespace and then setting `moved_to` on the old entry: banner, hidden from search, warning on `terraform init` ([support issue 65](https://github.com/hashicorp/terraform-registry-support/issues/65)). The old address stays.
- In that case the repository was transferred, the old entry stopped at its last release, and the new one did not list the earlier versions. That publisher also changed signing key.
- The current signing key `B31EF120DB825A9F` is Ed25519. HashiCorp documents that ECC keys are not accepted, although this one is registered.
- OpenTofu accepts tags with or without `v`.

Not known: how quickly support sets `moved_to`, and how current Terraform shows it. Also not checked: whether support sets it between repositories that were never transferred.

## Decisions

Decided by the maintainer:

- **Namespace:** new `SECOTRON` repository and signing key; the old repository stays.
- **Built-in patterns:** include them all.
- **Empty components:** optional syntax in patterns.
- **Order:** old and new repository at once, with the move announced on the old repository now.

Open decisions: none.
