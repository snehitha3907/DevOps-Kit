# Topics

> A map of what's here. For a beginner-to-advanced reading order, see [learning-path.md](learning-path.md).

## AWS  ·  25 files

- **primer:** [AWS CLI — quick primer](../AWS/notes/0000-primer-aws.md)
- **Notes** (2): [AWS primer already exists](../AWS/notes/2026-07-13-primer-already-exists.md), [AWS CLI — quick primer](../AWS/notes/0000-primer-aws.md)
- **Docs** (2): [IAM cross-account roles with least privilege](../AWS/docs/iam-cross-account-roles-least-privilege.md), [IAM policy walkthrough: scoping least-privilege for a small app stack](../AWS/docs/iam-policy-least-privilege-walkthrough.md)
- **Snippets** (3): [2026 09 21 Create S3 Bucket And Upload Object](../AWS/snippets/2026-09-21-create-s3-bucket-and-upload-object.py), [2026 08 16 List And Tag Ec2 Instances](../AWS/snippets/2026-08-16-list-and-tag-ec2-instances.sh), [2026 08 12 List Ec2 And S3](../AWS/snippets/2026-08-12-list-ec2-and-s3.sh)
- **Scripts** (7): [Vpc With Private Endpoints](../AWS/scripts/vpc-with-private-endpoints.py), [Build Vpc Ec2 Rds Stack](../AWS/scripts/build-vpc-ec2-rds-stack.py), [2026 08 15 Deploy Static Website To S3](../AWS/scripts/2026-08-15-deploy-static-website-to-s3.sh)
  - _…and 4 more under `aws/` — browse the folder._
- **Configs** (3): [Ecs Service Deployment Blue Green](../AWS/configs/ecs-service-deployment-blue-green.yaml), [2026 07 13 Minimal Aws Config](../AWS/configs/2026-07-13-minimal-aws-config.ini), [2026 07 12 Minimal Aws Config](../AWS/configs/2026-07-12-minimal-aws-config.ini)
- **Notebooks** (1): [Comparing Deployment Approaches Boto3 Cloudformation Cdk](../AWS/notebooks/comparing-deployment-approaches-boto3-cloudformation-cdk.ipynb)
- **Templates** (7): [Main](../aws/templates/aws-control-tower-landing-zone/main.tf), [Variables](../aws/templates/aws-control-tower-landing-zone/variables.tf), [Outputs](../aws/templates/aws-control-tower-landing-zone/outputs.tf)
  - _…and 4 more under `aws/` — browse the folder._

## Ansible  ·  114 files

- **primer:** [Ansible — quick primer](../Ansible/notes/0000-primer-ansible.md)
- **Notes** (10): [Ansible](../Ansible/notes/ansible.cfg), [Ansible primer already exists](../Ansible/notes/2026-06-19-primer-already-exists.md), [All](../Ansible/notes/group_vars/all.yml)
  - _…and 7 more under `ansible/` — browse the folder._
- **Docs** (7): [Integrating Ansible with Network Devices](../Ansible/docs/integrating-ansible-with-network-devices.md), [Ansible upgrade playbook and pre-flight check reference](../Ansible/docs/ansible-upgrade-playbook-and-preflight-checks.md), [Ansible execution environments: building and deploying custom EE images](../Ansible/docs/ansible-execution-environments-custom-images.md)
  - _…and 4 more under `ansible/` — browse the folder._
- **Snippets** (2): [2026 08 12 Lint Ansible Playbook](../Ansible/snippets/2026-08-12-lint-ansible-playbook.py), [Nginx Playbook](../Ansible/snippets/nginx-playbook.yaml)
- **Scripts** (4): [Scan Ansible Antipatterns](../Ansible/scripts/scan-ansible-antipatterns.py), [2026 07 19 Install Ansible And Explore Modules](../Ansible/scripts/2026-07-19-install-ansible-and-explore-modules.sh), [Run First Playbook](../Ansible/scripts/run-first-playbook.sh)
  - _…and 1 more under `ansible/` — browse the folder._
- **Configs** (10): [Configure Webserver](../Ansible/configs/configure-webserver.yml), [Lab Inventory](../Ansible/configs/lab-inventory.ini), [Awx Job Template And Credential Config](../Ansible/configs/awx-job-template-and-credential-config.yaml)
  - _…and 7 more under `ansible/` — browse the folder._
- **Manifests** (10): [Ansible Playbook Migration](../Ansible/manifests/ansible-playbook-migration.yaml), [Playbook Migration](../ans/manifests/playbook-migration.yaml), [Multi Server Deployment](../Ansible/manifests/multi-server-deployment.yaml)
  - _…and 7 more under `ansible/` — browse the folder._
- **Notebooks** (2): [Comparing Execution Patterns Block Rescue Serial](../Ansible/notebooks/comparing-execution-patterns-block-rescue-serial.ipynb), [Ansible Variable Precedence](../Ansible/notebooks/ansible-variable-precedence.ipynb)
- **Dockerfiles** (1): [Ansible Control Node](../Ansible/dockerfiles/ansible-control-node.Dockerfile)
- **Templates** (68): [Ansible](../Ansible/templates/ansible-project-scaffold/ansible.cfg), [Ansible project scaffold](../Ansible/templates/ansible-project-scaffold/README.md), [All](../Ansible/templates/ansible-project-scaffold/group_vars/all.yml)
  - _…and 65 more under `ansible/` — browse the folder._

## ArgoCD  ·  27 files

