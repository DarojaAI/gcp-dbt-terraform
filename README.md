# terraform-google-dbt-runner

> **Note:** This module is in the process of being renamed from `gcp-dbt-terraform`
> to `terraform-google-dbt-runner` for Terraform Registry compatibility. Until the
> rename ships, use `github.com/DarojaAI/gcp-dbt-terraform` in source URLs.

A reusable Terraform module that provisions a Cloud Run Job for executing dbt
against a private PostgreSQL database on GCP, with direct VPC egress, Workload
Identity Federation for GitHub Actions, and Secret Manager-backed credentials.

## Usage

```hcl
module "dbt_runner" {
  source  = "github.com/DarojaAI/terraform-google-dbt-runner?ref=v1.1.0"

  project_id  = "my-gcp-project"
  environment = "prod"

  network_id    = "projects/my-project/global/networks/my-vpc"
  subnetwork_id = "projects/my-project/regions/us-central1/subnetworks/my-subnet"

  postgres_host            = "10.0.0.2"
  postgres_password_secret = "projects/123/secrets/db-password"

  dbt_image_uri       = "gcr.io/my-project/dbt:latest"
  wif_service_account = "github-actions@my-project.iam.gserviceaccount.com"
}
```

## Architecture

This module wires up:

1. A `google_cloud_run_v2_job` with direct VPC egress (`PRIVATE_RANGES_ONLY`).
2. A dedicated service account `<repo_prefix>-<environment>-dbt-runner`.
3. IAM bindings so the job can read the Postgres password from Secret Manager
   and reach the private subnetwork.
4. A `roles/run.invoker` binding so a Workload-Identity-Federated GitHub
   Actions service account can `gcloud run jobs execute` the job.

The Postgres password is **never** a Terraform variable — pass a Secret Manager
reference and the job pulls it via `value_source.secret_key_ref` at runtime.

## dbt configuration guidance

### Connection keepalives

`dbt/profiles.yml.tpl` sets `keepalives_idle: 30` on every target. With `0`
(the libpq default, i.e. the OS setting) idle connections can hang for hours
after a network drop and leak connections from Cloud Run jobs. 30 seconds is the
recommended probe interval. See the
[PostgreSQL docs](https://www.postgresql.org/docs/current/runtime-config-connection.html).

### REPO_PREFIX and PostgreSQL schema names

`repo_prefix` uses hyphens (e.g. `rag-research`), which suits GCP resource names
but not unquoted PostgreSQL schema names (`rag_research`). The module sets the
`REPO_PREFIX` container env var to `var.repo_prefix` **unchanged**, and
`REPO_PREFIX` is a reserved key, so `dbt_env_vars` cannot override it. If your
schemas need underscores, convert in dbt, for example in `profiles.yml` /
`dbt_project.yml`:

```yaml
schema: "{{ env_var('REPO_PREFIX', 'rag') | replace('-', '_') }}_bronze"
```

### dbt packages

See [`dbt/packages.yml.example`](./dbt/packages.yml.example) (dbt_utils, dbt_date,
pinned ranges). `Dockerfile.dbt` runs `dbt deps` if `dbt/packages.yml` exists.

### Custom environment variables (`dbt_env_vars`)

`dbt_env_vars` (`map(string)`) passes plain, non-secret env vars to the container.
Reserved keys (rejected by validation): `POSTGRES_*`, `REPO_PREFIX`, `DBT_TARGET`,
`DBT_COMMAND`. Examples: `ENABLE_INCREMENTAL_MODELS = "true"`,
`DBT_LOG_LEVEL = "debug"`. Do not put secrets here. See
[with-env-vars](./examples/with-env-vars/).

## Examples

| Example | Demonstrates |
|---|---|
| [basic](./examples/basic/) | Minimal usage; CI fixture |
| [with-env-vars](./examples/with-env-vars/) | Custom container env vars |
| [with-artifacts-bucket](./examples/with-artifacts-bucket/) | GCS bucket for dbt manifest/catalog |
| [with-failure-notifications](./examples/with-failure-notifications/) | Pub/Sub sink on Cloud Run Job failure |

## Provider configuration

This module does NOT declare a `provider "google"` block — the calling root
module must configure the provider. This is deliberate: a module with its own
provider block can't be used with `count`, `for_each`, or `depends_on`.

## Compatibility

- Terraform: `>= 1.6`
- Google provider: `~> 7.0`

See [VERSIONS.md](./VERSIONS.md) for the full compatibility matrix.

## Releasing

This module uses [release-please](https://github.com/googleapis/release-please)
driven by [Conventional Commits](https://www.conventionalcommits.org/).

- Land conventional commits (`feat:`, `fix:`, `feat!:`, `refactor!:`) on `main`.
- The `Release Please` workflow opens a release PR that bumps the version,
  updates `CHANGELOG.md`, and updates `.release-please-manifest.json`.
- Merging the release PR creates the `vX.Y.Z` tag and the GitHub Release.

Consumers pin tags directly: `source = "github.com/DarojaAI/gcp-dbt-terraform?ref=vX.Y.Z"`.

## License

Apache 2.0 — see [LICENSE](./LICENSE).
