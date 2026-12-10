# Topics

> A map of what is here. For a beginner-to-advanced reading order, see [learning-path.md](learning-path.md).

## AWS · 25 files

- **primer:** [AWS CLI — quick primer](../AWS/notes/0000-primer-aws.md)
- **Notes** (2): [AWS CLI — quick primer](../AWS/notes/0000-primer-aws.md), [AWS primer already exists](../AWS/notes/2026-07-13-primer-already-exists.md)
- **Docs** (2): [IAM cross-account roles with least privilege](../AWS/docs/iam-cross-account-roles-least-privilege.md), [IAM policy walkthrough: scoping least-privilege for a small app stack](../AWS/docs/iam-policy-least-privilege-walkthrough.md)
- **Snippets** (3): [List Ec2 And S3](../AWS/snippets/2026-08-12-list-ec2-and-s3.sh), [List And Tag Ec2 Instances](../AWS/snippets/2026-08-16-list-and-tag-ec2-instances.sh), [Create S3 Bucket And Upload Object](../AWS/snippets/2026-09-21-create-s3-bucket-and-upload-object.py)
- **Scripts** (7): most recent → [Deploy Static Website To S3](../AWS/scripts/2026-08-15-deploy-static-website-to-s3.sh), [Build Vpc Ec2 Rds Stack](../AWS/scripts/build-vpc-ec2-rds-stack.py), [Vpc With Private Endpoints](../AWS/scripts/vpc-with-private-endpoints.py)
  - _…and 4 more under [AWS/](../AWS) — browse the folder._
- **Configs** (3): [Minimal Aws Config](../AWS/configs/2026-07-12-minimal-aws-config.ini), [Minimal Aws Config](../AWS/configs/2026-07-13-minimal-aws-config.ini), [Ecs Service Deployment Blue Green](../AWS/configs/ecs-service-deployment-blue-green.yaml)
- **Notebooks** (1): [Comparing Deployment Approaches Boto3 Cloudformation Cdk](../AWS/notebooks/comparing-deployment-approaches-boto3-cloudformation-cdk.ipynb)
- **Templates** (7): most recent → [Main](../aws/templates/aws-control-tower-landing-zone/main.tf), [Outputs](../aws/templates/aws-control-tower-landing-zone/outputs.tf), [Variables](../aws/templates/aws-control-tower-landing-zone/variables.tf)
  - _…and 4 more under [AWS/](../AWS) — browse the folder._

## Ansible · 114 files

- **primer:** [Ansible — quick primer](../Ansible/notes/0000-primer-ansible.md)
- **Notes** (10): most recent → [Following the Ansible quickstart — what tripped me up](../Ansible/notes/2026-09-04-ansible-quickstart-trip-ups.md), [Ansible](../Ansible/notes/ansible.cfg), [All](../Ansible/notes/group_vars/all.yml)
  - _…and 7 more under [Ansible/](../Ansible) — browse the folder._
- **Docs** (7): most recent → [Ansible upgrade playbook and pre-flight check reference](../Ansible/docs/ansible-upgrade-playbook-and-preflight-checks.md), [Integrating Ansible with Docker for CI pipeline testing](../Ansible/docs/integrated-ansible-docker-ci-pipeline-testing.md), [Integrating Ansible with Network Devices](../Ansible/docs/integrating-ansible-with-network-devices.md)
  - _…and 4 more under [Ansible/](../Ansible) — browse the folder._
- **Snippets** (2): [Lint Ansible Playbook](../Ansible/snippets/2026-08-12-lint-ansible-playbook.py), [Nginx Playbook](../Ansible/snippets/nginx-playbook.yaml)
- **Scripts** (4): most recent → [Install And First Adhoc](../Ansible/scripts/install-and-first-adhoc.sh), [Run First Playbook](../Ansible/scripts/run-first-playbook.sh), [Scan Ansible Antipatterns](../Ansible/scripts/scan-ansible-antipatterns.py)
  - _…and 1 more under [Ansible/](../Ansible) — browse the folder._
- **Configs** (10): most recent → [Docker Python Setup](../Ansible/configs/docker-python-setup.yaml), [Lab Inventory](../Ansible/configs/lab-inventory.ini), [Nginx Webserver](../Ansible/configs/nginx-webserver.yaml)
  - _…and 7 more under [Ansible/](../Ansible) — browse the folder._
- **Manifests** (10): most recent → [Main](../Ansible/manifests/roles/webserver/handlers/main.yaml), [Main](../Ansible/manifests/roles/webserver/tasks/main.yaml), [Playbook Migration](../ans/manifests/playbook-migration.yaml)
  - _…and 7 more under [Ansible/](../Ansible) — browse the folder._
- **Notebooks** (2): [Ansible Variable Precedence](../Ansible/notebooks/ansible-variable-precedence.ipynb), [Comparing Execution Patterns Block Rescue Serial](../Ansible/notebooks/comparing-execution-patterns-block-rescue-serial.ipynb)
- **Dockerfiles** (1): [Ansible Control Node](../Ansible/dockerfiles/ansible-control-node.Dockerfile)
- **Templates** (68): most recent → [Nginx.conf](../Ansible/templates/production-ansible-project/roles/webserver/templates/nginx.conf.j2), [Site.conf](../Ansible/templates/production-ansible-project/roles/webserver/templates/site.conf.j2), [Main](../Ansible/templates/production-ansible-project/roles/webserver/vars/main.yml)
  - _…and 65 more under [Ansible/](../Ansible) — browse the folder._

## ArgoCD · 27 files