- **primer:** [ArgoCD — quick primer](../ArgoCD/notes/0000-primer-argocd.md)
- **Notes** (3): [Install](../ArgoCD/notes/install.yaml), [ArgoCD quickstart — what tripped me up](../ArgoCD/notes/2026-08-11-argocd-quickstart.md), [ArgoCD — quick primer](../ArgoCD/notes/0000-primer-argocd.md)
- **Docs** (2): [Argo CD with HashiCorp Vault and External Secrets: keeping secrets out of Git, plus RBAC, notification and webhook patterns that hold up in production](../ArgoCD/docs/argocd-vault-external-secrets.md), [How I wired ArgoCD with GitHub for GitOps deployment](../ArgoCD/docs/how-i-wired-argocd-with-github-for-gitops-deployment.md)
- **Snippets** (1): [2026 09 09 Sync App And Verify Health](../ArgoCD/snippets/2026-09-09-sync-app-and-verify-health.sh)
- **Scripts** (3): [Argocd Application Helper](../ArgoCD/scripts/argocd-application-helper.py), [Build Argocd Application From Scratch](../ArgoCD/scripts/build-argocd-application-from-scratch.sh), [2026 07 23 Install Argocd And Access Ui](../ArgoCD/scripts/2026-07-23-install-argocd-and-access-ui.sh)
- **Configs** (3): [Guestbook Applicationset Multi Cluster](../ArgoCD/configs/guestbook-applicationset-multi-cluster.yaml), [2026 08 11 Guestbook Applicationset](../ArgoCD/configs/2026-08-11-guestbook-applicationset.yaml), [2026 07 23 First Application Manifest](../ArgoCD/configs/2026-07-23-first-application-manifest.yaml)
- **Manifests** (2): [Multi Cluster Fleet Applicationset](../ArgoCD/manifests/multi-cluster-fleet-applicationset.yaml), [Deployment](../ArgoCD/manifests/guestbook/deployment.yaml)
- **Templates** (13): [Multi-Cluster Argo CD GitOps Repository Template](../ArgoCD/templates/multi-cluster-gitops-repo/README.md), [Bootstrap Kind](../ArgoCD/templates/multi-cluster-gitops-repo/bootstrap-kind.sh), [Matrix Generator](../ArgoCD/templates/multi-cluster-gitops-repo/applicationset/matrix-generator.yaml)
  - _…and 10 more under `argocd/` — browse the folder._

## Azure  ·  28 files

- **primer:** [Azure CLI — quick primer](../Azure/notes/0000-primer-azure.md)
- **Notes** (4): [First Azure CLI login + resource list](../Azure/notes/2026-09-18-first-login-and-resource-list.md), [Azure quickstart — what tripped me up](../Azure/notes/2026-08-23-azure-quickstart-trip-ups.md), [Azure CLI quickstart — what tripped me up](../Azure/notes/2026-08-16-azure-cli-quickstart-trip-ups.md)
  - _…and 1 more under `azure/` — browse the folder._
- **Docs** (2): [Azure DevOps pipeline integration with Bicep deployments](../Azure/docs/azure-devops-pipeline-bicep-integration.md), [Comparing Azure CLI, Bicep, and the Python SDK for provisioning a small app stack](../Azure/docs/comparing-azure-cli-bicep-python-sdk.md)
- **Snippets** (3): [2026 09 16 Create Vnet Nsg And Linux Vm](../Azure/snippets/2026-09-16-create-vnet-nsg-and-linux-vm.sh), [2026 08 23 Create Resource Group And List Regions](../Azure/snippets/2026-08-23-create-resource-group-and-list-regions.sh), [2026 07 13 Create Resource Group And List Regions](../Azure/snippets/2026-07-13-create-resource-group-and-list-regions.sh)
- **Scripts** (5): [Resource Group Cleanup](../Azure/scripts/resource-group-cleanup.sh), [Cleanup Resource Groups](../Azure/scripts/cleanup-resource-groups.sh), [Azure Vm Scale Set Autoscaling](../Azure/scripts/azure-vm-scale-set-autoscaling.sh)
  - _…and 2 more under `azure/` — browse the folder._
- **Configs** (2): [Azure Key Vault Access Policy](../az/configs/azure-key-vault-access-policy.json), [Container Apps Microservices](../Azure/configs/container-apps-microservices.yaml)
- **Manifests** (2): [Container Apps Multi Service Deployment](../az/manifests/container-apps-multi-service-deployment.yaml), [Production Aks Cluster](../Azure/manifests/production-aks-cluster.bicep)
- **Templates** (10): [Main](../Azure/templates/aks-cluster-with-addons/main.bicep), [aks-cluster-with-addons](../Azure/templates/aks-cluster-with-addons/README.md), [Deploy](../Azure/templates/aks-cluster-with-addons/examples/deploy.sh)
  - _…and 7 more under `azure/` — browse the folder._

## Docker  ·  58 files

- **primer:** [Docker — quick primer](../Docker/notes/0000-primer-docker.md)
- **Notes** (6): [Compose](../Docker/notes/compose.yaml), [Docker Get Started tutorial — what tripped me up](../Docker/notes/2026-08-12-docker-tutorial-tripups.md), [Docker Compose quickstart notes](../Docker/notes/2026-06-07-docker-compose-quickstart.md)
  - _…and 3 more under `docker/` — browse the folder._
- **Docs** (11): [Docker production hardening runbook](../docker/docs/docker-production-hardening-runbook.md), [Docker production hardening runbook](../Docker/docs/docker-production-hardening-runbook.md), [Docker image hardening and vulnerability remediation runbook](../Docker/docs/docker-image-hardening-and-vulnerability-remediation-runbook.md)
  - _…and 8 more under `docker/` — browse the folder._
- **Snippets** (2): [2026 08 12 Build Run And Cleanup](../Docker/snippets/2026-08-12-build-run-and-cleanup.py), [Analyze Image Layers](../Docker/snippets/analyze-image-layers.py)
- **Scripts** (5): [Multi Stage Go Dockerfile](../Docker/scripts/multi-stage-go-dockerfile.sh), [Docker Health Check And Cleanup](../Docker/scripts/docker-health-check-and-cleanup.sh), [2026 06 12 Compose Multi Service](../Docker/scripts/2026-06-12-compose-multi-service.sh)
  - _…and 2 more under `docker/` — browse the folder._
- **Configs** (1): [Multi Service App](../Docker/configs/multi-service-app.yaml)
- **Manifests** (9): [App Postgres Healthchecks.Compose](../Docker/manifests/app-postgres-healthchecks.compose.yaml), [Production Docker Deployment With Ha](../docker/manifests/production-docker-deployment-with-ha.yaml), [Docker Compose Multi Stage](../docker/manifests/docker-compose-multi-stage.yaml)
  - _…and 6 more under `docker/` — browse the folder._
- **Notebooks** (3): [Comparing Docker Build Strategies](../Docker/notebooks/comparing-docker-build-strategies.ipynb), [Comparing Compose Swarm Kubernetes Local Orchestration](../Docker/notebooks/comparing-compose-swarm-kubernetes-local-orchestration.ipynb), [Comparing Docker Networking Drivers](../Docker/notebooks/comparing-docker-networking-drivers.ipynb)
- **Dockerfiles** (9): [Production Python Web Service](../Docker/dockerfiles/production-python-web-service.Dockerfile), [Simple Go Server](../Docker/dockerfiles/simple-go-server.Dockerfile), [Production Ready Go Http Server](../Docker/dockerfiles/production-ready-go-http-server.Dockerfile)
  - _…and 6 more under `docker/` — browse the folder._
