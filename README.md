# DevOps-Kit
> A working devops engineer's quick-reference: notes, snippets, and configs for Docker, Kubernetes, Terraform, Ansible, CI/CD, and observability.

![Last commit](https://img.shields.io/github/last-commit/snehitha3907/DevOps-Kit)  ![Top language](https://img.shields.io/github/languages/top/snehitha3907/DevOps-Kit)  ![Languages](https://img.shields.io/github/languages/count/snehitha3907/DevOps-Kit)  ![Repo size](https://img.shields.io/github/repo-size/snehitha3907/DevOps-Kit)

> **New here? Start at [the learning path](00_index/learning-path.md).** It walks you from first-contact to confident in a sensible order — read that before this table.

## Who this is for
A working devops engineer's shelf of first-contact notes, runnable snippets, and configs. Grab what you need and adapt it: most tool folders pair a primer with material you can copy straight into your own project. It deliberately does not try to replace each tool's official docs.

## What's in here
Primers, notes, scripts, configs, manifests, snippets, notebooks, Dockerfiles, and templates across the devops tools on disk — AWS, Azure, and GCP; Docker and Kubernetes; ArgoCD and Flux CD; Ansible, Terraform, OpenTofu, Pulumi, and Helm; GitHub, GitHub Actions, GitLab CI, and Jenkins; Prometheus, Grafana, OpenTelemetry, Trivy, and HashiCorp Vault. Foundational concept primers live under `docs/`, and guided exercises tied to the learning path live under `learn/`.

## Quick links
- [07-pulumi-first-stack](learn/12-electives/07-pulumi-first-stack.md) — learn note.
- [gitlab-ci-sample-app-build-scan-push](GitLab CI/configs/gitlab-ci-sample-app-build-scan-push.yml) — GitLab CI configuration.
- [04-gitlab-ci-pipeline](learn/12-electives/04-gitlab-ci-pipeline.md) — learn note.
- [08-flux-gitops-alternative](learn/12-electives/08-flux-gitops-alternative.md) — learn note.
- [grafana-cloud-datasource](Grafana Cloud/configs/grafana-cloud-datasource.yaml) — Grafana Cloud configuration.

## Layout
- **00_index** — Topics map, quick links, glossary, and learning path.
- **AWS** — CLI setup, S3/EC2/VPC builders, IAM least-privilege walkthroughs, deployment comparisons.
- **Ansible** — Playbooks, inventories, roles, templates, and execution-pattern notebooks.
- **ArgoCD** — GitOps primer, Application and ApplicationSet manifests, installation, health checks.
- **Azure** — CLI setup, Bicep and Python SDK, AKS cluster with addons, Container Apps, cleanup.
- **Docker** — Dockerfiles, Compose stacks, build-strategy and networking notebooks, health checks.
- **Flux CD** — Flux CLI primer, bootstrap, GitRepository/Kustomization manifests, pre-flight checks.
- **GCP** — gcloud setup, Compute and Cloud Storage, IAM, startup scripts, scripted Cloud Run deployment.
- **Git** — Branching, hooks, worktrees, bisect, merge strategies, repository scaffolds.
- **GitHub** — Repository operations, scaffolds, issue forms, branch protection, API examples, release automation.
- **GitHub Actions** — Workflows, reusable and multi-environment deploys, OIDC with AWS, secret management.
- **GitLab CI** — Pipeline primer, runner setup, variables and artifacts, multi-project and child pipelines.
- **Grafana** — Primer, Docker install, dashboards, provisioning, Prometheus/Alertmanager wiring.
- **Grafana Cloud** — Hosted dashboards, agent scrape config, remote write, HTTP-API dashboards.
- **Helm** — Chart inspection, values files, demo and Redis charts, microservice chart, chart testing.
- **Jenkins** — Primer, declarative pipeline syntax, Jenkinsfile, first CLI job.
- **Kubernetes** — kubectl notes, workloads, probes, Gateway API, HPA/PDB, overlays, operator scaffold.
- **OpenTelemetry** — Collector install, OTLP export, context propagation, instrumented services.
- **OpenTofu** — Primer, local config, S3 remote state with workspaces, reusable module, custom provider.
- **Prometheus** — Scrape configs, exporters, recording vs alerting rules, Alertmanager routing, stack template.
- **Pulumi** — Python and TypeScript scaffolds, multi-stack structure, reusable components.
- **Terraform** — Primer, modules, workspaces, remote state, 1.9 migration, testing, registry publishing.
- **Trivy** — Image and filesystem scanning, scan modes, severity policies, OPA/Rego policy-as-code.
- **HashiCorp Vault** — Primer, dev server, KV engine, secret injection, least-privilege policies.
- **docs** — Foundational concept primers (CI/CD, containers, IaC, Linux, monitoring, networking, scripting, version control).
- **learn** — Guided exercises referenced by the learning path.

A few tools also keep short-form folders (`tf/`, `k8s/`, `graf/`, `vlt/`, `aws/`, `az/`, `gcp/`, `git/`, `grafc/`, `jnk/`, `otel/`, `plm/`, `pro/`, `docker/`). `00_index/topics.md` groups both spellings under the same tool.

## Coverage
<details><summary>Coverage table</summary>

| Tool | Notes | Docs | Snippets | Scripts | Configs | Manifests | Notebooks | Dockerfiles | Templates | Last verified |
|---|---|---|---|---|---|---|---|---|---|---|
| AWS | 2 | 2 | 3 | 7 | 3 | — | 1 | — | 7 | 2026-10-07 |
| Ansible | 10 | 7 | 2 | 4 | 10 | 10 | 2 | 1 | 68 | 2026-10-28 |
| ArgoCD | 3 | 2 | 1 | 3 | 3 | 2 | — | — | 13 | 2026-10-20 |
| Azure | 4 | 2 | 3 | 5 | 2 | 2 | — | — | 10 | 2026-10-08 |
| Docker | 6 | 11 | 2 | 5 | 1 | 9 | 3 | 9 | 12 | 2026-10-29 |
| Flux CD | 2 | 2 | — | 2 | 2 | — | — | — | — | 2026-10-20 |
| GCP | 2 | 1 | 2 | 6 | 4 | — | — | — | — | 2026-09-28 |
| Git | 6 | 15 | 1 | 14 | — | — | 3 | — | 46 | 2026-09-25 |
| GitHub | 11 | 7 | 3 | 7 | 7 | 1 | 2 | 1 | 17 | 2026-10-10 |
| GitHub Actions | 5 | 7 | 1 | 4 | 5 | — | — | 1 | 3 | 2026-10-27 |
| GitLab CI | 4 | 2 | 1 | 5 | 5 | — | — | 1 | 8 | 2026-10-22 |
| Grafana | 4 | 3 | — | 2 | 4 | — | — | — | — | 2026-10-20 |
| Grafana Cloud | 2 | — | 1 | 1 | 4 | — | — | — | — | — |
| Helm | 3 | 6 | 1 | 5 | 5 | 15 | 1 | — | 27 | 2026-10-21 |
| Jenkins | 2 | — | — | 2 | — | — | — | — | — | — |
| Kubernetes | 10 | 6 | 2 | 5 | 2 | 7 | 2 | — | 70 | 2026-10-25 |
| OpenTelemetry | 2 | 2 | 2 | 3 | 3 | — | — | — | — | 2026-10-14 |
| OpenTofu | 2 | 4 | — | 3 | 2 | — | 2 | — | 6 | 2026-10-10 |
| Prometheus | 2 | 4 | 1 | 6 | 5 | 3 | 1 | — | 18 | 2026-10-29 |
| Pulumi | 2 | 2 | 1 | 4 | 3 | — | — | — | 13 | 2026-10-14 |
| Terraform | 6 | 8 | 3 | 4 | 10 | 2 | 2 | — | 39 | 2026-10-27 |
| Trivy | 5 | 2 | 2 | 5 | 3 | — | — | — | — | 2026-10-19 |
| HashiCorp Vault | 3 | 2 | — | 4 | 3 | — | — | — | — | 2026-10-25 |

</details>

## Status
Keeping the navigation and coverage tables in step with the tool folders on disk. First-contact notes and runnable material remain the main growth area.

---
_Last updated: 2026-12-13_