- **primer:** [ArgoCD — quick primer](../ArgoCD/notes/0000-primer-argocd.md)
- **Notes** (3): [ArgoCD — quick primer](../ArgoCD/notes/0000-primer-argocd.md), [ArgoCD quickstart — what tripped me up](../ArgoCD/notes/2026-08-11-argocd-quickstart.md), [Install](../ArgoCD/notes/install.yaml)
- **Docs** (2): [Argo CD with HashiCorp Vault and External Secrets: keeping secrets out of Git, plus RBAC, notification and webhook patterns that hold up in production](../ArgoCD/docs/argocd-vault-external-secrets.md), [How I wired ArgoCD with GitHub for GitOps deployment](../ArgoCD/docs/how-i-wired-argocd-with-github-for-gitops-deployment.md)
- **Snippets** (1): [Sync App And Verify Health](../ArgoCD/snippets/2026-09-09-sync-app-and-verify-health.sh)
- **Scripts** (3): [Install Argocd And Access Ui](../ArgoCD/scripts/2026-07-23-install-argocd-and-access-ui.sh), [Argocd Application Helper](../ArgoCD/scripts/argocd-application-helper.py), [Build Argocd Application From Scratch](../ArgoCD/scripts/build-argocd-application-from-scratch.sh)
- **Configs** (3): [First Application Manifest](../ArgoCD/configs/2026-07-23-first-application-manifest.yaml), [Guestbook Applicationset](../ArgoCD/configs/2026-08-11-guestbook-applicationset.yaml), [Guestbook Applicationset Multi Cluster](../ArgoCD/configs/guestbook-applicationset-multi-cluster.yaml)
- **Manifests** (2): [Deployment](../ArgoCD/manifests/guestbook/deployment.yaml), [Multi Cluster Fleet Applicationset](../ArgoCD/manifests/multi-cluster-fleet-applicationset.yaml)
- **Templates** (13): most recent → [Values](../ArgoCD/templates/multi-cluster-gitops-repo/overlays/prod/values.yaml), [Kustomization](../ArgoCD/templates/multi-cluster-gitops-repo/overlays/staging/kustomization.yaml), [Values](../ArgoCD/templates/multi-cluster-gitops-repo/overlays/staging/values.yaml)
  - _…and 10 more under [ArgoCD/](../ArgoCD) — browse the folder._

## Azure · 28 files

- **primer:** [Azure CLI — quick primer](../Azure/notes/0000-primer-azure.md)
- **Notes** (4): most recent → [Azure CLI quickstart — what tripped me up](../Azure/notes/2026-08-16-azure-cli-quickstart-trip-ups.md), [Azure quickstart — what tripped me up](../Azure/notes/2026-08-23-azure-quickstart-trip-ups.md), [First Azure CLI login + resource list](../Azure/notes/2026-09-18-first-login-and-resource-list.md)
  - _…and 1 more under [Azure/](../Azure) — browse the folder._
- **Docs** (2): [Azure DevOps pipeline integration with Bicep deployments](../Azure/docs/azure-devops-pipeline-bicep-integration.md), [Comparing Azure CLI, Bicep, and the Python SDK for provisioning a small app stack](../Azure/docs/comparing-azure-cli-bicep-python-sdk.md)
- **Snippets** (3): [Create Resource Group And List Regions](../Azure/snippets/2026-07-13-create-resource-group-and-list-regions.sh), [Create Resource Group And List Regions](../Azure/snippets/2026-08-23-create-resource-group-and-list-regions.sh), [Create Vnet Nsg And Linux Vm](../Azure/snippets/2026-09-16-create-vnet-nsg-and-linux-vm.sh)
- **Scripts** (5): most recent → [Azure Vm Scale Set Autoscaling](../Azure/scripts/azure-vm-scale-set-autoscaling.sh), [Cleanup Resource Groups](../Azure/scripts/cleanup-resource-groups.sh), [Resource Group Cleanup](../Azure/scripts/resource-group-cleanup.sh)
  - _…and 2 more under [Azure/](../Azure) — browse the folder._
- **Configs** (2): [Container Apps Microservices](../Azure/configs/container-apps-microservices.yaml), [Azure Key Vault Access Policy](../az/configs/azure-key-vault-access-policy.json)
- **Manifests** (2): [Production Aks Cluster](../Azure/manifests/production-aks-cluster.bicep), [Container Apps Multi Service Deployment](../az/manifests/container-apps-multi-service-deployment.yaml)
- **Templates** (10): most recent → [Network Policy](../Azure/templates/aks-cluster-with-addons/modules/addons/network-policy.bicep), [Policy](../Azure/templates/aks-cluster-with-addons/modules/addons/policy.bicep), [Aks Cluster](../Azure/templates/aks-cluster-with-addons/modules/aks-cluster.bicep)
  - _…and 7 more under [Azure/](../Azure) — browse the folder._

## Docker · 58 files

- **primer:** [Docker — quick primer](../Docker/notes/0000-primer-docker.md)
- **Notes** (6): most recent → [Docker Compose quickstart notes](../Docker/notes/2026-06-07-docker-compose-quickstart.md), [Docker Get Started tutorial — what tripped me up](../Docker/notes/2026-08-12-docker-tutorial-tripups.md), [Compose](../Docker/notes/compose.yaml)
  - _…and 3 more under [Docker/](../Docker) — browse the folder._
- **Docs** (11): most recent → [Integrating Docker with Kubernetes for production workloads](../Docker/docs/integrating-docker-with-kubernetes.md), [Package](../Docker/docs/package.json), [Docker production hardening runbook](../docker/docs/docker-production-hardening-runbook.md)
  - _…and 8 more under [Docker/](../Docker) — browse the folder._
- **Snippets** (2): [Build Run And Cleanup](../Docker/snippets/2026-08-12-build-run-and-cleanup.py), [Analyze Image Layers](../Docker/snippets/analyze-image-layers.py)
- **Scripts** (5): most recent → [Install And Run Container](../Docker/scripts/install-and-run-container.sh), [Install And Run First Container](../Docker/scripts/install-and-run-first-container.sh), [Multi Stage Go Dockerfile](../Docker/scripts/multi-stage-go-dockerfile.sh)
  - _…and 2 more under [Docker/](../Docker) — browse the folder._
- **Configs** (1): [Multi Service App](../Docker/configs/multi-service-app.yaml)
- **Manifests** (9): most recent → [Prometheus](../Docker/manifests/prometheus.yml), [Docker Compose Multi Stage](../docker/manifests/docker-compose-multi-stage.yaml), [Production Docker Deployment With Ha](../docker/manifests/production-docker-deployment-with-ha.yaml)
  - _…and 6 more under [Docker/](../Docker) — browse the folder._
- **Notebooks** (3): [Comparing Compose Swarm Kubernetes Local Orchestration](../Docker/notebooks/comparing-compose-swarm-kubernetes-local-orchestration.ipynb), [Comparing Docker Build Strategies](../Docker/notebooks/comparing-docker-build-strategies.ipynb), [Comparing Docker Networking Drivers](../Docker/notebooks/comparing-docker-networking-drivers.ipynb)
- **Dockerfiles** (9): most recent → [Production Ready Go HTTP Server](../Docker/dockerfiles/production-ready-go-http-server.Dockerfile), [Simple Go Server](../Docker/dockerfiles/simple-go-server.Dockerfile), [Tried Building First Image](../Docker/dockerfiles/tried-building-first-image.Dockerfile)
  - _…and 6 more under [Docker/](../Docker) — browse the folder._