- **Templates** (12): [.Env](../Docker/templates/multi-service-compose-with-healthchecks/.env.example), [Multi-Service Compose Scaffold with Health Checks](../Docker/templates/multi-service-compose-with-healthchecks/README.md), [Compose](../Docker/templates/multi-service-compose-with-healthchecks/compose.yaml)
  - _…and 9 more under `docker/` — browse the folder._

## FluxCD  ·  8 files

- **Notes** (2): [Flux quickstart, and what tripped me up](../FluxCD/notes/2026-09-30-flux-quickstart-trip-ups.md), [Exploring the Flux CLI command surface](../FluxCD/notes/2026-09-19-explore-flux-cli-command-surface.md)
- **Docs** (2): [Wiring Flux CD with GitHub for GitOps Deployment](../FluxCD/docs/how-i-wired-flux-cd-with-github-for-gitops-deployment.md), [Flux CD: README Coverage table and topics.md update](../FluxCD/docs/2026-09-20-flux-cd-readme-coverage-and-topics-update.md)
- **Scripts** (2): [Bootstrap Flux On Kind](../FluxCD/scripts/bootstrap-flux-on-kind.sh), [2026 09 19 Install Flux Cli And Run Flux Check Pre](../FluxCD/scripts/2026-09-19-install-flux-cli-and-run-flux-check-pre.sh)
- **Configs** (2): [Helmrelease Image Automation](../FluxCD/configs/helmrelease-image-automation.yaml), [2026 09 30 Minimal Gitrepository And Kustomization](../FluxCD/configs/2026-09-30-minimal-gitrepository-and-kustomization.yaml)

## GCP  ·  15 files

- **primer:** [Google Cloud SDK — quick primer](../GCP/notes/0000-primer-gcp.md)
- **Notes** (2): [Following the gcloud quickstart — what tripped me up](../GCP/notes/2026-09-20-gcloud-sdk-quickstart-trip-ups.md), [Google Cloud SDK — quick primer](../GCP/notes/0000-primer-gcp.md)
- **Docs** (1): [GCP/ coverage note — 2026-09-28](../GCP/docs/2026-09-28-gcp-readme-coverage-and-topics.md)
- **Snippets** (2): [2026 08 23 List Compute And Gcs With Gcloud](../GCP/snippets/2026-08-23-list-compute-and-gcs-with-gcloud.sh), [2026 07 16 List Compute And Gcs With Gcloud](../GCP/snippets/2026-07-16-list-compute-and-gcs-with-gcloud.sh)
- **Scripts** (6): [Cloud Run Terraform From Scratch](../gcp/scripts/cloud-run-terraform-from-scratch.py), [Build Cloud Run Service Terraform](../GCP/scripts/build-cloud-run-service-terraform.py), [2026 09 21 Launch Vm Firewall And Ssh](../GCP/scripts/2026-09-21-launch-vm-firewall-and-ssh.sh)
  - _…and 3 more under `gcp/` — browse the folder._
- **Configs** (4): [Gcloud Iam Config](../gcp/configs/gcloud-iam-config.yaml), [2026 09 21 Instance Template With Startup Script](../GCP/configs/2026-09-21-instance-template-with-startup-script.yaml), [Service Account And Iam Config](../GCP/configs/service-account-and-iam-config.yaml)
  - _…and 1 more under `gcp/` — browse the folder._

## Git  ·  85 files

- **primer:** [Git — quick primer](../Git/notes/0000-primer-git.md)
- **Notes** (6): [Git branching tutorial — what tripped me up](../Git/notes/2026-08-11-git-branching-tutorial.md), [Git notes companion README](../Git/notes/README.md), [Git branching tutorial — what I learned and what tripped me up](../Git/notes/2026-06-07-git-branching-tutorial.md)
  - _…and 3 more under `git/` — browse the folder._
- **Docs** (15): [Git — production rollback and recovery runbook](../git/docs/git-production-rollback-and-recovery-runbook.md), [Git/ scripts count note — 2026-09-25](../Git/docs/2026-09-25-git-scripts-count-correction.md), [Github](../Git/docs/scripts/github.sh)
  - _…and 12 more under `git/` — browse the folder._
- **Snippets** (1): [First Commit](../Git/snippets/first-commit.sh)
- **Scripts** (14): [Pre Receive Hook Integrity And Quota Enforcement](../git/scripts/pre-receive-hook-integrity-and-quota-enforcement.sh), [Semver Changelog Workflow](../Git/scripts/semver-changelog-workflow.sh), [Regression Test](../Git/scripts/regression-test.sh)
  - _…and 11 more under `git/` — browse the folder._
- **Notebooks** (3): [Merge Rebase Squash Comparison](../Git/notebooks/merge-rebase-squash-comparison.ipynb), [Merge Rebase Squash Comparison](../git/notebooks/merge-rebase-squash-comparison.ipynb), [Comparing Git Merge Strategies](../Git/notebooks/comparing-git-merge-strategies.ipynb)
- **Templates** (46): [](../Git/templates/git-workflow-automation/.gitignore), [Prepare Commit Msg](../Git/templates/git-workflow-automation/hooks/prepare-commit-msg), [Pre Rebase](../Git/templates/git-workflow-automation/hooks/pre-rebase)
  - _…and 43 more under `git/` — browse the folder._

## GitHub  ·  56 files

- **primer:** [GitHub — quick primer](../GitHub/notes/0000-primer-github.md)
- **Notes** (11): [Following the gh CLI quickstart — what tripped me up](../GitHub/notes/2026-09-19-gh-cli-quickstart-trip-ups.md), [GitHub primer already exists](../GitHub/notes/2026-06-19-primer-already-exists.md), [Exploring the GitHub web UI — profile, repo creation, and issues](../GitHub/notes/2026-06-15-explore-github-web-ui.md)
  - _…and 8 more under `github/` — browse the folder._
- **Docs** (7): [GitHub release automation: tags, milestones, and Releases end-to-end](../GitHub/docs/release-automation-tags-milestones-and-releases-end-to-end.md), [GitHub Apps vs OAuth Apps: choosing the right integration](../GitHub/docs/github-apps-vs-oauth-apps.md), [Protection](../GitHub/docs/protection.json)
  - _…and 4 more under `github/` — browse the folder._
