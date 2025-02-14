# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "infra_aws_get_active_tickers" {
  source = "git::https://github.com/ThiagoPanini/brazilian-stocks.git?ref=infra/aws/get-active-tickers/v0.0.1"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

No providers.

## Modules

No modules.

## Resources

No resources.

## Inputs

No inputs.

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v0.0.1` (2025-02-14)

- [PR #2](https://github.com/ThiagoPanini/brazilian-stocks/pull/2) - pr(main): Testando Terraform Module Releaser
- config: testando CI para branch feature