- **Templates** (12): most recent → [Dockerfile](../Docker/templates/multi-service-compose-with-healthchecks/app/Dockerfile), [App](../Docker/templates/multi-service-compose-with-healthchecks/app/app.py), [Compose](../Docker/templates/multi-service-compose-with-healthchecks/compose.yaml)
  - _…and 9 more under [Docker/](../Docker) — browse the folder._

## Flux CD · 8 files

- **Notes** (2): [Exploring the Flux CLI command surface](../FluxCD/notes/2026-09-19-explore-flux-cli-command-surface.md), [Flux quickstart, and what tripped me up](../FluxCD/notes/2026-09-30-flux-quickstart-trip-ups.md)
- **Docs** (2): [Flux CD: README Coverage table and topics.md update](../FluxCD/docs/2026-09-20-flux-cd-readme-coverage-and-topics-update.md), [Wiring Flux CD with GitHub for GitOps Deployment](../FluxCD/docs/how-i-wired-flux-cd-with-github-for-gitops-deployment.md)
- **Scripts** (2): [Install Flux CLI And Run Flux Check Pre](../FluxCD/scripts/2026-09-19-install-flux-cli-and-run-flux-check-pre.sh), [Bootstrap Flux On Kind](../FluxCD/scripts/bootstrap-flux-on-kind.sh)
- **Configs** (2): [Minimal Gitrepository And Kustomization](../FluxCD/configs/2026-09-30-minimal-gitrepository-and-kustomization.yaml), [Helmrelease Image Automation](../FluxCD/configs/helmrelease-image-automation.yaml)

## GCP · 13 files

- **primer:** [Google Cloud SDK — quick primer](../GCP/notes/0000-primer-gcp.md)
- **Notes** (2): [Google Cloud SDK — quick primer](../GCP/notes/0000-primer-gcp.md), [Following the gcloud quickstart — what tripped me up](../GCP/notes/2026-09-20-gcloud-sdk-quickstart-trip-ups.md)
- **Docs** (1): [GCP/ coverage note — 2026-09-28](../GCP/docs/2026-09-28-gcp-readme-coverage-and-topics.md)
- **Snippets** (2): [List Compute And Gcs With Gcloud](../GCP/snippets/2026-07-16-list-compute-and-gcs-with-gcloud.sh), [List Compute And Gcs With Gcloud](../GCP/snippets/2026-08-23-list-compute-and-gcs-with-gcloud.sh)
- **Scripts** (5): most recent → [Launch Vm Firewall And SSH](../GCP/scripts/2026-09-21-launch-vm-firewall-and-ssh.sh), [Build Cloud Run Service Terraform](../GCP/scripts/build-cloud-run-service-terraform.py), [Create Gcs Bucket And Setup Iam](../GCP/scripts/create-gcs-bucket-and-setup-iam.sh)
  - _…and 2 more under [GCP/](../GCP) — browse the folder._
- **Configs** (3): [Minimal Gcloud Config And Startup Script](../GCP/configs/2026-08-14-minimal-gcloud-config-and-startup-script.yaml), [Instance Template With Startup Script](../GCP/configs/2026-09-21-instance-template-with-startup-script.yaml), [Service Account And Iam Config](../GCP/configs/service-account-and-iam-config.yaml)

## Git · 85 files

- **primer:** [Git — quick primer](../Git/notes/0000-primer-git.md)
- **Notes** (6): most recent → [Git branching tutorial — what I learned and what tripped me up](../Git/notes/2026-06-07-git-branching-tutorial.md), [Git branching tutorial — what tripped me up](../Git/notes/2026-08-11-git-branching-tutorial.md), [Git notes companion README](../Git/notes/README.md)
  - _…and 3 more under [Git/](../Git) — browse the folder._
- **Docs** (15): most recent → [Wiring Git hooks into a pre-commit workflow](../Git/docs/wiring-git-hooks-into-pre-commit-workflow.md), [Worktree workflows: parallel branches without stash juggling](../Git/docs/worktree-workflows-parallel-branches.md), [Git — production rollback and recovery runbook](../git/docs/git-production-rollback-and-recovery-runbook.md)
  - _…and 12 more under [Git/](../Git) — browse the folder._
- **Snippets** (1): [First Commit](../Git/snippets/first-commit.sh)
- **Scripts** (14): most recent → [Setup Gitattributes Filters And Merge](../Git/scripts/setup-gitattributes-filters-and-merge.sh), [Squash Wip Commits](../Git/scripts/squash-wip-commits.sh), [Pre Receive Hook Integrity And Quota Enforcement](../git/scripts/pre-receive-hook-integrity-and-quota-enforcement.sh)
  - _…and 11 more under [Git/](../Git) — browse the folder._
- **Notebooks** (3): [Comparing Git Merge Strategies](../Git/notebooks/comparing-git-merge-strategies.ipynb), [Merge Rebase Squash Comparison](../Git/notebooks/merge-rebase-squash-comparison.ipynb), [Merge Rebase Squash Comparison](../git/notebooks/merge-rebase-squash-comparison.ipynb)
- **Templates** (46): most recent → [Install Hooks](../Git/templates/git-workflow-automation/scripts/install-hooks.sh), [Semantic Version](../Git/templates/git-workflow-automation/scripts/semantic-version.sh), [Setup Workflow](../Git/templates/git-workflow-automation/scripts/setup-workflow.sh)
  - _…and 43 more under [Git/](../Git) — browse the folder._

## GitHub · 56 files

- **primer:** [GitHub — quick primer](../GitHub/notes/0000-primer-github.md)
- **Notes** (11): most recent → [Following the Hello World guide — GitHub flow from scratch](../GitHub/notes/2026-06-15-hello-world-guide-and-github-flow.md), [GitHub primer already exists](../GitHub/notes/2026-06-19-primer-already-exists.md), [Following the gh CLI quickstart — what tripped me up](../GitHub/notes/2026-09-19-gh-cli-quickstart-trip-ups.md)
  - _…and 8 more under [GitHub/](../GitHub) — browse the folder._
