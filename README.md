# DevOps-Kit
> A working devops engineer's shelf — notes, snippets, and configs for AWS, Azure, GCP, Docker, Kubernetes, Terraform, OpenTofu, Ansible, Pulumi, Helm, ArgoCD, Flux CD, GitHub, GitLab CI, Jenkins, Prometheus, Grafana, OpenTelemetry, Trivy, and HashiCorp Vault.

![Last commit](https://img.shields.io/github/last-commit/snehitha3907/DevOps-Kit)  ![Top language](https://img.shields.io/github/languages/top/snehitha3907/DevOps-Kit)  ![Languages](https://img.shields.io/github/languages/count/snehitha3907/DevOps-Kit)  ![Repo size](https://img.shields.io/github/repo-size/snehitha3907/DevOps-Kit)

> **New here? Start at [the learning path](00_index/learning-path.md).** It walks you from first-contact to confident in a sensible order — read that before this table.

## Who this is for

A working devops engineer's quick-reference of first-contact notes, runnable snippets, and configs. Grab what you need and adapt it: most tool folders pair a primer with material you can copy straight into your own project. It deliberately does not try to replace each tool's official docs, and it is not a tutorial site.

## What's in here

Primers, notes, scripts, configs, manifests, snippets, notebooks, Dockerfiles, and templates across the devops tools on disk — AWS, Azure, and GCP; Docker and Kubernetes; ArgoCD and Flux CD; Ansible, Terraform, OpenTofu, Pulumi, and Helm; GitHub, GitHub Actions, GitLab CI, and Jenkins; Prometheus, Grafana, OpenTelemetry, Trivy, and HashiCorp Vault. Foundational concept primers live under `docs/`, and guided exercises tied to the learning path live under `learn/`.

## Quick links

- [The network module again, in Pulumi](learn/12-electives/07-pulumi-first-stack.md) — Recreate a VPC in Pulumi and compare it with the Terraform module.
- [Build, scan, and push a sample app image in GitLab CI](GitLab CI/configs/gitlab-ci-sample-app-build-scan-push.yml) — Single-file pipeline: build the sample app image tagged with the commit SHA, push it, then scan it with Trivy so a CRITICAL finding fails the pipeline.
- [Rebuild the sample app pipeline in GitLab CI](learn/12-electives/04-gitlab-ci-pipeline.md) — Elective notes on building a pipeline in GitLab CI.
- [The GitOps setup again, with Flux](learn/12-electives/08-flux-gitops-alternative.md) — Elective notes on replacing ArgoCD with Flux.
- [Provision Grafana to read a hosted Prometheus stack](Grafana Cloud/configs/grafana-cloud-datasource.yaml) — Drop this Grafana data-source config under /etc/grafana/provisioning/datasources/ and restart Grafana.

## Layout

- **00_index/** — Topics map, quick links, glossary, and learning path.
- **AWS/** — CLI setup, S3/EC2/VPC builders, IAM least-privilege walkthroughs, and deployment-approach comparisons.
- **Ansible/** — Playbooks, inventories, roles, templates, and execution-pattern notebooks.
- **ArgoCD/** — GitOps primer, Application and ApplicationSet manifests, installation, and health checks.
- **Azure/** — CLI setup, Bicep and Python SDK, AKS cluster with addons, Container Apps, and cleanup.
- **Docker/** — Dockerfiles, Compose stacks, build-strategy and networking notebooks, and health checks.
- **Flux CD/** — Flux CLI primer, bootstrap, GitRepository/Kustomization manifests, and pre-flight checks.
- **GCP/** — gcloud setup, Compute and Cloud Storage, IAM, startup scripts, and scripted Cloud Run deployment.
- **Git/** — Branching, hooks, worktrees, bisect, merge strategies, and repository scaffolds.
- **GitHub/** — Repository operations, scaffolds, issue forms, branch protection, API examples, and release automation.
- **GitHub Actions/** — Workflows, reusable and multi-environment deploys, OIDC with AWS, and secret management.
- **GitLab CI/** — Pipeline primer, runner setup, variables and artifacts, multi-project and child pipelines.
- **Grafana/** — Primer, dashboards, provisioning, and Prometheus/Alertmanager wiring.
- **Grafana Cloud/** — Hosted dashboards, agent scrape config, remote write, and HTTP-API dashboards.
- **Helm/** — Chart inspection, values files, demo and Redis charts, microservice chart, and chart testing.
- **HashiCorp Vault/** — Primer, dev server, KV engine, secret injection, and least-privilege policies.
- **Jenkins/** — Primer, declarative pipeline syntax, Jenkinsfile, and a first CLI job.
- **Kubernetes/** — kubectl notes, workloads, probes, Gateway API, HPA/PDB, overlays, and an operator scaffold.
- **OpenTelemetry/** — Collector install, OTLP export, context propagation, and instrumented services.
- **OpenTofu/** — Primer, local config, S3 remote state with workspaces, reusable module, and custom provider.
- **Prometheus/** — Scrape configs, exporters, recording vs alerting rules, Alertmanager routing, and a stack template.
- **Pulumi/** — Primer, Python and TypeScript scaffolds, multi-stack structure, and reusable components.
- **Terraform/** — Primer, modules, workspaces, remote state, 1.9 migration, testing, and registry publishing.
- **Trivy/** — Image and filesystem scanning, scan modes, severity policies, and OPA/Rego policy-as-code.
- **docs/** — Foundational concept primers (CI/CD, containers, IaC, Linux, monitoring, networking, scripting, version control).
- **learn/** — Guided exercises referenced by the learning path.

A few tools also keep short-form folders (`tf/`, `k8s/`, `graf/`, `vlt/`, and others). `00_index/topics.md` groups both spellings under the same tool.

## Coverage

<details><summary>Coverage table</summary>

| Tool | Notes | Docs | Snippets | Scripts | Configs | Manifests | Notebooks | Dockerfiles | Templates | Last verified |
|---|:-----:|:----:|:--------:|:-------:|:-------:|:---------:|:-----------:|:---------:|:---|:---|
| AWS | 2 | 2 | 3 | 7 | 3 | 0 | 1 | 0 | 7 | 2026-10-07 |
| Ansible | 10 | 7 | 2 | 4 | 10 | 10 | 2 | 1 | 68 | 2026-10-28 |
| ArgoCD | 3 | 2 | 1 | 3 | 3 | 2 | 0 | 0 | 13 | 2026-10-20 |
| Azure | 4 | 2 | 3 | 5 | 2 | 2 | 0 | 0 | 10 | 2026-10-08 |
| Docker | 6 | 11 | 2 | 5 | 1 | 9 | 3 | 9 | 12 | 2026-10-29 |
| Flux CD | 2 | 2 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 2026-10-20 |
| GCP | 2 | 1 | 2 | 6 | 4 | 0 | 0 | 0 | 0 | 2026-09-28 |
| Git | 6 | 15 | 1 | 14 | 0 | 0 | 3 | 0 | 46 | 2026-10-27 |
| GitHub | 11 | 7 | 3 | 7 | 7 | 1 | 2 | 1 | 17 | 2026-10-10 |
| GitHub Actions | 5 | 7 | 1 | 4 | 5 | 0 | 0 | 1 | 3 | 2026-10-27 |
| GitLab CI | 4 | 2 | 1 | 5 | 5 | 0 | 0 | 1 | 8 | 2026-10-22 |
| Grafana | 4 | 3 | 0 | 2 | 4 | 0 | 0 | 0 | 0 | 2026-10-20 |
| Grafana Cloud | 2 | 0 | 1 | 1 | 4 | 0 | 0 | 0 | 0 | — |
| HashiCorp Vault | 3 | 2 | 0 | 4 | 3 | 0 | 0 | 0 | 0 | 2026-10-25 |
| Helm | 3 | 6 | 1 | 5 | 5 | 15 | 1 | 0 | 27 | 2026-10-21 |
| Jenkins | 2 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | — |
| Kubernetes | 10 | 6 | 2 | 5 | 2 | 7 | 2 | 0 | 70 | 2026-10-25 |
| OpenTelemetry | 2 | 2 | 2 | 3 | 3 | 0 | 0 | 0 | 0 | 2026-10-14 |
| OpenTofu | 2 | 4 | 0 | 3 | 2 | 0 | 2 | 0 | 6 | 2026-10-10 |
| Prometheus | 2 | 3 | 1 | 5 | 5 | 1 | 1 | 0 | 18 | 2026-10-28 |
| Pulumi | 2 | 2 | 1 | 4 | 3 | 0 | 0 | 0 | 13 | 2026-10-14 |
| Terraform | 6 | 8 | 3 | 4 | 10 | 2 | 2 | 0 | 39 | 2026-10-27 |
| Trivy | 5 | 2 | 2 | 5 | 3 | 0 | 0 | 0 | 0 | 2026-10-19 |

</details>

## Status

Currently keeping the navigation and coverage tables in step with the tool folders on disk. First-contact notes and runnable material remain the main growth area.

---

_Last updated: 2026-12-20_