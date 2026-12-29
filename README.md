# terraform-provider-resourcenamingtool

[![CI](https://github.com/thomasgeens/terraform-provider-resourcenamingtool/actions/workflows/ci.yml/badge.svg)](https://github.com/thomasgeens/terraform-provider-resourcenamingtool/actions/workflows/ci.yml)
[![Registry](https://img.shields.io/badge/Terraform_Registry-thomasgeens%2Fresourcenamingtool-blueviolet)](https://registry.terraform.io/providers/thomasgeens/resourcenamingtool/latest)

Terraform provider that generates consistent, cloud-compliant resource names following Microsoft CAF, AWS WAF, and GCP naming conventions.

> **This provider has moved.** New versions are published as [`secotron/resourcenamingtool`](https://registry.terraform.io/providers/secotron/resourcenamingtool/latest) from [SECOTRON/terraform-provider-resourcenamingtool](https://github.com/SECOTRON/terraform-provider-resourcenamingtool). Version 2 has breaking changes: follow the [upgrade guide](https://github.com/SECOTRON/terraform-provider-resourcenamingtool/blob/main/docs/guides/upgrade-v2.md). Version 1 stays available as `thomasgeens/resourcenamingtool`, and the instructions below describe version 1.

## Requirements

- Terraform >= 1.8.0 (required for [Provider Functions](https://developer.hashicorp.com/terraform/plugin/framework/functions))

## Installation

```hcl
terraform {
  required_version = ">= 1.8.0"
  required_providers {
    resourcenamingtool = {
      source  = "thomasgeens/resourcenamingtool"
      version = "~> 1.0"
    }
  }
}
```

## Quick Start

```hcl
provider "resourcenamingtool" {
  default_environment = {
    fullname  = "production"
    shortcode = "prod"
    char      = "p"
  }
  default_region = {
    fullname  = "westeurope"
    shortcode = "we"
    char      = "w"
  }
  default_basename = {
    fullname  = "myapp"
    shortcode = "app"
    char      = "a"
  }
  additional_naming_patterns = {
    "azurerm_resource_group"   = "rg-{basename}-{environment:short}-{region:short}"
    "azurerm_storage_account"  = "{basename}{environment:char}{region:char}{instance}"
  }
}

# Required: loads provider config during ValidateConfig
data "resourcenamingtool_status" "init" {}

output "resource_group_name" {
  value = provider::resourcenamingtool::generate_resource_name([{
    resource_type = { fullname = "azurerm_resource_group" }
  }])
  # → "rg-myapp-prod-we"
}

output "storage_account_name" {
  value = provider::resourcenamingtool::generate_resource_name([{
    resource_type = { fullname = "azurerm_storage_account" }
    additional_components = {
      "instance.fullname"  = "001"
      "instance.shortcode" = "01"
      "instance.char"      = "1"
    }
  }])
  # → "myapppw1"
}
```

> **Note:** The `data "resourcenamingtool_status" "init" {}` block is required to ensure the provider configuration is loaded during the `ValidateConfig` RPC. Add it once in your `provider.tf`.

## Documentation

Full schema, component reference, and cloud-provider examples:
[registry.terraform.io/providers/thomasgeens/resourcenamingtool](https://registry.terraform.io/providers/thomasgeens/resourcenamingtool/latest/docs)

## Pre-release versions

Pre-release builds (for example `2.0.0-beta.1`) are published to the Terraform Registry for early testing. Open-ended constraints like `~> 1.0` never select them — you must pin the exact version:

```hcl
terraform {
  required_providers {
    resourcenamingtool = {
      source  = "thomasgeens/resourcenamingtool"
      version = "1.4.0-beta.1"
    }
  }
}
```

See [CONTRIBUTING.md](CONTRIBUTING.md#releases) for how releases are cut.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development setup, commit conventions, and the release process.