- **Docs** (7): most recent → [How I wired GitHub deploy keys vs fine-grained PATs for CI/CD access](../GitHub/docs/how-i-wired-deploy-keys-vs-fine-grained-pats-for-cicd.md), [Protection](../GitHub/docs/protection.json), [GitHub release automation: tags, milestones, and Releases end-to-end](../GitHub/docs/release-automation-tags-milestones-and-releases-end-to-end.md)
  - _…and 4 more under [GitHub/](../GitHub) — browse the folder._
- **Snippets** (3): [Github Issues API](../GitHub/snippets/github-issues-api.py), [List Repos With Python](../GitHub/snippets/list-repos-with-python.py), [Open Pr And Wait For Ci](../GitHub/snippets/open-pr-and-wait-for-ci.sh)
- **Scripts** (7): most recent → [Provision Repo With API](../GitHub/scripts/provision-repo-with-api.py), [Tried Auth And Profile](../GitHub/scripts/tried-auth-and-profile.sh), [Tried Commenting On First Issue](../GitHub/scripts/tried-commenting-on-first-issue.sh)
  - _…and 4 more under [GitHub/](../GitHub) — browse the folder._
- **Configs** (7): most recent → [Labels](../GitHub/configs/dot-github-repository/labels.yaml), [Stale](../GitHub/configs/dot-github-repository/stale.yml), [Issue Templates And Labels](../GitHub/configs/issue-templates-and-labels.yaml)
  - _…and 4 more under [GitHub/](../GitHub) — browse the folder._
- **Manifests** (1): [Github Environments Deployment Protection](../GitHub/manifests/github-environments-deployment-protection.yaml)
- **Notebooks** (2): [Analyzing Github Actions Usage Across Org Repos](../GitHub/notebooks/analyzing-github-actions-usage-across-org-repos.ipynb), [Comparing API Approaches Release Automation](../GitHub/notebooks/comparing-api-approaches-release-automation.ipynb)
- **Dockerfiles** (1): [Self Hosted Runner](../GitHub/dockerfiles/self-hosted-runner.Dockerfile)
- **Templates** (17): most recent → [Compliance Checklist](../GitHub/templates/github-security-compliance/COMPLIANCE.md), [GitHub Repository Security & Compliance Template](../GitHub/templates/github-security-compliance/README.md), [Security Policy](../GitHub/templates/github-security-compliance/SECURITY.md)
  - _…and 14 more under [GitHub/](../GitHub) — browse the folder._

## GitHub Actions · 26 files

- **primer:** [GitHub Actions — quick primer](../GitHub Actions/notes/0000-primer-github-actions.md)
- **Notes** (5): most recent → [GitHub Actions primer already exists](../GitHub Actions/notes/2026-07-13-primer-already-exists.md), [Ci](../GitHub Actions/notes/ci.yml), [Test](../GitHub Actions/notes/test.yml)
  - _…and 2 more under [GitHub Actions/](../GitHub Actions) — browse the folder._
- **Docs** (7): most recent → [Composite actions vs reusable workflows: choosing the right pattern](../GitHub Actions/docs/composite-actions-vs-reusable-workflows.md), [GitHub Actions OIDC with AWS: a complete guide](../GitHub Actions/docs/github-actions-oidc-with-aws.md), [Test](../GitHub Actions/docs/test.yml)
  - _…and 4 more under [GitHub Actions/](../GitHub Actions) — browse the folder._
- **Snippets** (1): [Trigger Workflow Dispatch Poll Status](../GitHub Actions/snippets/2026-08-15-trigger-workflow-dispatch-poll-status.py)
- **Scripts** (4): most recent → [Install Gh Actions Extension](../GitHub Actions/scripts/2026-07-13-install-gh-actions-extension.sh), [Manage Secrets Across Repos](../GitHub Actions/scripts/manage-secrets-across-repos.py), [Self Hosted Runner Registration Cleanup](../GitHub Actions/scripts/self-hosted-runner-registration-cleanup.sh)
  - _…and 1 more under [GitHub Actions/](../GitHub Actions) — browse the folder._
- **Configs** (5): most recent → [Hello Workflow](../GitHub Actions/configs/2026-07-13-hello-workflow.yaml), [Matrix Node Workflow](../GitHub Actions/configs/2026-08-07-matrix-node-workflow.yaml), [Reusable Deployment Workflow Environment Gates Approval](../GitHub Actions/configs/reusable-deployment-workflow-environment-gates-approval.yaml)
  - _…and 2 more under [GitHub Actions/](../GitHub Actions) — browse the folder._
- **Dockerfiles** (1): [Custom Runner](../GitHub Actions/dockerfiles/custom-runner.Dockerfile)
- **Templates** (3): [Multi-environment deploy template](../GitHub Actions/templates/multi-env-deploy/README.md), [Deploy Caller](../GitHub Actions/templates/multi-env-deploy/deploy-caller.yml), [Reusable Deploy](../GitHub Actions/templates/multi-env-deploy/reusable-deploy.yml)

## GitLab CI · 26 files

- **primer:** [GitLab CI/CD — quick primer](../GitLab CI/notes/0000-primer-gitlab-ci-cd.md)
- **Notes** (4): most recent → [GitLab CI/CD — quick primer](../GitLab CI/notes/0000-primer-gitlab-ci-cd.md), [Following the GitLab CI/CD quickstart](../GitLab CI/notes/2026-06-24-following-gitlab-ci-quickstart.md), [GitLab CI/CD quickstart — runner setup, variables, and artifacts trip-ups](../GitLab CI/notes/2026-09-19-gitlab-ci-runner-variables-artifacts.md)
  - _…and 1 more under [GitLab CI/](../GitLab CI) — browse the folder._
- **Docs** (2): [GitLab CI/CD pipeline library patterns](../GitLab CI/docs/gitlab-ci-cd-pipeline-library-patterns.md), [GitLab CI/CD with Kubernetes — end-to-end walkthrough](../GitLab CI/docs/gitlab-ci-cd-with-kubernetes.md)
- **Snippets** (1): [Trigger Pipeline And Poll Jobs](../GitLab CI/snippets/2026-09-20-trigger-pipeline-and-poll-jobs.sh)
- **Scripts** (5): most recent → [Local Ci Pipeline Validator](../GitLab CI/scripts/2026-09-21-local-ci-pipeline-validator.sh), [Dynamic Child Pipeline](../GitLab CI/scripts/dynamic-child-pipeline.sh), [Gitlab Pipeline Helper](../GitLab CI/scripts/gitlab-pipeline-helper.py)
  - _…and 2 more under [GitLab CI/](../GitLab CI) — browse the folder._