- **Snippets** (3): [Open Pr And Wait For Ci](../GitHub/snippets/open-pr-and-wait-for-ci.sh), [Github Issues Api](../GitHub/snippets/github-issues-api.py), [List Repos With Python](../GitHub/snippets/list-repos-with-python.py)
- **Scripts** (7): [Dependabot Merge Automation](../GitHub/scripts/dependabot-merge-automation.py), [Provision Repo With Api](../GitHub/scripts/provision-repo-with-api.py), [2026 06 10 Auth And Explore Profile](../GitHub/scripts/2026-06-10-auth-and-explore-profile.sh)
  - _…and 4 more under `github/` — browse the folder._
- **Configs** (7): [2026 08 22 Pr Checker Workflow](../GitHub/configs/2026-08-22-pr-checker-workflow.yaml), [Stale](../GitHub/configs/dot-github-repository/stale.yml), [Labels](../GitHub/configs/dot-github-repository/labels.yaml)
  - _…and 4 more under `github/` — browse the folder._
- **Manifests** (1): [Github Environments Deployment Protection](../GitHub/manifests/github-environments-deployment-protection.yaml)
- **Notebooks** (2): [Analyzing Github Actions Usage Across Org Repos](../GitHub/notebooks/analyzing-github-actions-usage-across-org-repos.ipynb), [Comparing Api Approaches Release Automation](../GitHub/notebooks/comparing-api-approaches-release-automation.ipynb)
- **Dockerfiles** (1): [Self Hosted Runner](../GitHub/dockerfiles/self-hosted-runner.Dockerfile)
- **Templates** (17): [Compliance Checklist](../GitHub/templates/github-security-compliance/COMPLIANCE.md), [Security Policy](../GitHub/templates/github-security-compliance/SECURITY.md), [GitHub Repository Security & Compliance Template](../GitHub/templates/github-security-compliance/README.md)
  - _…and 14 more under `github/` — browse the folder._

## GitHub Actions  ·  26 files

- **primer:** [GitHub Actions — quick primer](../GitHub Actions/notes/0000-primer-github-actions.md)
- **Notes** (5): [Ci](../GitHub Actions/notes/ci.yml), [GitHub Actions primer already exists](../GitHub Actions/notes/2026-07-13-primer-already-exists.md), [Test](../GitHub Actions/notes/test.yml)
  - _…and 2 more under `github actions/` — browse the folder._
- **Docs** (7): [Choosing between artifacts, cache, and external storage for build outputs in GitHub Actions](../GitHub Actions/docs/choosing-between-artifacts-cache-external-storage.md), [GitHub Actions OIDC with AWS: a complete guide](../GitHub Actions/docs/github-actions-oidc-with-aws.md), [Composite actions vs reusable workflows: choosing the right pattern](../GitHub Actions/docs/composite-actions-vs-reusable-workflows.md)
  - _…and 4 more under `github actions/` — browse the folder._
- **Snippets** (1): [2026 08 15 Trigger Workflow Dispatch Poll Status](../GitHub Actions/snippets/2026-08-15-trigger-workflow-dispatch-poll-status.py)
- **Scripts** (4): [Manage Secrets Across Repos](../GitHub Actions/scripts/manage-secrets-across-repos.py), [Self Hosted Runner Registration Cleanup](../GitHub Actions/scripts/self-hosted-runner-registration-cleanup.sh), [2026 07 13 Install Gh Actions Extension](../GitHub Actions/scripts/2026-07-13-install-gh-actions-extension.sh)
  - _…and 1 more under `github actions/` — browse the folder._
- **Configs** (5): [Reusable Deployment Workflow Environment Gates Approval](../GitHub Actions/configs/reusable-deployment-workflow-environment-gates-approval.yaml), [2026 08 07 Matrix Node Workflow](../GitHub Actions/configs/2026-08-07-matrix-node-workflow.yaml), [2026 07 13 Hello Workflow](../GitHub Actions/configs/2026-07-13-hello-workflow.yaml)
  - _…and 2 more under `github actions/` — browse the folder._
- **Dockerfiles** (1): [Custom Runner](../GitHub Actions/dockerfiles/custom-runner.Dockerfile)
- **Templates** (3): [Deploy Caller](../GitHub Actions/templates/multi-env-deploy/deploy-caller.yml), [Multi-environment deploy template](../GitHub Actions/templates/multi-env-deploy/README.md), [Reusable Deploy](../GitHub Actions/templates/multi-env-deploy/reusable-deploy.yml)

## GitLab CI  ·  26 files

- **primer:** [GitLab CI/CD — quick primer](../GitLab CI/notes/0000-primer-gitlab-ci-cd.md)
- **Notes** (4): [GitLab CI/CD quickstart — runner setup, variables, and artifacts trip-ups](../GitLab CI/notes/2026-09-19-gitlab-ci-runner-variables-artifacts.md), [.Gitlab Ci](../GitLab CI/notes/.gitlab-ci.yml), [Following the GitLab CI/CD quickstart](../GitLab CI/notes/2026-06-24-following-gitlab-ci-quickstart.md)
  - _…and 1 more under `gitlab ci/` — browse the folder._
- **Docs** (2): [GitLab CI/CD pipeline library patterns](../GitLab CI/docs/gitlab-ci-cd-pipeline-library-patterns.md), [GitLab CI/CD with Kubernetes — end-to-end walkthrough](../GitLab CI/docs/gitlab-ci-cd-with-kubernetes.md)
- **Snippets** (1): [2026 09 20 Trigger Pipeline And Poll Jobs](../GitLab CI/snippets/2026-09-20-trigger-pipeline-and-poll-jobs.sh)
- **Scripts** (5): [Gitlab Pipeline Helper](../GitLab CI/scripts/gitlab-pipeline-helper.py), [Dynamic Child Pipeline](../GitLab CI/scripts/dynamic-child-pipeline.sh), [2026 09 21 Local Ci Pipeline Validator](../GitLab CI/scripts/2026-09-21-local-ci-pipeline-validator.sh)
  - _…and 2 more under `gitlab ci/` — browse the folder._
