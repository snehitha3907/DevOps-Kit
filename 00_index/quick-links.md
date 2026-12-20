# Quick Links

## I need to...

### Install a tool

- [Install and explore AWS](../AWS/scripts/2026-08-13-install-aws-cli-v2-and-configure-app-default.sh)
- [Install and explore Ansible](../Ansible/scripts/install-and-first-adhoc.sh)
- [Install and explore ArgoCD](../ArgoCD/scripts/2026-07-23-install-argocd-and-access-ui.sh)
- [Install and explore Azure](../Azure/scripts/2026-07-13-install-azure-cli-and-login.sh)
- [Install and explore Docker](../Docker/scripts/install-and-run-first-container.sh)
- [Install and explore Flux CD](../FluxCD/scripts/2026-09-19-install-flux-cli-and-run-flux-check-pre.sh)
- [Install and explore GCP](../GCP/scripts/2026-08-23-install-gcloud-cli-and-configure-creds.sh)
- [Install and explore Git](../Git/scripts/install-and-first-commit.sh)
- [Install and explore GitHub Actions](../GitHub Actions/scripts/2026-07-13-install-gh-actions-extension.sh)
- [Install and explore GitLab CI](../GitLab CI/scripts/2026-06-22-install-runner-and-register.sh)
- [Install and explore Helm](../Helm/scripts/2026-07-23-install-helm-and-explore-cli.sh)
- [Install and explore Kubernetes](../Kubernetes/scripts/install-kind-and-first-cluster.sh)
- [Install and explore OpenTofu](../OpenTofu/scripts/2026-07-18-install-opentofu-and-verify.sh)
- [Install and explore Prometheus](../Prometheus/scripts/2026-07-23-install-prometheus-and-verify-metrics.sh)
- [Install and explore Terraform](../Terraform/scripts/install-and-init.sh)
- [Install and explore Trivy](../Trivy/scripts/2026-07-12-install-trivy-and-scan-filesystem.sh)
- [Install and explore Grafana](../graf/scripts/2026-09-25-install-grafana-with-docker.sh)
- [Install and explore OpenTelemetry](../otel/scripts/2026-09-26-install-collector-and-run-otlp-pipeline.sh)
- [Install and explore Pulumi](../plm/scripts/2026-09-19-install-pulumi-cli-and-init-project.sh)
- [Install and explore HashiCorp Vault](../vlt/scripts/2026-09-30-install-vault-and-first-secrets-engine.sh)

### Read a primer first

#### Foundational concepts

- [Primer: CI/CD concepts](../docs/concepts/ci-cd-concepts/0000-primer-ci-cd-concepts.md)
- [Primer: Containerization concepts](../docs/concepts/containerization-concepts/0000-primer-containerization-concepts.md)
- [Primer: Infrastructure as Code concepts](../docs/concepts/infrastructure-as-code-concepts/0000-primer-infrastructure-as-code-concepts.md)
- [Primer: Linux & System Administration](../docs/concepts/linux-system-administration/0000-primer-linux-system-administration.md)
- [Primer: Monitoring & Observability concepts](../docs/concepts/monitoring-observability-concepts/0000-primer-monitoring-observability-concepts.md)
- [Primer: Networking fundamentals](../docs/concepts/networking-fundamentals/0000-primer-networking-fundamentals.md)
- [Primer: Scripting & Automation (Bash/Python)](../docs/concepts/scripting-automation-bash-python/0000-primer-scripting-automation-bash-python.md)
- [Primer: Version Control concepts](../docs/concepts/version-control-concepts/0000-primer-version-control-concepts.md)

#### Tools

- [AWS primer](../AWS/notes/0000-primer-aws.md)
- [Ansible primer](../Ansible/notes/0000-primer-ansible.md)
- [ArgoCD primer](../ArgoCD/notes/0000-primer-argocd.md)
- [Azure primer](../Azure/notes/0000-primer-azure.md)
- [Docker primer](../Docker/notes/0000-primer-docker.md)
- [GCP primer](../GCP/notes/0000-primer-gcp.md)
- [Git primer](../Git/notes/0000-primer-git.md)
- [GitHub primer](../GitHub/notes/0000-primer-github.md)
- [GitHub Actions primer](../GitHub Actions/notes/0000-primer-github-actions.md)
- [GitLab CI primer](../GitLab CI/notes/0000-primer-gitlab-ci-cd.md)
- [Grafana primer](../graf/notes/0000-primer-grafana.md)
- [Helm primer](../Helm/notes/0000-primer-helm.md)
- [Jenkins primer](../jnk/notes/0000-primer-jenkins.md)
- [Kubernetes primer](../Kubernetes/notes/0000-primer-kubernetes.md)
- [OpenTelemetry primer](../otel/notes/0000-primer-opentelemetry.md)
- [OpenTofu primer](../OpenTofu/notes/0000-primer-opentofu.md)
- [Prometheus primer](../Prometheus/notes/0000-primer-prometheus.md)
- [Pulumi primer](../plm/notes/0000-primer-plm.md)
- [Terraform primer](../Terraform/notes/0000-primer-terraform.md)
- [Trivy primer](../Trivy/notes/0000-primer-trivy.md)
- [HashiCorp Vault primer](../vlt/notes/0000-primer-vlt.md)

### Work with Terraform