- **Configs** (5): most recent → [Multi Project Pipeline With Triggers](../GitLab CI/configs/2026-09-22-multi-project-pipeline-with-triggers.yaml), [Gitlab Ci Sample App Build Scan Push](../GitLab CI/configs/gitlab-ci-sample-app-build-scan-push.yml), [Minimal Gitlab Ci Docker Build Deploy Kubernetes](../GitLab CI/configs/minimal-gitlab-ci-docker-build-deploy-kubernetes.yaml)
  - _…and 2 more under [GitLab CI/](../GitLab CI) — browse the folder._
- **Dockerfiles** (1): [Gitlab Runner Dind Kaniko](../GitLab CI/dockerfiles/gitlab-runner-dind-kaniko.Dockerfile)
- **Templates** (8): most recent → [Test](../GitLab CI/templates/modular-pipeline-repo/.gitlab/ci/test.yml), [Modular GitLab CI/CD pipeline repository](../GitLab CI/templates/modular-pipeline-repo/README.md), [Kind Runner Bootstrap](../GitLab CI/templates/modular-pipeline-repo/scripts/kind-runner-bootstrap.sh)
  - _…and 5 more under [GitLab CI/](../GitLab CI) — browse the folder._

## Grafana · 13 files

- **primer:** [Grafana — quick primer](../graf/notes/0000-primer-grafana.md)
- **Notes** (4): most recent → [Poking around the Grafana UI — data sources, panels, dashboards](../graf/notes/2026-09-25-explore-grafana-ui.md), [2026-09-29-grafana-quickstart-trip-ups.md](../graf/notes/2026-09-29-grafana-quickstart-trip-ups.md), [Grafana quickstart — what tripped me up](../graf/notes/2026-10-13-grafana-quickstart-trip-ups.md)
  - _…and 1 more under [Grafana/](../Grafana) — browse the folder._
- **Docs** (3): [graf/ coverage note — 2026-09-25](../graf/docs/2026-09-25-grafana-coverage-and-topics.md), [graf/ navigation dedup note — 2026-09-25](../graf/docs/2026-09-25-grafana-navigation-dedup.md), [How I wired Grafana into Prometheus and Alertmanager for unified metrics and alert visibility](../graf/docs/how-i-wired-grafana-into-prometheus-and-alertmanager-for-unified-metrics-and-alert-visibility.md)
- **Scripts** (2): [Install Grafana With Docker](../graf/scripts/2026-09-25-install-grafana-with-docker.sh), [Build Multi Panel Service Dashboard Via HTTP API](../graf/scripts/build-multi-panel-service-dashboard-via-http-api.py)
- **Configs** (4): most recent → [Dashboards Provider](../Grafana/configs/dashboards-provider.yaml), [Prometheus Datasource](../Grafana/configs/prometheus-datasource.yaml), [Minimal Datasource Dashboard Provisioning](../graf/configs/2026-10-13-minimal-datasource-dashboard-provisioning.yaml)
  - _…and 1 more under [Grafana/](../Grafana) — browse the folder._

## Grafana Cloud · 8 files

- **Notes** (2): [My first hosted dashboard in Grafana Cloud](../grafc/notes/2026-09-30-first-hosted-dashboard.md), [Grafana Cloud quickstart — what tripped me up](../grafc/notes/2026-10-13-grafana-cloud-quickstart-trip-ups.md)
- **Snippets** (1): [First Dashboard Over HTTP](../grafc/snippets/2026-09-30-first-dashboard-over-http.js)
- **Scripts** (1): [Create Stack And Send Metrics](../grafc/scripts/2026-10-19-create-stack-and-send-metrics.py)
- **Configs** (4): most recent → [Prometheus Remote Write Grafana Cloud](../Grafana Cloud/configs/prometheus-remote-write-grafana-cloud.yaml), [Minimal Metrics Scrape Config](../grafc/configs/2026-09-30-minimal-metrics-scrape-config.yaml), [Prometheus Remote Write Grafana Cloud](../grafc/configs/2026-10-19-prometheus-remote-write-grafana-cloud.yaml)
  - _…and 1 more under [Grafana Cloud/](../Grafana Cloud) — browse the folder._

## HashiCorp Vault · 12 files