- **Configs** (5): [Gitlab Ci Sample App Build Scan Push](../GitLab CI/configs/gitlab-ci-sample-app-build-scan-push.yml), [Minimal Gitlab Ci Docker Build Deploy Kubernetes](../GitLab CI/configs/minimal-gitlab-ci-docker-build-deploy-kubernetes.yaml), [2026 09 22 Multi Project Pipeline With Triggers](../GitLab CI/configs/2026-09-22-multi-project-pipeline-with-triggers.yaml)
  - _…and 2 more under `gitlab ci/` — browse the folder._
- **Dockerfiles** (1): [Gitlab Runner Dind Kaniko](../GitLab CI/dockerfiles/gitlab-runner-dind-kaniko.Dockerfile)
- **Templates** (8): [.Gitlab Ci](../GitLab CI/templates/modular-pipeline-repo/.gitlab-ci.yml), [Modular GitLab CI/CD pipeline repository](../GitLab CI/templates/modular-pipeline-repo/README.md), [Lib](../GitLab CI/templates/modular-pipeline-repo/.gitlab/ci/lib.yml)
  - _…and 5 more under `gitlab ci/` — browse the folder._

## Grafana  ·  13 files

- **primer:** [Grafana — quick primer](../graf/notes/0000-primer-grafana.md)
- **Notes** (4): [Grafana quickstart — what tripped me up](../graf/notes/2026-10-13-grafana-quickstart-trip-ups.md), [2026-09-29-grafana-quickstart-trip-ups.md](../graf/notes/2026-09-29-grafana-quickstart-trip-ups.md), [Poking around the Grafana UI — data sources, panels, dashboards](../graf/notes/2026-09-25-explore-grafana-ui.md)
  - _…and 1 more under `grafana/` — browse the folder._
- **Docs** (3): [How I wired Grafana into Prometheus and Alertmanager for unified metrics and alert visibility](../graf/docs/how-i-wired-grafana-into-prometheus-and-alertmanager-for-unified-metrics-and-alert-visibility.md), [graf/ navigation dedup note — 2026-09-25](../graf/docs/2026-09-25-grafana-navigation-dedup.md), [graf/ coverage note — 2026-09-25](../graf/docs/2026-09-25-grafana-coverage-and-topics.md)
- **Scripts** (2): [Build Multi Panel Service Dashboard Via Http Api](../graf/scripts/build-multi-panel-service-dashboard-via-http-api.py), [2026 09 25 Install Grafana With Docker](../graf/scripts/2026-09-25-install-grafana-with-docker.sh)
- **Configs** (4): [Dashboards Provider](../Grafana/configs/dashboards-provider.yaml), [App Overview Dashboard](../Grafana/configs/app-overview-dashboard.json), [Prometheus Datasource](../Grafana/configs/prometheus-datasource.yaml)
  - _…and 1 more under `grafana/` — browse the folder._

## Grafana Cloud  ·  8 files

- **Notes** (2): [Grafana Cloud quickstart — what tripped me up](../grafc/notes/2026-10-13-grafana-cloud-quickstart-trip-ups.md), [My first hosted dashboard in Grafana Cloud](../grafc/notes/2026-09-30-first-hosted-dashboard.md)
- **Snippets** (1): [2026 09 30 First Dashboard Over Http](../grafc/snippets/2026-09-30-first-dashboard-over-http.js)
- **Scripts** (1): [2026 10 19 Create Stack And Send Metrics](../grafc/scripts/2026-10-19-create-stack-and-send-metrics.py)
- **Configs** (4): [Prometheus Remote Write Grafana Cloud](../Grafana Cloud/configs/prometheus-remote-write-grafana-cloud.yaml), [Grafana Cloud Datasource](../Grafana Cloud/configs/grafana-cloud-datasource.yaml), [2026 10 19 Prometheus Remote Write Grafana Cloud](../grafc/configs/2026-10-19-prometheus-remote-write-grafana-cloud.yaml)
  - _…and 1 more under `grafana cloud/` — browse the folder._

## Helm  ·  63 files

- **primer:** [Helm — quick primer](../Helm/notes/0000-primer-helm.md)
- **Notes** (3): [Values](../Helm/notes/values.yaml), [Helm quickstart — what tripped me up](../Helm/notes/2026-08-07-helm-quickstart-tripups.md), [Helm — quick primer](../Helm/notes/0000-primer-helm.md)
- **Docs** (6): [Helm chart testing strategies](../Helm/docs/helm-chart-testing-strategies.md), [Comparing Helm values management approaches: --set flags vs per-environment values files vs named templates](../Helm/docs/values-management-approaches.md), [Helm chart testing with chart-testing and `ct lint`](../Helm/docs/chart-testing-ct-lint.md)
  - _…and 3 more under `helm/` — browse the folder._
- **Snippets** (1): [2026 08 11 Nginx Helm Chart Custom Values](../Helm/snippets/2026-08-11-nginx-helm-chart-custom-values.sh)
- **Scripts** (5): [Helm Dep Validate](../Helm/scripts/helm-dep-validate.go), [Validate Chart Values Across Environments](../Helm/scripts/validate-chart-values-across-environments.sh), [Demo Web Service Chart](../Helm/scripts/demo-web-service-chart.sh)
  - _…and 2 more under `helm/` — browse the folder._
- **Configs** (5): [Multi Cluster Gitops Values](../Helm/configs/multi-cluster-gitops-values.yaml), [2026 09 02 Live Release Values](../Helm/configs/2026-09-02-live-release-values.yaml), [2026 08 30 Production Deployment Values](../Helm/configs/2026-08-30-production-deployment-values.yaml)
  - _…and 2 more under `helm/` — browse the folder._
- **Manifests** (15): [Flux Helmrelease And Helmchart](../Helm/manifests/flux-helmrelease-and-helmchart.yaml), [Values Common](../Helm/manifests/demo-chart/values-common.yaml), [Values Production](../Helm/manifests/demo-chart/values-production.yaml)
  - _…and 12 more under `helm/` — browse the folder._
- **Notebooks** (1): [Release Lifecycle Drill](../Helm/notebooks/release-lifecycle-drill.ipynb)
- **Templates** (27): [Values.Schema](../Helm/templates/helm-library-scaffold/values.schema.json), [Chart](../Helm/templates/helm-library-scaffold/Chart.yaml), [helm-library-scaffold — Helm chart library scaffold](../Helm/templates/helm-library-scaffold/README.md)
  - _…and 24 more under `helm/` — browse the folder._

## Jenkins  ·  4 files

