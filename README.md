# Data product deployments (template)

> **[DandaOps](https://github.com/DandaOps)** · step 3 of 3: Data products — deployments template (YAML). The overview, the flow and the order of all repositories are on the [organization page](https://github.com/DandaOps).

Template for one **data product** repository (one per product, e.g. `pure-sales-databricks-asset-bundles-deployments`).
The DandaOps bootstrap creates the copy in the customer's GitHub organization (private) together with the
GitHub Environments `dev`, `test`, `prod` and their variable `DATABRICKS_CLIENT_ID`
(application ID of the Databricks service principal `bundles-<product>-<env>`).

> **Template repository.** This repository is a GitHub template (Settings → *Template repository*). Do not deploy from it directly: bootstrap creates one copy per data product (`<customer>-<product>-databricks-asset-bundles-deployments`) from it.

Before the first init this repository holds only parameters and CI:

| file | purpose |
|---|---|
| `cicd.yaml` | framework repository + ref (tag or SHA) used for the bundle template and `dbx_lib` |
| `bundle-init.json` | parameters of the bundle template: product name, cloud, workspace URLs, compute (`classic`\|`serverless`), notifications and the opt-in workloads (`include_sql`, `include_quality`, `include_ml`, `include_serving`, `include_app`, `include_lakebase`, `lakebase_sync`, `include_vector_search`, `include_genie`, `include_features`, `include_ai_gateway`); see the framework README |
| `.github/workflows/bundle.yml` | orchestrator: PR → pytest + validate (dev) · main → deploy dev → test → prod |
| `.github/workflows/_deploy.yml` | executor: one target, GitHub OIDC (`DATABRICKS_AUTH_TYPE=github-oidc`), validate → deploy → `bundle run` for each Databricks App (deploy only uploads app source; no-op without apps) |

## Prerequisites (provided by the DandaOps Platform)

| what | name |
|---|---|
| catalog per environment | `<env>_<product>` (e.g. `dev_sales`) |
| landing volume (file-arrival trigger) | `/Volumes/<env>_<product>/landing/files/` |
| cluster policy (looked up by name) | `bundles-<product>` |
| workspace access, grants, `CAN_USE` on the policy | service principal `bundles-<product>-<env>` |
| read access to test/prod resources | account group `data-engineers` |
| shared SQL warehouse (`include_sql`, `include_quality`, `include_app`, `include_genie`) | `wh-shared` |
| job notifications | notification destination `platform-alerts` |
| serverless cost attribution (`compute: serverless`) | usage policy `bundles-<product>-<env>` |

## One-time init (first pull request)

```bash
# 1. edit bundle-init.json: project_name, catalog_base (= product), cloud, workspace URLs
# 2. fetch the framework at the pinned ref
git clone --depth 1 --branch "$(yq '.framework.ref' cicd.yaml)" \
  "https://github.com/$(yq '.framework.repository' cicd.yaml)" .framework
# 3. render the bundle into the repository root (official Declarative Automation Bundles layout)
databricks bundle init .framework/templates/data-product --config-file bundle-init.json --output-dir .
# 4. check locally
uv run pytest
# 5. commit and open a pull request (.framework/ is git-ignored)
```

Until `databricks.yml` exists, CI only prints a notice and skips all jobs.

## Day-to-day flow

```
databricks.yml            bundle, artifacts (product + dbx_lib wheels), variables, targets dev/test/prod
resources/*.yml           schemas/volumes, jobs (file arrival, cluster size within the policy), pipelines
src/<project>/  tests/    product code and unit tests
```

- Pull request → `pytest` + `databricks bundle validate -t dev`.
- Merge to `main` → deploy `dev` → `test` → `prod` (prod waits for the environment's reviewers, where enabled).
- Compute: pick `node_type` / `max_workers` in `databricks.yml`; the Platform cluster policy enforces the limits.
- `run_as` for test/prod is `bundles-<product>-<env>` (`BUNDLE_VAR_run_as_sp`, set by CI).
- Upgrade the framework: change `framework.ref` in `cicd.yaml` (CI and local runs use the same ref). If its
  release notes name a new Databricks CLI, update the `databricks/setup-cli` SHA in `.github/workflows/_deploy.yml` in the same
  pull request; `bundle validate` in that pull request shows whether the bundle still fits.

Local deploy to `dev` with your own identity: `databricks bundle deploy -t dev` (needs `.framework/`, see step 2).

## License

Proprietary — all rights reserved. See [LICENSE](LICENSE). Commercial licensing on request: https://github.com/DandaOps