- [Terraform primer](../Terraform/notes/0000-primer-terraform.md)
- [Terraform module version pinning and migration plan](../Terraform/configs/terraform-module-version-pinning-and-migration-plan.hcl)
- [Reusable S3 module variables](../Terraform/configs/reusable-s3-module/variables.tf)
- [Simple EC2 app](../Terraform/manifests/simple-ec2-app.tf)
- [Multi-environment scaffold versions](../tf/templates/multi-environment-terraform-project-scaffold/versions.tf)

### Work with OpenTofu

- [OpenTofu primer](../OpenTofu/notes/0000-primer-opentofu.md)
- [OpenTofu minimal local backend](../OpenTofu/configs/2026-08-25-minimal-local-backend.hcl)
- [OpenTofu minimal local config](../OpenTofu/configs/2026-07-18-minimal-local-config.tf)
- [OpenTofu reusable module versions](../OpenTofu/templates/aws-reusable-module/versions.tf)

### Work with Docker

- [Docker primer](../Docker/notes/0000-primer-docker.md)
- [Multi-service app config](../Docker/configs/multi-service-app.yaml)
- [Docker production deployment with HA](../docker/manifests/production-docker-deployment-with-ha.yaml)
- [Multi-service compose with healthchecks](../Docker/templates/multi-service-compose-with-healthchecks/compose.yaml)

### Work with Kubernetes

- [Kubernetes primer](../Kubernetes/notes/0000-primer-kubernetes.md)
- [Kubernetes incident runbook](../Kubernetes/configs/incident-runbook.yaml)
- [Deployment and service with probes](../Kubernetes/configs/2026-08-12-deployment-service-go-app-with-probes.yaml)
- [Deploy first nginx pod with kubectl](../k8s/manifests/2026-10-27-deploy-my-first-nginx-pod-with-kubectl.yaml)
- [Falco/Kyverno security resource set](../k8s/templates/workload-clusters/cluster-resource-sets/security-falco-kyverno.yaml)

### Work with AWS

- [AWS primer](../AWS/notes/0000-primer-aws.md)
- [ECS blue-green service deployment](../AWS/configs/ecs-service-deployment-blue-green.yaml)
- [Minimal AWS config](../AWS/configs/2026-07-13-minimal-aws-config.ini)
- [AWS Control Tower landing zone variables](../aws/templates/aws-control-tower-landing-zone/variables.tf)

### Work with Azure

- [Azure primer](../Azure/notes/0000-primer-azure.md)
- [Azure Key Vault access policy](../az/configs/azure-key-vault-access-policy.json)
- [Container Apps microservices config](../Azure/configs/container-apps-microservices.yaml)
- [Container Apps multi-service deployment](../az/manifests/container-apps-multi-service-deployment.yaml)
- [AKS cluster module](../Azure/templates/aks-cluster-with-addons/modules/aks-cluster.bicep)

### Work with GCP

- [GCP primer](../GCP/notes/0000-primer-gcp.md)
- [GCloud IAM config](../gcp/configs/gcloud-iam-config.yaml)
- [Service account and IAM config](../GCP/configs/service-account-and-iam-config.yaml)

### Work with Git

- [Git primer](../Git/notes/0000-primer-git.md)
- [Git workflow automation setup](../Git/templates/git-workflow-automation/scripts/setup-workflow.sh)

### Work with GitHub

- [GitHub primer](../GitHub/notes/0000-primer-github.md)
- [GitHub issue templates and labels](../GitHub/configs/issue-templates-and-labels.yaml)
- [GitHub stale config](../GitHub/configs/dot-github-repository/stale.yml)
- [GitHub environments deployment protection](../GitHub/manifests/github-environments-deployment-protection.yaml)
- [GitHub SECURITY template](../GitHub/templates/github-security-compliance/SECURITY.md)

### Ship with GitHub Actions

- [GitHub Actions primer](../GitHub Actions/notes/0000-primer-github-actions.md)
- [Reusable deployment workflow with environment gates](../GitHub Actions/configs/reusable-deployment-workflow-environment-gates-approval.yaml)
- [GitHub Actions matrix node workflow](../GitHub Actions/configs/2026-08-07-matrix-node-workflow.yaml)

### Ship with GitLab CI

- [GitLab CI primer](../GitLab CI/notes/0000-primer-gitlab-ci-cd.md)
- [Minimal GitLab CI Docker build deploy k8s](../GitLab CI/configs/minimal-gitlab-ci-docker-build-deploy-kubernetes.yaml)
- [GitLab CI sample app build scan push](../GitLab CI/configs/gitlab-ci-sample-app-build-scan-push.yml)

### Run a Jenkins pipeline

- [Jenkins primer](../jnk/notes/0000-primer-jenkins.md)

### GitOps with ArgoCD and Flux CD

- [ArgoCD primer](../ArgoCD/notes/0000-primer-argocd.md)
- [Flux CD quickstart trip-ups](../FluxCD/notes/2026-09-30-flux-quickstart-trip-ups.md)

### Observe with Prometheus, Grafana, OpenTelemetry

- [Prometheus primer](../Prometheus/notes/0000-primer-prometheus.md)
- [Grafana primer](../graf/notes/0000-primer-grafana.md)
- [OpenTelemetry primer](../otel/notes/0000-primer-opentelemetry.md)

### Manage secrets with Vault

- [HashiCorp Vault primer](../vlt/notes/0000-primer-vlt.md)

### Automate with a script

- [Log parsing and filtering exercise](../docs/concepts/scripting-automation-bash-python/snippets/2026-08-07-log-parsing-filtering.py)

### Complete an end-to-end capstone

- [Capstone exercise](../learn/11-operations/02-capstone.md)