- **primer:** [Jenkins — quick primer](../jnk/notes/0000-primer-jenkins.md)
- **Notes** (2): [Jenkins — install and run my first CLI command](../jnk/notes/2026-10-27-install-jenkins-and-run-first-cli-command.md), [Jenkins — quick primer](../jnk/notes/0000-primer-jenkins.md)
- **Scripts** (2): [Jenkinsfile](../Jenkins/scripts/Jenkinsfile), [2026 10 27 Trigger First Jenkins Job Via Cli](../jnk/scripts/2026-10-27-trigger-first-jenkins-job-via-cli.sh)

## Kubernetes  ·  104 files

- **primer:** [Kubernetes — quick primer](../Kubernetes/notes/0000-primer-kubernetes.md)
- **Notes** (10): [Kubernetes — Install kubectl and explore my first cluster (L1 notes)](../k8s/notes/2026-10-27-install-kubectl-and-explore-first-cluster.md), [Deployment](../Kubernetes/notes/deployment.yaml), [My First Pod](../Kubernetes/notes/my-first-pod.yaml)
  - _…and 7 more under `kubernetes/` — browse the folder._
- **Docs** (6): [Kubernetes Service Mesh Comparison: Istio vs Linkerd vs Consul for Enterprise Traffic Management](../k8s/docs/kubernetes-service-mesh-comparison.md), [Kubernetes Gateway API migration from Ingress](../Kubernetes/docs/gateway-api-migration-from-ingress.md), [Prometheus](../Kubernetes/docs/prometheus.yml)
  - _…and 3 more under `kubernetes/` — browse the folder._
- **Snippets** (2): [2026 09 18 First Pod And Service With Kubectl](../Kubernetes/snippets/2026-09-18-first-pod-and-service-with-kubectl.sh), [Pod Troubleshoot Shell](../Kubernetes/snippets/pod-troubleshoot-shell.sh)
- **Scripts** (5): [Inject Failure](../Kubernetes/scripts/inject-failure.sh), [Custom Resource Reconciliation Controller](../Kubernetes/scripts/custom-resource-reconciliation-controller.go), [Rollout Status And Pod Readiness](../Kubernetes/scripts/rollout-status-and-pod-readiness.sh)
  - _…and 2 more under `kubernetes/` — browse the folder._
- **Configs** (2): [Incident Runbook](../Kubernetes/configs/incident-runbook.yaml), [2026 08 12 Deployment Service Go App With Probes](../Kubernetes/configs/2026-08-12-deployment-service-go-app-with-probes.yaml)
- **Manifests** (7): [2026 10 27 Deploy My First Nginx Pod With Kubectl](../k8s/manifests/2026-10-27-deploy-my-first-nginx-pod-with-kubectl.yaml), [Cluster Api Bootstrap](../Kubernetes/manifests/cluster-api-bootstrap.yaml), [Production Deployment Hpa Pdb Networkpolicies](../Kubernetes/manifests/production-deployment-hpa-pdb-networkpolicies.yaml)
  - _…and 4 more under `kubernetes/` — browse the folder._
- **Notebooks** (2): [2026 09 07 Comparing Kubernetes Workload Types](../Kubernetes/notebooks/2026-09-07-comparing-kubernetes-workload-types.ipynb), [Comparing Kubernetes Workload Types](../Kubernetes/notebooks/comparing-kubernetes-workload-types.ipynb)
- **Templates** (70): [Kubebuilder Operator Scaffold](../Kubernetes/templates/kubebuilder-operator-scaffold/README.md), [Kustomization](../k8s/templates/kustomization.yaml), [Kubernetes Multi-Cluster Management Scaffold](../k8s/templates/README.md)
  - _…and 67 more under `kubernetes/` — browse the folder._

## OpenTelemetry  ·  12 files

- **primer:** [OpenTelemetry — quick primer](../otel/notes/0000-primer-opentelemetry.md)
- **Notes** (2): [Following the OpenTelemetry quickstart — what tripped me up](../otel/notes/2026-09-30-quickstart-trip-ups.md), [OpenTelemetry — quick primer](../otel/notes/0000-primer-opentelemetry.md)
- **Docs** (2): [Context propagation with OpenTelemetry: W3C tracecontext vs B3](../otel/docs/context-propagation-w3c-vs-b3.md), [otel/ coverage note — 2026-09-25](../otel/docs/2026-09-25-opentelemetry-readme-coverage.md)
- **Snippets** (2): [2026 09 30 Instrumented Http Server](../otel/snippets/2026-09-30-instrumented-http-server.go), [2026 09 26 First Trace Span](../otel/snippets/2026-09-26-first-trace-span.py)
- **Scripts** (3): [Demo App](../OpenTelemetry/scripts/demo-app.py), [Custom Span Processor Resource Detector](../otel/scripts/custom-span-processor-resource-detector.py), [2026 09 26 Install Collector And Run Otlp Pipeline](../otel/scripts/2026-09-26-install-collector-and-run-otlp-pipeline.sh)
- **Configs** (3): [Collector Debug](../OpenTelemetry/configs/collector-debug.yaml), [Collector Otlp Real Pipeline](../otel/configs/collector-otlp-real-pipeline.yaml), [2026 09 30 Collector Otlp Export](../otel/configs/2026-09-30-collector-otlp-export.yaml)

## OpenTofu  ·  19 files

- **primer:** [OpenTofu — quick primer](../OpenTofu/notes/0000-primer-opentofu.md)
- **Notes** (2): [Following the official OpenTofu quickstart — what tripped me up](../OpenTofu/notes/2026-08-21-opentofu-quickstart-trip-ups.md), [OpenTofu — quick primer](../OpenTofu/notes/0000-primer-opentofu.md)
- **Docs** (4): [OpenTofu Provider Development: Creating a Custom Provider](../OpenTofu/docs/opentofu-provider-development-custom-provider.md), [Wiring OpenTofu remote state to an S3 backend with workspace isolation](../OpenTofu/docs/remote-state-s3-backend-workspace-isolation.md), [Backup](../OpenTofu/docs/backup.json)
  - _…and 1 more under `opentofu/` — browse the folder._