- **primer:** [HashiCorp Vault — quick primer](../vlt/notes/0000-primer-vlt.md)
- **Notes** (3): [HashiCorp Vault — quick primer](../vlt/notes/0000-primer-vlt.md), [Exploring the vault CLI — secrets, policies, and what's there](../vlt/notes/2026-09-19-explore-vault-cli-secrets-policies.md), [Vault dev-mode quickstart — what tripped me up](../vlt/notes/2026-10-07-vault-quickstart-trip-ups.md)
- **Docs** (2): [Document vlt/ in README Layout + Coverage table and topics.md](../vlt/docs/2026-09-19-vlt-readme-layout-and-coverage.md), [Wiring Vault Agent into a containerized app for secret injection](../vlt/docs/vault-agent-secret-injection.md)
- **Scripts** (4): most recent → [Install Vault And First Secrets Engine](../vlt/scripts/2026-09-30-install-vault-and-first-secrets-engine.sh), [Write Read List Kv V2 Secret](../vlt/scripts/2026-10-07-write-read-list-kv-v2-secret.py), [Dynamic Database Credentials](../vlt/scripts/dynamic-database-credentials.py)
  - _…and 1 more under [HashiCorp Vault/](../vlt) — browse the folder._
- **Configs** (3): [App Read Only Policy](../Vault/configs/app-read-only-policy.hcl), [Minimal Read Only Policy Bound To Group](../vlt/configs/2026-10-07-minimal-read-only-policy-bound-to-group.hcl), [Vault Approle](../vlt/configs/vault-approle.hcl)

## Helm · 63 files

- **primer:** [Helm — quick primer](../Helm/notes/0000-primer-helm.md)
- **Notes** (3): [Helm — quick primer](../Helm/notes/0000-primer-helm.md), [Helm quickstart — what tripped me up](../Helm/notes/2026-08-07-helm-quickstart-tripups.md), [Values](../Helm/notes/values.yaml)
- **Docs** (6): most recent → [Helm chart testing with chart-testing and `ct lint`](../Helm/docs/chart-testing-ct-lint.md), [Helm chart testing strategies](../Helm/docs/helm-chart-testing-strategies.md), [Comparing Helm values management approaches: --set flags vs per-environment values files vs named templates](../Helm/docs/values-management-approaches.md)
  - _…and 3 more under [Helm/](../Helm) — browse the folder._
- **Snippets** (1): [Nginx Helm Chart Custom Values](../Helm/snippets/2026-08-11-nginx-helm-chart-custom-values.sh)
- **Scripts** (5): most recent → [Dummy Test](../Helm/scripts/dummy-test.sh), [Helm Dep Validate](../Helm/scripts/helm-dep-validate.go), [Validate Chart Values Across Environments](../Helm/scripts/validate-chart-values-across-environments.sh)
  - _…and 2 more under [Helm/](../Helm) — browse the folder._
- **Configs** (5): most recent → [Production Deployment Values](../Helm/configs/2026-08-30-production-deployment-values.yaml), [Live Release Values](../Helm/configs/2026-09-02-live-release-values.yaml), [Multi Cluster Gitops Values](../Helm/configs/multi-cluster-gitops-values.yaml)
  - _…and 2 more under [Helm/](../Helm) — browse the folder._
- **Manifests** (15): most recent → [Deployment](../Helm/manifests/redis-chart/templates/deployment.yaml), [Service](../Helm/manifests/redis-chart/templates/service.yaml), [Values](../Helm/manifests/redis-chart/values.yaml)
  - _…and 12 more under [Helm/](../Helm) — browse the folder._
- **Notebooks** (1): [Release Lifecycle Drill](../Helm/notebooks/release-lifecycle-drill.ipynb)
- **Templates** (27): most recent → [Test Connection](../Helm/templates/microservice-chart/templates/tests/test-connection.yaml), [Values.schema](../Helm/templates/microservice-chart/values.schema.json), [Values](../Helm/templates/microservice-chart/values.yaml)
  - _…and 24 more under [Helm/](../Helm) — browse the folder._

## Jenkins · 4 files

- **primer:** [Jenkins — quick primer](../jnk/notes/0000-primer-jenkins.md)
- **Notes** (2): [Jenkins — quick primer](../jnk/notes/0000-primer-jenkins.md), [Jenkins — install and run my first CLI command](../jnk/notes/2026-10-27-install-jenkins-and-run-first-cli-command.md)
- **Scripts** (2): [Jenkinsfile](../Jenkins/scripts/Jenkinsfile), [Trigger First Jenkins Job Via CLI](../jnk/scripts/2026-10-27-trigger-first-jenkins-job-via-cli.sh)

## Kubernetes · 104 files

- **primer:** [Kubernetes — quick primer](../Kubernetes/notes/0000-primer-kubernetes.md)
- **Notes** (10): most recent → [Deployment](../Kubernetes/notes/deployment.yaml), [My First Pod](../Kubernetes/notes/my-first-pod.yaml), [Kubernetes — Install kubectl and explore my first cluster (L1 notes)](../k8s/notes/2026-10-27-install-kubectl-and-explore-first-cluster.md)
  - _…and 7 more under [Kubernetes/](../Kubernetes) — browse the folder._
- **Docs** (6): most recent → [Integrating Kubernetes with Prometheus for production monitoring](../Kubernetes/docs/integrating-kubernetes-with-prometheus.md), [Prometheus](../Kubernetes/docs/prometheus.yml), [Kubernetes Service Mesh Comparison: Istio vs Linkerd vs Consul for Enterprise Traffic Management](../k8s/docs/kubernetes-service-mesh-comparison.md)
  - _…and 3 more under [Kubernetes/](../Kubernetes) — browse the folder._
- **Snippets** (2): [First Pod And Service With Kubectl](../Kubernetes/snippets/2026-09-18-first-pod-and-service-with-kubectl.sh), [Pod Troubleshoot Shell](../Kubernetes/snippets/pod-troubleshoot-shell.sh)
- **Scripts** (5): most recent → [Install Kind And First Cluster](../Kubernetes/scripts/install-kind-and-first-cluster.sh), [Pod Lifecycle](../Kubernetes/scripts/pod-lifecycle.sh), [Rollout Status And Pod Readiness](../Kubernetes/scripts/rollout-status-and-pod-readiness.sh)
  - _…and 2 more under [Kubernetes/](../Kubernetes) — browse the folder._
- **Configs** (2): [Deployment Service Go App With Probes](../Kubernetes/configs/2026-08-12-deployment-service-go-app-with-probes.yaml), [Incident Runbook](../Kubernetes/configs/incident-runbook.yaml)
- **Manifests** (7): most recent → [Production Deployment Hpa Pdb Networkpolicies](../Kubernetes/manifests/production-deployment-hpa-pdb-networkpolicies.yaml), [Stateless App](../Kubernetes/manifests/stateless-app.yaml), [Deploy My First Nginx Pod With Kubectl](../k8s/manifests/2026-10-27-deploy-my-first-nginx-pod-with-kubectl.yaml)
  - _…and 4 more under [Kubernetes/](../Kubernetes) — browse the folder._
- **Notebooks** (2): [Comparing Kubernetes Workload Types](../Kubernetes/notebooks/2026-09-07-comparing-kubernetes-workload-types.ipynb), [Comparing Kubernetes Workload Types](../Kubernetes/notebooks/comparing-kubernetes-workload-types.ipynb)
- **Templates** (70): most recent → [Logging Loki](../k8s/templates/workload-clusters/cluster-resource-sets/logging-loki.yaml), [Monitoring Prometheus](../k8s/templates/workload-clusters/cluster-resource-sets/monitoring-prometheus.yaml), [Security Falco Kyverno](../k8s/templates/workload-clusters/cluster-resource-sets/security-falco-kyverno.yaml)
  - _…and 67 more under [Kubernetes/](../Kubernetes) — browse the folder._

## OpenTelemetry · 12 files

- **primer:** [OpenTelemetry — quick primer](../otel/notes/0000-primer-opentelemetry.md)
- **Notes** (2): [OpenTelemetry — quick primer](../otel/notes/0000-primer-opentelemetry.md), [Following the OpenTelemetry quickstart — what tripped me up](../otel/notes/2026-09-30-quickstart-trip-ups.md)
- **Docs** (2): [otel/ coverage note — 2026-09-25](../otel/docs/2026-09-25-opentelemetry-readme-coverage.md), [Context propagation with OpenTelemetry: W3C tracecontext vs B3](../otel/docs/context-propagation-w3c-vs-b3.md)
- **Snippets** (2): [First Trace Span](../otel/snippets/2026-09-26-first-trace-span.py), [Instrumented HTTP Server](../otel/snippets/2026-09-30-instrumented-http-server.go)
- **Scripts** (3): [Demo App](../OpenTelemetry/scripts/demo-app.py), [Install Collector And Run Otlp Pipeline](../otel/scripts/2026-09-26-install-collector-and-run-otlp-pipeline.sh), [Custom Span Processor Resource Detector](../otel/scripts/custom-span-processor-resource-detector.py)
- **Configs** (3): [Collector Debug](../OpenTelemetry/configs/collector-debug.yaml), [Collector Otlp Export](../otel/configs/2026-09-30-collector-otlp-export.yaml), [Collector Otlp Real Pipeline](../otel/configs/collector-otlp-real-pipeline.yaml)

## OpenTofu · 19 files

- **primer:** [OpenTofu — quick primer](../OpenTofu/notes/0000-primer-opentofu.md)
- **Notes** (2): [OpenTofu — quick primer](../OpenTofu/notes/0000-primer-opentofu.md), [Following the official OpenTofu quickstart — what tripped me up](../OpenTofu/notes/2026-08-21-opentofu-quickstart-trip-ups.md)
- **Docs** (4): most recent → [Backup](../OpenTofu/docs/backup.json), [OpenTofu Provider Development: Creating a Custom Provider](../OpenTofu/docs/opentofu-provider-development-custom-provider.md), [Wiring OpenTofu remote state to an S3 backend with workspace isolation](../OpenTofu/docs/remote-state-s3-backend-workspace-isolation.md)
  - _…and 1 more under [OpenTofu/](../OpenTofu) — browse the folder._
- **Scripts** (3): [Install Opentofu And Verify](../OpenTofu/scripts/2026-07-18-install-opentofu-and-verify.sh), [S3 Dynamodb Remote State Bootstrap](../OpenTofu/scripts/s3-dynamodb-remote-state-bootstrap.sh), [Tofu Plan Apply With Policy Checks](../OpenTofu/scripts/tofu-plan-apply-with-policy-checks.sh)
- **Configs** (2): [Minimal Local Config](../OpenTofu/configs/2026-07-18-minimal-local-config.tf), [Minimal Local Backend](../OpenTofu/configs/2026-08-25-minimal-local-backend.hcl)
- **Notebooks** (2): [Comparing Opentofu And Terraform Aws Provisioning](../OpenTofu/notebooks/comparing-opentofu-and-terraform-aws-provisioning.ipynb), [Comparing Opentofu And Terraform State Management](../OpenTofu/notebooks/comparing-opentofu-and-terraform-state-management.ipynb)
- **Templates** (6): most recent → [Outputs](../OpenTofu/templates/aws-reusable-module/outputs.tf), [Variables](../OpenTofu/templates/aws-reusable-module/variables.tf), [Versions](../OpenTofu/templates/aws-reusable-module/versions.tf)
  - _…and 3 more under [OpenTofu/](../OpenTofu) — browse the folder._

## Prometheus · 40 files

- **primer:** [Prometheus — quick primer](../Prometheus/notes/0000-primer-prometheus.md)
- **Notes** (2): [Prometheus — quick primer](../Prometheus/notes/0000-primer-prometheus.md), [Prometheus getting started — what tripped me up](../Prometheus/notes/2026-09-05-prometheus-getting-started-trip-ups.md)
- **Docs** (4): most recent → [Prometheus integration with Kubernetes: service discovery, pod annotations, kube-state-metrics, and managed Prometheus differences](../Prometheus/docs/prometheus-kubernetes-integration.md), [Prometheus recording rules and alert reference](../Prometheus/docs/prometheus-recording-rules-and-alert-reference.md), [Integrating Prometheus with related tools](../pro/docs/integrating-prometheus-with-related-tools.md)
  - _…and 1 more under [Prometheus/](../Prometheus) — browse the folder._
- **Snippets** (1): [Promql Target Health Check](../Prometheus/snippets/2026-09-05-promql-target-health-check.sh)
- **Scripts** (6): most recent → [Custom App Metrics Collector](../Prometheus/scripts/custom-app-metrics-collector.go), [Custom Metrics Service](../Prometheus/scripts/custom-metrics-service.py), [Prometheus Alerting Rule Validation](../pro/scripts/2026-10-29-prometheus-alerting-rule-validation.sh)
  - _…and 3 more under [Prometheus/](../Prometheus) — browse the folder._
- **Configs** (5): most recent → [Production Prometheus](../Prometheus/configs/production-prometheus.yml), [Prometheus Scrape Config And Remote Write Tuning](../Prometheus/configs/prometheus-scrape-config-and-remote-write-tuning.yaml), [Recording Vs Alerting Rules](../Prometheus/configs/recording-vs-alerting-rules.yaml)
  - _…and 2 more under [Prometheus/](../Prometheus) — browse the folder._
- **Manifests** (3): [Production Prometheus Ha](../Prometheus/manifests/production-prometheus-ha.yaml), [Production Prometheus Ha](../pro/manifests/production-prometheus-ha.yaml), [Prometheus Grafana Stack Deployment](../pro/manifests/prometheus-grafana-stack-deployment.yaml)
- **Notebooks** (1): [Querying Prometheus With Promql Step Through](../Prometheus/notebooks/querying-prometheus-with-promql-step-through.ipynb)
- **Templates** (18): most recent → [Recording](../Prometheus/templates/prometheus-project-scaffold/rules/recording.yml), [Validate Config](../Prometheus/templates/prometheus-project-scaffold/scripts/validate-config.sh), [Validate Rules](../Prometheus/templates/prometheus-project-scaffold/scripts/validate-rules.sh)
  - _…and 15 more under [Prometheus/](../Prometheus) — browse the folder._

## Pulumi · 25 files

- **primer:** [Pulumi — quick primer](../plm/notes/0000-primer-plm.md)
- **Notes** (2): [Pulumi — quick primer](../plm/notes/0000-primer-plm.md), [Pulumi quickstart — what tripped me up](../plm/notes/2026-09-30-pulumi-quickstart-trip-ups.md)
- **Docs** (2): [Document plm/ in README Layout + Coverage table](../plm/docs/2026-09-20-plm-readme-layout-and-coverage.md), [How I structured a multi-stack Pulumi project: dev/staging stacks, StackReference, and cross-stack resource wiring](../plm/docs/multi-stack-project-structure.md)
- **Snippets** (1): [Minimal Bucket With Pulumi Python](../plm/snippets/2026-09-19-minimal-bucket-with-pulumi-python.py)
- **Scripts** (4): most recent → [Create S3 Bucket With Pulumi](../plm/scripts/2026-09-30-create-s3-bucket-with-pulumi.py), [Network Component Vpc Subnets](../plm/scripts/network-component-vpc-subnets.py), [Provision S3 Bucket With Pulumi Ts](../plm/scripts/provision-s3-bucket-with-pulumi-ts.ts)
  - _…and 1 more under [Pulumi/](../Pulumi) — browse the folder._
- **Configs** (3): [Minimal Pulumi Project And Stack Config](../plm/configs/2026-09-30-minimal-pulumi-project-and-stack-config.yaml), [Minimal Project And Stack Config](../plm/configs/minimal-project-and-stack-config.yaml), [Pulumi Yaml And Stack Config Reference](../plm/configs/pulumi-yaml-and-stack-config-reference.yaml)
- **Templates** (13): most recent → [Index](../plm/templates/pulumi-typescript-project-scaffold/index.ts), [Package](../plm/templates/pulumi-typescript-project-scaffold/package.json), [Tsconfig](../plm/templates/pulumi-typescript-project-scaffold/tsconfig.json)
  - _…and 10 more under [Pulumi/](../Pulumi) — browse the folder._

## Terraform · 74 files

- **primer:** [Terraform — quick primer](../Terraform/notes/0000-primer-terraform.md)
- **Notes** (6): most recent → [Following the Terraform providers tutorial](../Terraform/notes/2026-06-24-following-provider-tutorial.md), [Following the Terraform state management tutorial — what tripped me up](../Terraform/notes/2026-08-12-terraform-state-management-tutorial.md), [Installing Terraform and my first plan/apply with local_file](../Terraform/notes/2026-09-03-install-terraform-and-first-local-file.md)
  - _…and 3 more under [Terraform/](../Terraform) — browse the folder._
- **Docs** (8): most recent → [Terraform testing strategies: tflint, terratest, and infrastructure test harnesses](../Terraform/docs/terraform-testing-strategies-tflint-terratest.md), [How I wired Terraform output values into a dependent module](../Terraform/docs/wiring-terraform-outputs-into-dependent-modules.md), [Terraform vs OpenTofu Migration Guide](../tf/docs/terraform-vs-opentofu-migration-guide.md)
  - _…and 5 more under [Terraform/](../Terraform) — browse the folder._
- **Snippets** (3): [Scaffold S3 Bucket Module Remote State](../Terraform/snippets/2026-08-17-scaffold-s3-bucket-module-remote-state.sh), [Terraform CLI Exploration](../Terraform/snippets/2026-09-04-terraform-cli-exploration.sh), [Reusable Module For Each Validation](../Terraform/snippets/reusable-module-for-each-validation.hcl)
- **Scripts** (4): most recent → [Generate Ansible Inventory From Terraform State](../Terraform/scripts/generate-ansible-inventory-from-terraform-state.py), [Install And Init](../Terraform/scripts/install-and-init.sh), [Validate Provider Schema](../Terraform/scripts/validate-provider-schema.go)
  - _…and 1 more under [Terraform/](../Terraform) — browse the folder._
- **Configs** (10): most recent → [Outputs](../Terraform/configs/reusable-s3-module/outputs.tf), [Variables](../Terraform/configs/reusable-s3-module/variables.tf), [Terraform Module Version Pinning And Migration Plan](../Terraform/configs/terraform-module-version-pinning-and-migration-plan.hcl)
  - _…and 7 more under [Terraform/](../Terraform) — browse the folder._
- **Manifests** (2): [Reusable Vpc Module](../Terraform/manifests/reusable-vpc-module.hcl), [Simple Ec2 App](../Terraform/manifests/simple-ec2-app.tf)
- **Notebooks** (2): [Comparing For Each Vs Count](../Terraform/notebooks/2026-07-02-comparing-for-each-vs-count.ipynb), [Comparing Terraform Vs Opentofu](../Terraform/notebooks/comparing-terraform-vs-opentofu.ipynb)
- **Templates** (39): most recent → [Destroy](../tf/templates/multi-environment-terraform-project-scaffold/scripts/destroy.sh), [Variables](../tf/templates/multi-environment-terraform-project-scaffold/variables.tf), [Versions](../tf/templates/multi-environment-terraform-project-scaffold/versions.tf)
  - _…and 36 more under [Terraform/](../Terraform) — browse the folder._

## Trivy · 17 files

- **primer:** [Trivy — quick primer](../Trivy/notes/0000-primer-trivy.md)
- **Notes** (5): most recent → [Trivy quickstart — what tripped me up](../Trivy/notes/2026-08-14-trivy-quickstart-trip-ups.md), [Trivy quickstart — what tripped me up](../Trivy/notes/2026-08-29-trivy-quickstart-trip-ups.md), [Trivy quickstart — what tripped me up](../Trivy/notes/2026-09-02-trivy-quickstart-follow-along.md)
  - _…and 2 more under [Trivy/](../Trivy) — browse the folder._
- **Docs** (2): [Trivy scan modes — image vs fs vs repo vs sbom, with a pipeline example](../Trivy/docs/choosing-scan-modes-and-pipeline-wiring.md), [Trivy SBOM Generation and Vulnerability Reporting](../Trivy/docs/trivy-sbom-generation-and-vulnerability-reporting.md)
- **Snippets** (2): [Trivy Python Wrapper](../Trivy/snippets/2026-07-12-trivy-python-wrapper.py), [Scan Image Fail Critical Cves](../Trivy/snippets/2026-08-16-scan-image-fail-critical-cves.py)
- **Scripts** (5): most recent → [Scan Images From File Consolidated Sarif](../Trivy/scripts/scan-images-from-file-consolidated-sarif.sh), [Trivy Fs Repo Scan Workflow](../Trivy/scripts/trivy-fs-repo-scan-workflow.sh), [Trivy Policy As Code Opa Rego](../Trivy/scripts/trivy-policy-as-code-opa-rego.sh)
  - _…and 2 more under [Trivy/](../Trivy) — browse the folder._
- **Configs** (3): [Trivy Config](../Trivy/configs/2026-08-12-trivy-config.yaml), [Trivy Config With Scan Policies](../Trivy/configs/2026-08-27-trivy-config-with-scan-policies.yaml), [Trivy Operator Admission Control](../Trivy/configs/trivy-operator-admission-control.yaml)

