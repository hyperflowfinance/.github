# PR policy

The `hyperflow-pr-policy` GitHub App checks every PR and posts the
`hyperflow/pr-policy` status. A repository needs no workflow and no secrets.

Code and runbook:
[infra-dev/terraform/pr-policy](https://github.com/hyperflowfinance/infra-dev/tree/main/terraform/pr-policy).

The reusable workflow `.github/workflows/policy.yml` is retired. A workflow that
still calls it fails at startup; delete that caller file.