- **Scripts** (3): [Tofu Plan Apply With Policy Checks](../OpenTofu/scripts/tofu-plan-apply-with-policy-checks.sh), [S3 Dynamodb Remote State Bootstrap](../OpenTofu/scripts/s3-dynamodb-remote-state-bootstrap.sh), [2026 07 18 Install Opentofu And Verify](../OpenTofu/scripts/2026-07-18-install-opentofu-and-verify.sh)
- **Configs** (2): [2026 08 25 Minimal Local Backend](../OpenTofu/configs/2026-08-25-minimal-local-backend.hcl), [2026 07 18 Minimal Local Config](../OpenTofu/configs/2026-07-18-minimal-local-config.tf)
- **Notebooks** (2): [Comparing Opentofu And Terraform State Management](../OpenTofu/notebooks/comparing-opentofu-and-terraform-state-management.ipynb), [Comparing Opentofu And Terraform Aws Provisioning](../OpenTofu/notebooks/comparing-opentofu-and-terraform-aws-provisioning.ipynb)
- **Templates** (6): [Main](../OpenTofu/templates/aws-reusable-module/main.tf), [Versions](../OpenTofu/templates/aws-reusable-module/versions.tf), [Variables](../OpenTofu/templates/aws-reusable-module/variables.tf)
  - _…and 3 more under `opentofu/` — browse the folder._

## Prometheus  ·  40 files

- **primer:** [Prometheus — quick primer](../Prometheus/notes/0000-primer-prometheus.md)
- **Notes** (2): [Prometheus getting started — what tripped me up](../Prometheus/notes/2026-09-05-prometheus-getting-started-trip-ups.md), [Prometheus — quick primer](../Prometheus/notes/0000-primer-prometheus.md)
- **Docs** (4): [Integrating Prometheus with related tools](../pro/docs/integrating-prometheus-with-related-tools.md), [Prometheus recording rules and alert reference](../Prometheus/docs/prometheus-recording-rules-and-alert-reference.md), [Prometheus integration with Kubernetes: service discovery, pod annotations, kube-state-metrics, and managed Prometheus differences](../Prometheus/docs/prometheus-kubernetes-integration.md)
  - _…and 1 more under `prometheus/` — browse the folder._
- **Snippets** (1): [2026 09 05 Promql Target Health Check](../Prometheus/snippets/2026-09-05-promql-target-health-check.sh)
- **Scripts** (6): [2026 10 29 Prometheus Alerting Rule Validation](../pro/scripts/2026-10-29-prometheus-alerting-rule-validation.sh), [2026 10 29 Prometheus Alerting Rule Validation](../Prometheus/scripts/2026-10-29-prometheus-alerting-rule-validation.sh), [Custom App Metrics Collector](../Prometheus/scripts/custom-app-metrics-collector.go)
  - _…and 3 more under `prometheus/` — browse the folder._
- **Configs** (5): [Prometheus Scrape Config And Remote Write Tuning](../Prometheus/configs/prometheus-scrape-config-and-remote-write-tuning.yaml), [Production Prometheus](../Prometheus/configs/production-prometheus.yml), [Recording Vs Alerting Rules](../Prometheus/configs/recording-vs-alerting-rules.yaml)
  - _…and 2 more under `prometheus/` — browse the folder._
- **Manifests** (3): [Prometheus Grafana Stack Deployment](../pro/manifests/prometheus-grafana-stack-deployment.yaml), [Production Prometheus Ha](../pro/manifests/production-prometheus-ha.yaml), [Production Prometheus Ha](../Prometheus/manifests/production-prometheus-ha.yaml)
- **Notebooks** (1): [Querying Prometheus With Promql Step Through](../Prometheus/notebooks/querying-prometheus-with-promql-step-through.ipynb)
- **Templates** (18): [Prometheus project scaffold](../Prometheus/templates/prometheus-project-scaffold/README.md), [Recording](../Prometheus/templates/prometheus-project-scaffold/rules/recording.yml), [Alerts](../Prometheus/templates/prometheus-project-scaffold/rules/alerts.yml)
  - _…and 15 more under `prometheus/` — browse the folder._

## Pulumi  ·  25 files

- **primer:** [Pulumi — quick primer](../plm/notes/0000-primer-plm.md)
- **Notes** (2): [Pulumi quickstart — what tripped me up](../plm/notes/2026-09-30-pulumi-quickstart-trip-ups.md), [Pulumi — quick primer](../plm/notes/0000-primer-plm.md)
- **Docs** (2): [How I structured a multi-stack Pulumi project: dev/staging stacks, StackReference, and cross-stack resource wiring](../plm/docs/multi-stack-project-structure.md), [Document plm/ in README Layout + Coverage table](../plm/docs/2026-09-20-plm-readme-layout-and-coverage.md)
- **Snippets** (1): [2026 09 19 Minimal Bucket With Pulumi Python](../plm/snippets/2026-09-19-minimal-bucket-with-pulumi-python.py)
- **Scripts** (4): [Provision S3 Bucket With Pulumi Ts](../plm/scripts/provision-s3-bucket-with-pulumi-ts.ts), [Network Component Vpc Subnets](../plm/scripts/network-component-vpc-subnets.py), [2026 09 30 Create S3 Bucket With Pulumi](../plm/scripts/2026-09-30-create-s3-bucket-with-pulumi.py)
  - _…and 1 more under `pulumi/` — browse the folder._
- **Configs** (3): [Pulumi Yaml And Stack Config Reference](../plm/configs/pulumi-yaml-and-stack-config-reference.yaml), [Minimal Project And Stack Config](../plm/configs/minimal-project-and-stack-config.yaml), [2026 09 30 Minimal Pulumi Project And Stack Config](../plm/configs/2026-09-30-minimal-pulumi-project-and-stack-config.yaml)
- **Templates** (13): [  Init  ](../Pulumi/templates/pulumi-python-project-scaffold/__init__.py), [Pulumi.Prod](../Pulumi/templates/pulumi-python-project-scaffold/Pulumi.prod.yaml), [Pulumi.Dev](../Pulumi/templates/pulumi-python-project-scaffold/Pulumi.dev.yaml)
  - _…and 10 more under `pulumi/` — browse the folder._

## Terraform  ·  74 files

- **primer:** [Terraform — quick primer](../Terraform/notes/0000-primer-terraform.md)
- **Notes** (6): [Installing Terraform and my first plan/apply with local_file](../Terraform/notes/2026-09-03-install-terraform-and-first-local-file.md), [Following the Terraform state management tutorial — what tripped me up](../Terraform/notes/2026-08-12-terraform-state-management-tutorial.md), [Following the Terraform providers tutorial](../Terraform/notes/2026-06-24-following-provider-tutorial.md)
  - _…and 3 more under `terraform/` — browse the folder._
- **Docs** (8): [Terraform State Locking and Remote Backend Reference](../Terraform/docs/terraform-state-locking-remote-backend-reference.md), [Terraform vs OpenTofu Migration Guide](../tf/docs/terraform-vs-opentofu-migration-guide.md), [Terraform testing strategies: tflint, terratest, and infrastructure test harnesses](../Terraform/docs/terraform-testing-strategies-tflint-terratest.md)
  - _…and 5 more under `terraform/` — browse the folder._
- **Snippets** (3): [2026 09 04 Terraform Cli Exploration](../Terraform/snippets/2026-09-04-terraform-cli-exploration.sh), [Reusable Module For Each Validation](../Terraform/snippets/reusable-module-for-each-validation.hcl), [2026 08 17 Scaffold S3 Bucket Module Remote State](../Terraform/snippets/2026-08-17-scaffold-s3-bucket-module-remote-state.sh)
- **Scripts** (4): [Validate Provider Schema](../Terraform/scripts/validate-provider-schema.go), [Generate Ansible Inventory From Terraform State](../Terraform/scripts/generate-ansible-inventory-from-terraform-state.py), [2026 06 12 Bootstrap Terraform Project](../Terraform/scripts/2026-06-12-bootstrap-terraform-project.sh)
  - _…and 1 more under `terraform/` — browse the folder._
- **Configs** (10): [Terraform Module Version Pinning And Migration Plan](../Terraform/configs/terraform-module-version-pinning-and-migration-plan.hcl), [Provider Schema Contract](../Terraform/configs/provider-schema-contract.json), [2026 09 19 Local File Random Provider](../Terraform/configs/2026-09-19-local-file-random-provider.hcl)
  - _…and 7 more under `terraform/` — browse the folder._
- **Manifests** (2): [Reusable Vpc Module](../Terraform/manifests/reusable-vpc-module.hcl), [Simple Ec2 App](../Terraform/manifests/simple-ec2-app.tf)
- **Notebooks** (2): [Comparing Terraform Vs Opentofu](../Terraform/notebooks/comparing-terraform-vs-opentofu.ipynb), [2026 07 02 Comparing For Each Vs Count](../Terraform/notebooks/2026-07-02-comparing-for-each-vs-count.ipynb)
- **Templates** (39): [.Terraform Docs](../Terraform/templates/terraform-module-registry-publishing/.terraform-docs.yml), [Terraform Module Registry Publishing Workflow](../Terraform/templates/terraform-module-registry-publishing/README.md), [Main](../tf/templates/multi-environment-terraform-project-scaffold/main.tf)
  - _…and 36 more under `terraform/` — browse the folder._

## Trivy  ·  17 files

- **primer:** [Trivy — quick primer](../Trivy/notes/0000-primer-trivy.md)
- **Notes** (5): [Trivy quickstart — what tripped me up](../Trivy/notes/2026-09-02-trivy-quickstart-follow-along.md), [Trivy quickstart — what tripped me up](../Trivy/notes/2026-08-29-trivy-quickstart-trip-ups.md), [Trivy quickstart — what tripped me up](../Trivy/notes/2026-08-14-trivy-quickstart-trip-ups.md)
  - _…and 2 more under `trivy/` — browse the folder._
- **Docs** (2): [Trivy SBOM Generation and Vulnerability Reporting](../Trivy/docs/trivy-sbom-generation-and-vulnerability-reporting.md), [Trivy scan modes — image vs fs vs repo vs sbom, with a pipeline example](../Trivy/docs/choosing-scan-modes-and-pipeline-wiring.md)
- **Snippets** (2): [2026 08 16 Scan Image Fail Critical Cves](../Trivy/snippets/2026-08-16-scan-image-fail-critical-cves.py), [2026 07 12 Trivy Python Wrapper](../Trivy/snippets/2026-07-12-trivy-python-wrapper.py)
- **Scripts** (5): [Trivy Policy As Code Opa Rego](../Trivy/scripts/trivy-policy-as-code-opa-rego.sh), [Trivy Fs Repo Scan Workflow](../Trivy/scripts/trivy-fs-repo-scan-workflow.sh), [Scan Images From File Consolidated Sarif](../Trivy/scripts/scan-images-from-file-consolidated-sarif.sh)
  - _…and 2 more under `trivy/` — browse the folder._
- **Configs** (3): [Trivy Operator Admission Control](../Trivy/configs/trivy-operator-admission-control.yaml), [2026 08 27 Trivy Config With Scan Policies](../Trivy/configs/2026-08-27-trivy-config-with-scan-policies.yaml), [2026 08 12 Trivy Config](../Trivy/configs/2026-08-12-trivy-config.yaml)

## Vault  ·  12 files

- **primer:** [HashiCorp Vault — quick primer](../vlt/notes/0000-primer-vlt.md)
- **Notes** (3): [Vault dev-mode quickstart — what tripped me up](../vlt/notes/2026-10-07-vault-quickstart-trip-ups.md), [Exploring the vault CLI — secrets, policies, and what's there](../vlt/notes/2026-09-19-explore-vault-cli-secrets-policies.md), [HashiCorp Vault — quick primer](../vlt/notes/0000-primer-vlt.md)
- **Docs** (2): [Wiring Vault Agent into a containerized app for secret injection](../vlt/docs/vault-agent-secret-injection.md), [Document vlt/ in README Layout + Coverage table and topics.md](../vlt/docs/2026-09-19-vlt-readme-layout-and-coverage.md)
- **Scripts** (4): [Dynamic Database Credentials](../vlt/scripts/dynamic-database-credentials.py), [2026 10 07 Write Read List Kv V2 Secret](../vlt/scripts/2026-10-07-write-read-list-kv-v2-secret.py), [2026 09 30 Install Vault And First Secrets Engine](../vlt/scripts/2026-09-30-install-vault-and-first-secrets-engine.sh)
  - _…and 1 more under `vault/` — browse the folder._
- **Configs** (3): [App Read Only Policy](../Vault/configs/app-read-only-policy.hcl), [Vault Approle](../vlt/configs/vault-approle.hcl), [2026 10 07 Minimal Read Only Policy Bound To Group](../vlt/configs/2026-10-07-minimal-read-only-policy-bound-to-group.hcl)
