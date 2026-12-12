# Topics

> A map of what is here. For a beginner-to-advanced reading order, see [learning-path.md](learning-path.md).

## AWS · 25 files

- **primer:** [AWS CLI](../AWS/notes/0000-primer-aws.md)
- **notes** (2): [AWS primer already exists](../AWS/notes/2026-07-13-primer-already-exists.md), [AWS CLI](../AWS/notes/0000-primer-aws.md)
- **docs** (2): [IAM policy walkthrough: scoping least-privilege for a small app stack](../AWS/docs/iam-policy-least-privilege-walkthrough.md), [IAM cross-account roles with least privilege](../AWS/docs/iam-cross-account-roles-least-privilege.md)
- **snippets** (3): [Create S3 Bucket And Upload Object](../AWS/snippets/2026-09-21-create-s3-bucket-and-upload-object.py), [List And Tag EC2 Instances](../AWS/snippets/2026-08-16-list-and-tag-ec2-instances.sh), [List EC2 And S3](../AWS/snippets/2026-08-12-list-ec2-and-s3.sh)
- **scripts** (7): most recent → [VPC With Private Endpoints](../AWS/scripts/vpc-with-private-endpoints.py), [Build VPC EC2 RDS Stack](../AWS/scripts/build-vpc-ec2-rds-stack.py), [Deploy Static Website To S3](../AWS/scripts/2026-08-15-deploy-static-website-to-s3.sh)
  - _…and 4 more under [AWS/](../AWS/) — browse the folder._
- **configs** (3): [ECS Service Deployment Blue Green](../AWS/configs/ecs-service-deployment-blue-green.yaml), [Minimal AWS Config](../AWS/configs/2026-07-13-minimal-aws-config.ini), [Minimal AWS Config](../AWS/configs/2026-07-12-minimal-aws-config.ini)
- **notebooks** (1): [Comparing Deployment Approaches Boto3 Cloudformation Cdk](../AWS/notebooks/comparing-deployment-approaches-boto3-cloudformation-cdk.ipynb)
- **templates** (7): most recent → [Template](../AWS/templates/cloudformation-multi-account-stack-set/template.yaml), [Deploy](../AWS/templates/cloudformation-multi-account-stack-set/examples/deploy.sh), [cloudformation-multi-account-stack-set](../AWS/templates/cloudformation-multi-account-stack-set/README.md)
  - _…and 4 more under [AWS/](../AWS/) — browse the folder._

## Ansible · 114 files

- **primer:** [Ansible](../Ansible/notes/0000-primer-ansible.md)
- **notes** (10): most recent → [All](../Ansible/notes/group_vars/all.yml), [Ansible](../Ansible/notes/ansible.cfg), [Following the Ansible quickstart — what tripped me up](../Ansible/notes/2026-09-04-ansible-quickstart-trip-ups.md)
  - _…and 7 more under [Ansible/](../Ansible/) — browse the folder._
- **docs** (7): most recent → [Integrating Ansible with Network Devices](../Ansible/docs/integrating-ansible-with-network-devices.md), [Integrating Ansible with Docker for CI pipeline testing](../Ansible/docs/integrated-ansible-docker-ci-pipeline-testing.md), [Ansible upgrade playbook and pre-flight check reference](../Ansible/docs/ansible-upgrade-playbook-and-preflight-checks.md)
  - _…and 4 more under [Ansible/](../Ansible/) — browse the folder._
- **snippets** (2): [Nginx Playbook](../Ansible/snippets/nginx-playbook.yaml), [Lint Ansible Playbook](../Ansible/snippets/2026-08-12-lint-ansible-playbook.py)
- **scripts** (4): most recent → [Scan Ansible Antipatterns](../Ansible/scripts/scan-ansible-antipatterns.py), [Run First Playbook](../Ansible/scripts/run-first-playbook.sh), [Install And First Adhoc](../Ansible/scripts/install-and-first-adhoc.sh)
  - _…and 1 more under [Ansible/](../Ansible/) — browse the folder._
- **configs** (10): most recent → [Nginx Webserver](../Ansible/configs/nginx-webserver.yaml), [Lab Inventory](../Ansible/configs/lab-inventory.ini), [Docker Python Setup](../Ansible/configs/docker-python-setup.yaml)
  - _…and 7 more under [Ansible/](../Ansible/) — browse the folder._
- **manifests** (10): most recent → [Main](../Ansible/manifests/roles/webserver/tasks/main.yaml), [Main](../Ansible/manifests/roles/webserver/handlers/main.yaml), [Main](../Ansible/manifests/roles/loadbalancer/tasks/main.yaml)
  - _…and 7 more under [Ansible/](../Ansible/) — browse the folder._
- **notebooks** (2): [Comparing Execution Patterns Block Rescue Serial](../Ansible/notebooks/comparing-execution-patterns-block-rescue-serial.ipynb), [Ansible Variable Precedence](../Ansible/notebooks/ansible-variable-precedence.ipynb)
- **dockerfiles** (1): [Ansible Control Node](../Ansible/dockerfiles/ansible-control-node.Dockerfile)
- **templates** (68): most recent → [Main](../Ansible/templates/production-ansible-project/roles/webserver/vars/main.yml), [Site.conf](../Ansible/templates/production-ansible-project/roles/webserver/templates/site.conf.j2), [Nginx.conf](../Ansible/templates/production-ansible-project/roles/webserver/templates/nginx.conf.j2)
  - _…and 65 more under [Ansible/](../Ansible/) — browse the folder._

## ArgoCD · 27 files

- **primer:** [ArgoCD](../ArgoCD/notes/0000-primer-argocd.md)
- **notes** (3): [Install](../ArgoCD/notes/install.yaml), [ArgoCD quickstart — what tripped me up](../ArgoCD/notes/2026-08-11-argocd-quickstart.md), [ArgoCD](../ArgoCD/notes/0000-primer-argocd.md)
- **docs** (2): [How I wired ArgoCD with GitHub for GitOps deployment](../ArgoCD/docs/how-i-wired-argocd-with-github-for-gitops-deployment.md), [Argo CD with HashiCorp Vault and External Secrets: keeping secrets out of Git, plus RBAC, notification and webhook patterns that hold up in production](../ArgoCD/docs/argocd-vault-external-secrets.md)
- **snippets** (1): [Sync App And Verify Health](../ArgoCD/snippets/2026-09-09-sync-app-and-verify-health.sh)
- **scripts** (3): [Build Argocd Application From Scratch](../ArgoCD/scripts/build-argocd-application-from-scratch.sh), [Argocd Application Helper](../ArgoCD/scripts/argocd-application-helper.py), [Install Argocd And Access UI](../ArgoCD/scripts/2026-07-23-install-argocd-and-access-ui.sh)
- **configs** (3): [Guestbook Applicationset Multi Cluster](../ArgoCD/configs/guestbook-applicationset-multi-cluster.yaml), [Guestbook Applicationset](../ArgoCD/configs/2026-08-11-guestbook-applicationset.yaml), [First Application Manifest](../ArgoCD/configs/2026-07-23-first-application-manifest.yaml)
- **manifests** (2): [Multi Cluster Fleet Applicationset](../ArgoCD/manifests/multi-cluster-fleet-applicationset.yaml), [Deployment](../ArgoCD/manifests/guestbook/deployment.yaml)
- **templates** (13): most recent → [Values](../ArgoCD/templates/multi-cluster-gitops-repo/overlays/staging/values.yaml), [Kustomization](../ArgoCD/templates/multi-cluster-gitops-repo/overlays/staging/kustomization.yaml), [Values](../ArgoCD/templates/multi-cluster-gitops-repo/overlays/prod/values.yaml)
  - _…and 10 more under [ArgoCD/](../ArgoCD/) — browse the folder._

## Azure · 28 files

- **primer:** [Azure CLI](../Azure/notes/0000-primer-azure.md)
- **notes** (4): most recent → [First Azure CLI login + resource list](../Azure/notes/2026-09-18-first-login-and-resource-list.md), [Azure quickstart — what tripped me up](../Azure/notes/2026-08-23-azure-quickstart-trip-ups.md), [Azure CLI quickstart — what tripped me up](../Azure/notes/2026-08-16-azure-cli-quickstart-trip-ups.md)
  - _…and 1 more under [Azure/](../Azure/) — browse the folder._
- **docs** (2): [Comparing Azure CLI, Bicep, and the Python SDK for provisioning a small app stack](../Azure/docs/comparing-azure-cli-bicep-python-sdk.md), [Azure DevOps pipeline integration with Bicep deployments](../Azure/docs/azure-devops-pipeline-bicep-integration.md)
- **snippets** (3): [Create Vnet NSG And Linux VM](../Azure/snippets/2026-09-16-create-vnet-nsg-and-linux-vm.sh), [Create Resource Group And List Regions](../Azure/snippets/2026-08-23-create-resource-group-and-list-regions.sh), [Create Resource Group And List Regions](../Azure/snippets/2026-07-13-create-resource-group-and-list-regions.sh)
- **scripts** (5): most recent → [Resource Group Cleanup](../Azure/scripts/resource-group-cleanup.sh), [Cleanup Resource Groups](../Azure/scripts/cleanup-resource-groups.sh), [Azure VM Scale Set Autoscaling](../Azure/scripts/azure-vm-scale-set-autoscaling.sh)
  - _…and 2 more under [Azure/](../Azure/) — browse the folder._
- **configs** (2): [Container Apps Microservices](../Azure/configs/container-apps-microservices.yaml), [Azure Key Vault Access Policy](../az/configs/azure-key-vault-access-policy.json)
- **manifests** (2): [Production AKS Cluster](../Azure/manifests/production-aks-cluster.bicep), [Container Apps Multi Service Deployment](../az/manifests/container-apps-multi-service-deployment.yaml)
- **templates** (10): most recent → [AKS Cluster](../Azure/templates/aks-cluster-with-addons/modules/aks-cluster.bicep), [Policy](../Azure/templates/aks-cluster-with-addons/modules/addons/policy.bicep), [Network Policy](../Azure/templates/aks-cluster-with-addons/modules/addons/network-policy.bicep)
  - _…and 7 more under [Azure/](../Azure/) — browse the folder._

## Docker · 58 files

- **primer:** [Docker](../Docker/notes/0000-primer-docker.md)
- **notes** (6): most recent → [Compose](../Docker/notes/compose.yaml), [Docker Get Started tutorial — what tripped me up](../Docker/notes/2026-08-12-docker-tutorial-tripups.md), [Docker Compose quickstart notes](../Docker/notes/2026-06-07-docker-compose-quickstart.md)
  - _…and 3 more under [Docker/](../Docker/) — browse the folder._
- **docs** (11): most recent → [Package](../Docker/docs/package.json), [Integrating Docker with Kubernetes for production workloads](../Docker/docs/integrating-docker-with-kubernetes.md), [docker run vs docker compose up — when to use which](../Docker/docs/docker-run-vs-compose.md)
  - _…and 8 more under [Docker/](../Docker/) — browse the folder._
- **snippets** (2): [Analyze Image Layers](../Docker/snippets/analyze-image-layers.py), [Build Run And Cleanup](../Docker/snippets/2026-08-12-build-run-and-cleanup.py)
- **scripts** (5): most recent → [Multi Stage Go Dockerfile](../Docker/scripts/multi-stage-go-dockerfile.sh), [Install And Run First Container](../Docker/scripts/install-and-run-first-container.sh), [Install And Run Container](../Docker/scripts/install-and-run-container.sh)
  - _…and 2 more under [Docker/](../Docker/) — browse the folder._
- **configs** (1): [Multi Service App](../Docker/configs/multi-service-app.yaml)
- **manifests** (9): most recent → [Prometheus](../Docker/manifests/prometheus.yml), [Production Swarm Stack](../Docker/manifests/production-swarm-stack.yaml), [Production Docker Deployment With Ha](../docker/manifests/production-docker-deployment-with-ha.yaml)
  - _…and 6 more under [Docker/](../Docker/) — browse the folder._
- **notebooks** (3): [Comparing Docker Networking Drivers](../Docker/notebooks/comparing-docker-networking-drivers.ipynb), [Comparing Docker Build Strategies](../Docker/notebooks/comparing-docker-build-strategies.ipynb), [Comparing Compose Swarm Kubernetes Local Orchestration](../Docker/notebooks/comparing-compose-swarm-kubernetes-local-orchestration.ipynb)
- **dockerfiles** (9): most recent → [Tried Building First Image](../Docker/dockerfiles/tried-building-first-image.Dockerfile), [Simple Go Server](../Docker/dockerfiles/simple-go-server.Dockerfile), [Production Ready Go HTTP Server](../Docker/dockerfiles/production-ready-go-http-server.Dockerfile)
  - _…and 6 more under [Docker/](../Docker/) — browse the folder._
- **templates** (12): most recent → [Compose](../Docker/templates/multi-service-compose-with-healthchecks/compose.yaml), [App](../Docker/templates/multi-service-compose-with-healthchecks/app/app.py), [Dockerfile](../Docker/templates/multi-service-compose-with-healthchecks/app/Dockerfile)
  - _…and 9 more under [Docker/](../Docker/) — browse the folder._

## Flux CD · 8 files

- **notes** (2): [Flux quickstart, and what tripped me up](../FluxCD/notes/2026-09-30-flux-quickstart-trip-ups.md), [Exploring the Flux CLI command surface](../FluxCD/notes/2026-09-19-explore-flux-cli-command-surface.md)
- **docs** (2): [Wiring Flux CD with GitHub for GitOps Deployment](../FluxCD/docs/how-i-wired-flux-cd-with-github-for-gitops-deployment.md), [Flux CD: README Coverage table and topics.md update](../FluxCD/docs/2026-09-20-flux-cd-readme-coverage-and-topics-update.md)
- **scripts** (2): [Bootstrap Flux On Kind](../FluxCD/scripts/bootstrap-flux-on-kind.sh), [Install Flux CLI And Run Flux Check Pre](../FluxCD/scripts/2026-09-19-install-flux-cli-and-run-flux-check-pre.sh)
- **configs** (2): [Helmrelease Image Automation](../FluxCD/configs/helmrelease-image-automation.yaml), [Minimal Gitrepository And Kustomization](../FluxCD/configs/2026-09-30-minimal-gitrepository-and-kustomization.yaml)

## GCP · 15 files

- **primer:** [Google Cloud SDK](../GCP/notes/0000-primer-gcp.md)
- **notes** (2): [Following the gcloud quickstart — what tripped me up](../GCP/notes/2026-09-20-gcloud-sdk-quickstart-trip-ups.md), [Google Cloud SDK](../GCP/notes/0000-primer-gcp.md)
- **docs** (1): [GCP/ coverage note — 2026-09-28](../GCP/docs/2026-09-28-gcp-readme-coverage-and-topics.md)
- **snippets** (2): [List Compute And Gcs With Gcloud](../GCP/snippets/2026-08-23-list-compute-and-gcs-with-gcloud.sh), [List Compute And Gcs With Gcloud](../GCP/snippets/2026-07-16-list-compute-and-gcs-with-gcloud.sh)
- **scripts** (6): most recent → [Create Gcs Bucket And Setup IAM](../GCP/scripts/create-gcs-bucket-and-setup-iam.sh), [Cloud Run Terraform From Scratch](../gcp/scripts/cloud-run-terraform-from-scratch.py), [Build Cloud Run Service Terraform](../GCP/scripts/build-cloud-run-service-terraform.py)
  - _…and 3 more under [GCP/](../GCP/) — browse the folder._
- **configs** (4): most recent → [Service Account And IAM Config](../GCP/configs/service-account-and-iam-config.yaml), [Gcloud IAM Config](../gcp/configs/gcloud-iam-config.yaml), [Instance Template With Startup Script](../GCP/configs/2026-09-21-instance-template-with-startup-script.yaml)
  - _…and 1 more under [GCP/](../GCP/) — browse the folder._

## Git · 85 files

- **primer:** [Git](../Git/notes/0000-primer-git.md)
- **notes** (6): most recent → [Git notes companion README](../Git/notes/README.md), [Git branching tutorial — what tripped me up](../Git/notes/2026-08-11-git-branching-tutorial.md), [Git branching tutorial — what I learned and what tripped me up](../Git/notes/2026-06-07-git-branching-tutorial.md)
  - _…and 3 more under [Git/](../Git/) — browse the folder._
- **docs** (15): most recent → [Worktree workflows: parallel branches without stash juggling](../Git/docs/worktree-workflows-parallel-branches.md), [Wiring Git hooks into a pre-commit workflow](../Git/docs/wiring-git-hooks-into-pre-commit-workflow.md), [Regression Test](../Git/docs/scripts/regression-test.sh)
  - _…and 12 more under [Git/](../Git/) — browse the folder._
- **snippets** (1): [First Commit](../Git/snippets/first-commit.sh)
- **scripts** (14): most recent → [Squash Wip Commits](../Git/scripts/squash-wip-commits.sh), [Setup Gitattributes Filters And Merge](../Git/scripts/setup-gitattributes-filters-and-merge.sh), [Semver Changelog Workflow](../Git/scripts/semver-changelog-workflow.sh)
  - _…and 11 more under [Git/](../Git/) — browse the folder._
- **notebooks** (3): [Merge Rebase Squash Comparison](../Git/notebooks/merge-rebase-squash-comparison.ipynb), [Merge Rebase Squash Comparison](../git/notebooks/merge-rebase-squash-comparison.ipynb), [Comparing Git Merge Strategies](../Git/notebooks/comparing-git-merge-strategies.ipynb)
- **templates** (46): most recent → [Setup Workflow](../Git/templates/git-workflow-automation/scripts/setup-workflow.sh), [Semantic Version](../Git/templates/git-workflow-automation/scripts/semantic-version.sh), [Install Hooks](../Git/templates/git-workflow-automation/scripts/install-hooks.sh)
  - _…and 43 more under [Git/](../Git/) — browse the folder._

## GitHub · 56 files

- **primer:** [GitHub](../GitHub/notes/0000-primer-github.md)
- **notes** (11): most recent → [Following the gh CLI quickstart — what tripped me up](../GitHub/notes/2026-09-19-gh-cli-quickstart-trip-ups.md), [GitHub primer already exists](../GitHub/notes/2026-06-19-primer-already-exists.md), [Following the Hello World guide — GitHub flow from scratch](../GitHub/notes/2026-06-15-hello-world-guide-and-github-flow.md)
  - _…and 8 more under [GitHub/](../GitHub/) — browse the folder._
- **docs** (7): most recent → [GitHub release automation: tags, milestones, and Releases end-to-end](../GitHub/docs/release-automation-tags-milestones-and-releases-end-to-end.md), [Protection](../GitHub/docs/protection.json), [How I wired GitHub deploy keys vs fine-grained PATs for CI/CD access](../GitHub/docs/how-i-wired-deploy-keys-vs-fine-grained-pats-for-cicd.md)
  - _…and 4 more under [GitHub/](../GitHub/) — browse the folder._
- **snippets** (3): [Open PR And Wait For CI](../GitHub/snippets/open-pr-and-wait-for-ci.sh), [List Repos With Python](../GitHub/snippets/list-repos-with-python.py), [Github Issues API](../GitHub/snippets/github-issues-api.py)
- **scripts** (7): most recent → [Tried Commenting On First Issue](../GitHub/scripts/tried-commenting-on-first-issue.sh), [Tried Auth And Profile](../GitHub/scripts/tried-auth-and-profile.sh), [Provision Repo With API](../GitHub/scripts/provision-repo-with-api.py)
  - _…and 4 more under [GitHub/](../GitHub/) — browse the folder._
- **configs** (7): most recent → [Issue Templates And Labels](../GitHub/configs/issue-templates-and-labels.yaml), [Stale](../GitHub/configs/dot-github-repository/stale.yml), [Labels](../GitHub/configs/dot-github-repository/labels.yaml)
  - _…and 4 more under [GitHub/](../GitHub/) — browse the folder._
- **manifests** (1): [Github Environments Deployment Protection](../GitHub/manifests/github-environments-deployment-protection.yaml)
- **notebooks** (2): [Comparing API Approaches Release Automation](../GitHub/notebooks/comparing-api-approaches-release-automation.ipynb), [Analyzing Github Actions Usage Across Org Repos](../GitHub/notebooks/analyzing-github-actions-usage-across-org-repos.ipynb)
- **dockerfiles** (1): [Self Hosted Runner](../GitHub/dockerfiles/self-hosted-runner.Dockerfile)
- **templates** (17): most recent → [Security Policy](../GitHub/templates/github-security-compliance/SECURITY.md), [GitHub Repository Security & Compliance Template](../GitHub/templates/github-security-compliance/README.md), [Compliance Checklist](../GitHub/templates/github-security-compliance/COMPLIANCE.md)
  - _…and 14 more under [GitHub/](../GitHub/) — browse the folder._

## GitHub Actions · 26 files

- **primer:** [GitHub Actions](../GitHub Actions/notes/0000-primer-github-actions.md)
- **notes** (5): most recent → [Test](../GitHub Actions/notes/test.yml), [CI](../GitHub Actions/notes/ci.yml), [GitHub Actions primer already exists](../GitHub Actions/notes/2026-07-13-primer-already-exists.md)
  - _…and 2 more under [GitHub Actions/](../GitHub Actions/) — browse the folder._
- **docs** (7): most recent → [Test](../GitHub Actions/docs/test.yml), [GitHub Actions OIDC with AWS: a complete guide](../GitHub Actions/docs/github-actions-oidc-with-aws.md), [Composite actions vs reusable workflows: choosing the right pattern](../GitHub Actions/docs/composite-actions-vs-reusable-workflows.md)
  - _…and 4 more under [GitHub Actions/](../GitHub Actions/) — browse the folder._
- **snippets** (1): [Trigger Workflow Dispatch Poll Status](../GitHub Actions/snippets/2026-08-15-trigger-workflow-dispatch-poll-status.py)
- **scripts** (4): most recent → [Self Hosted Runner Registration Cleanup](../GitHub Actions/scripts/self-hosted-runner-registration-cleanup.sh), [Manage Secrets Across Repos](../GitHub Actions/scripts/manage-secrets-across-repos.py), [Install Gh Actions Extension](../GitHub Actions/scripts/2026-07-13-install-gh-actions-extension.sh)
  - _…and 1 more under [GitHub Actions/](../GitHub Actions/) — browse the folder._
- **configs** (5): most recent → [Reusable Deployment Workflow Environment Gates Approval](../GitHub Actions/configs/reusable-deployment-workflow-environment-gates-approval.yaml), [Matrix Node Workflow](../GitHub Actions/configs/2026-08-07-matrix-node-workflow.yaml), [Hello Workflow](../GitHub Actions/configs/2026-07-13-hello-workflow.yaml)
  - _…and 2 more under [GitHub Actions/](../GitHub Actions/) — browse the folder._
- **dockerfiles** (1): [Custom Runner](../GitHub Actions/dockerfiles/custom-runner.Dockerfile)
- **templates** (3): [Reusable Deploy](../GitHub Actions/templates/multi-env-deploy/reusable-deploy.yml), [Deploy Caller](../GitHub Actions/templates/multi-env-deploy/deploy-caller.yml), [Multi-environment deploy template](../GitHub Actions/templates/multi-env-deploy/README.md)

## GitLab CI · 26 files

- **primer:** [GitLab CI/CD](../GitLab CI/notes/0000-primer-gitlab-ci-cd.md)
- **notes** (4): most recent → [GitLab CI/CD quickstart — runner setup, variables, and artifacts trip-ups](../GitLab CI/notes/2026-09-19-gitlab-ci-runner-variables-artifacts.md), [Following the GitLab CI/CD quickstart](../GitLab CI/notes/2026-06-24-following-gitlab-ci-quickstart.md), [GitLab CI/CD](../GitLab CI/notes/0000-primer-gitlab-ci-cd.md)
  - _…and 1 more under [GitLab CI/](../GitLab CI/) — browse the folder._
- **docs** (2): [GitLab CI/CD with Kubernetes — end-to-end walkthrough](../GitLab CI/docs/gitlab-ci-cd-with-kubernetes.md), [GitLab CI/CD pipeline library patterns](../GitLab CI/docs/gitlab-ci-cd-pipeline-library-patterns.md)
- **snippets** (1): [Trigger Pipeline And Poll Jobs](../GitLab CI/snippets/2026-09-20-trigger-pipeline-and-poll-jobs.sh)
- **scripts** (5): most recent → [Gitlab Pipeline Helper](../GitLab CI/scripts/gitlab-pipeline-helper.py), [Dynamic Child Pipeline](../GitLab CI/scripts/dynamic-child-pipeline.sh), [Local CI Pipeline Validator](../GitLab CI/scripts/2026-09-21-local-ci-pipeline-validator.sh)
  - _…and 2 more under [GitLab CI/](../GitLab CI/) — browse the folder._
- **configs** (5): most recent → [Minimal Gitlab CI Docker Build Deploy Kubernetes](../GitLab CI/configs/minimal-gitlab-ci-docker-build-deploy-kubernetes.yaml), [Gitlab CI Sample App Build Scan Push](../GitLab CI/configs/gitlab-ci-sample-app-build-scan-push.yml), [Multi Project Pipeline With Triggers](../GitLab CI/configs/2026-09-22-multi-project-pipeline-with-triggers.yaml)
  - _…and 2 more under [GitLab CI/](../GitLab CI/) — browse the folder._
- **dockerfiles** (1): [Gitlab Runner Dind Kaniko](../GitLab CI/dockerfiles/gitlab-runner-dind-kaniko.Dockerfile)
- **templates** (8): most recent → [Kind Runner Bootstrap](../GitLab CI/templates/modular-pipeline-repo/scripts/kind-runner-bootstrap.sh), [Modular GitLab CI/CD pipeline repository](../GitLab CI/templates/modular-pipeline-repo/README.md), [Test](../GitLab CI/templates/modular-pipeline-repo/.gitlab/ci/test.yml)
  - _…and 5 more under [GitLab CI/](../GitLab CI/) — browse the folder._

## Grafana · 13 files

- **primer:** [Grafana](../graf/notes/0000-primer-grafana.md)
- **notes** (4): most recent → [Grafana quickstart — what tripped me up](../graf/notes/2026-10-13-grafana-quickstart-trip-ups.md), [2026-09-29-grafana-quickstart-trip-ups.md](../graf/notes/2026-09-29-grafana-quickstart-trip-ups.md), [Poking around the Grafana UI — data sources, panels, dashboards](../graf/notes/2026-09-25-explore-grafana-ui.md)
  - _…and 1 more under [Grafana/](../Grafana/) — browse the folder._
- **docs** (3): [How I wired Grafana into Prometheus and Alertmanager for unified metrics and alert visibility](../graf/docs/how-i-wired-grafana-into-prometheus-and-alertmanager-for-unified-metrics-and-alert-visibility.md), [graf/ navigation dedup note — 2026-09-25](../graf/docs/2026-09-25-grafana-navigation-dedup.md), [graf/ coverage note — 2026-09-25](../graf/docs/2026-09-25-grafana-coverage-and-topics.md)
- **scripts** (2): [Build Multi Panel Service Dashboard Via HTTP API](../graf/scripts/build-multi-panel-service-dashboard-via-http-api.py), [Install Grafana With Docker](../graf/scripts/2026-09-25-install-grafana-with-docker.sh)
- **configs** (4): most recent → [Prometheus Datasource](../Grafana/configs/prometheus-datasource.yaml), [Dashboards Provider](../Grafana/configs/dashboards-provider.yaml), [App Overview Dashboard](../Grafana/configs/app-overview-dashboard.json)
  - _…and 1 more under [Grafana/](../Grafana/) — browse the folder._

## Grafana Cloud · 8 files

- **notes** (2): [Grafana Cloud quickstart — what tripped me up](../grafc/notes/2026-10-13-grafana-cloud-quickstart-trip-ups.md), [My first hosted dashboard in Grafana Cloud](../grafc/notes/2026-09-30-first-hosted-dashboard.md)
- **snippets** (1): [First Dashboard Over HTTP](../grafc/snippets/2026-09-30-first-dashboard-over-http.js)
- **scripts** (1): [Create Stack And Send Metrics](../grafc/scripts/2026-10-19-create-stack-and-send-metrics.py)
- **configs** (4): most recent → [Prometheus Remote Write Grafana Cloud](../Grafana Cloud/configs/prometheus-remote-write-grafana-cloud.yaml), [Grafana Cloud Datasource](../Grafana Cloud/configs/grafana-cloud-datasource.yaml), [Prometheus Remote Write Grafana Cloud](../grafc/configs/2026-10-19-prometheus-remote-write-grafana-cloud.yaml)
  - _…and 1 more under [Grafana Cloud/](../Grafana Cloud/) — browse the folder._

## HashiCorp Vault · 12 files

- **primer:** [HashiCorp Vault](../vlt/notes/0000-primer-vlt.md)
- **notes** (3): [Vault dev-mode quickstart — what tripped me up](../vlt/notes/2026-10-07-vault-quickstart-trip-ups.md), [Exploring the vault CLI — secrets, policies, and what's there](../vlt/notes/2026-09-19-explore-vault-cli-secrets-policies.md), [HashiCorp Vault](../vlt/notes/0000-primer-vlt.md)
- **docs** (2): [Wiring Vault Agent into a containerized app for secret injection](../vlt/docs/vault-agent-secret-injection.md), [Document vlt/ in README Layout + Coverage table and topics.md](../vlt/docs/2026-09-19-vlt-readme-layout-and-coverage.md)
- **scripts** (4): most recent → [Dynamic Database Credentials](../vlt/scripts/dynamic-database-credentials.py), [Write Read List KV V2 Secret](../vlt/scripts/2026-10-07-write-read-list-kv-v2-secret.py), [Install Vault And First Secrets Engine](../vlt/scripts/2026-09-30-install-vault-and-first-secrets-engine.sh)
  - _…and 1 more under [HashiCorp Vault/](../Vault/) — browse the folder._
- **configs** (3): [Vault Approle](../vlt/configs/vault-approle.hcl), [App Read Only Policy](../Vault/configs/app-read-only-policy.hcl), [Minimal Read Only Policy Bound To Group](../vlt/configs/2026-10-07-minimal-read-only-policy-bound-to-group.hcl)

## Helm · 63 files

- **primer:** [Helm](../Helm/notes/0000-primer-helm.md)
- **notes** (3): [Values](../Helm/notes/values.yaml), [Helm quickstart — what tripped me up](../Helm/notes/2026-08-07-helm-quickstart-tripups.md), [Helm](../Helm/notes/0000-primer-helm.md)
- **docs** (6): most recent → [Comparing Helm values management approaches: --set flags vs per-environment values files vs named templates](../Helm/docs/values-management-approaches.md), [Helm chart testing strategies](../Helm/docs/helm-chart-testing-strategies.md), [Helm chart testing with chart-testing and `ct lint`](../Helm/docs/chart-testing-ct-lint.md)
  - _…and 3 more under [Helm/](../Helm/) — browse the folder._
- **snippets** (1): [Nginx Helm Chart Custom Values](../Helm/snippets/2026-08-11-nginx-helm-chart-custom-values.sh)
- **scripts** (5): most recent → [Validate Chart Values Across Environments](../Helm/scripts/validate-chart-values-across-environments.sh), [Helm Dep Validate](../Helm/scripts/helm-dep-validate.go), [Dummy Test](../Helm/scripts/dummy-test.sh)
  - _…and 2 more under [Helm/](../Helm/) — browse the folder._
- **configs** (5): most recent → [Multi Cluster Gitops Values](../Helm/configs/multi-cluster-gitops-values.yaml), [Live Release Values](../Helm/configs/2026-09-02-live-release-values.yaml), [Production Deployment Values](../Helm/configs/2026-08-30-production-deployment-values.yaml)
  - _…and 2 more under [Helm/](../Helm/) — browse the folder._
- **manifests** (15): most recent → [Values](../Helm/manifests/redis-chart/values.yaml), [Service](../Helm/manifests/redis-chart/templates/service.yaml), [Deployment](../Helm/manifests/redis-chart/templates/deployment.yaml)
  - _…and 12 more under [Helm/](../Helm/) — browse the folder._
- **notebooks** (1): [Release Lifecycle Drill](../Helm/notebooks/release-lifecycle-drill.ipynb)
- **templates** (27): most recent → [Values](../Helm/templates/microservice-chart/values.yaml), [Values.schema](../Helm/templates/microservice-chart/values.schema.json), [Test Connection](../Helm/templates/microservice-chart/templates/tests/test-connection.yaml)
  - _…and 24 more under [Helm/](../Helm/) — browse the folder._

## Jenkins · 4 files

- **primer:** [Jenkins](../jnk/notes/0000-primer-jenkins.md)
- **notes** (2): [Jenkins — install and run my first CLI command](../jnk/notes/2026-10-27-install-jenkins-and-run-first-cli-command.md), [Jenkins](../jnk/notes/0000-primer-jenkins.md)
- **scripts** (2): [Jenkinsfile](../Jenkins/scripts/Jenkinsfile), [Trigger First Jenkins Job Via CLI](../jnk/scripts/2026-10-27-trigger-first-jenkins-job-via-cli.sh)

## Kubernetes · 104 files

- **primer:** [Kubernetes](../Kubernetes/notes/0000-primer-kubernetes.md)
- **notes** (10): most recent → [My First Pod](../Kubernetes/notes/my-first-pod.yaml), [Deployment](../Kubernetes/notes/deployment.yaml), [Kubernetes — Install kubectl and explore my first cluster (L1 notes)](../k8s/notes/2026-10-27-install-kubectl-and-explore-first-cluster.md)
  - _…and 7 more under [Kubernetes/](../Kubernetes/) — browse the folder._
- **docs** (6): most recent → [Prometheus](../Kubernetes/docs/prometheus.yml), [Kubernetes Service Mesh Comparison: Istio vs Linkerd vs Consul for Enterprise Traffic Management](../k8s/docs/kubernetes-service-mesh-comparison.md), [Integrating Kubernetes with Prometheus for production monitoring](../Kubernetes/docs/integrating-kubernetes-with-prometheus.md)
  - _…and 3 more under [Kubernetes/](../Kubernetes/) — browse the folder._
- **snippets** (2): [Pod Troubleshoot Shell](../Kubernetes/snippets/pod-troubleshoot-shell.sh), [First Pod And Service With Kubectl](../Kubernetes/snippets/2026-09-18-first-pod-and-service-with-kubectl.sh)
- **scripts** (5): most recent → [Rollout Status And Pod Readiness](../Kubernetes/scripts/rollout-status-and-pod-readiness.sh), [Pod Lifecycle](../Kubernetes/scripts/pod-lifecycle.sh), [Install Kind And First Cluster](../Kubernetes/scripts/install-kind-and-first-cluster.sh)
  - _…and 2 more under [Kubernetes/](../Kubernetes/) — browse the folder._
- **configs** (2): [Incident Runbook](../Kubernetes/configs/incident-runbook.yaml), [Deployment Service Go App With Probes](../Kubernetes/configs/2026-08-12-deployment-service-go-app-with-probes.yaml)
- **manifests** (7): most recent → [Stateless App](../Kubernetes/manifests/stateless-app.yaml), [Production Deployment HPA PDB Networkpolicies](../Kubernetes/manifests/production-deployment-hpa-pdb-networkpolicies.yaml), [Go Service Deployment With Probes HPA](../Kubernetes/manifests/go-service-deployment-with-probes-hpa.yaml)
  - _…and 4 more under [Kubernetes/](../Kubernetes/) — browse the folder._
- **notebooks** (2): [Comparing Kubernetes Workload Types](../Kubernetes/notebooks/comparing-kubernetes-workload-types.ipynb), [Comparing Kubernetes Workload Types](../Kubernetes/notebooks/2026-09-07-comparing-kubernetes-workload-types.ipynb)
- **templates** (70): most recent → [Security Falco Kyverno](../k8s/templates/workload-clusters/cluster-resource-sets/security-falco-kyverno.yaml), [Monitoring Prometheus](../k8s/templates/workload-clusters/cluster-resource-sets/monitoring-prometheus.yaml), [Logging Loki](../k8s/templates/workload-clusters/cluster-resource-sets/logging-loki.yaml)
  - _…and 67 more under [Kubernetes/](../Kubernetes/) — browse the folder._

## OpenTelemetry · 12 files

- **primer:** [OpenTelemetry](../otel/notes/0000-primer-opentelemetry.md)
- **notes** (2): [Following the OpenTelemetry quickstart — what tripped me up](../otel/notes/2026-09-30-quickstart-trip-ups.md), [OpenTelemetry](../otel/notes/0000-primer-opentelemetry.md)
- **docs** (2): [Context propagation with OpenTelemetry: W3C tracecontext vs B3](../otel/docs/context-propagation-w3c-vs-b3.md), [otel/ coverage note — 2026-09-25](../otel/docs/2026-09-25-opentelemetry-readme-coverage.md)
- **snippets** (2): [Instrumented HTTP Server](../otel/snippets/2026-09-30-instrumented-http-server.go), [First Trace Span](../otel/snippets/2026-09-26-first-trace-span.py)
- **scripts** (3): [Demo App](../OpenTelemetry/scripts/demo-app.py), [Custom Span Processor Resource Detector](../otel/scripts/custom-span-processor-resource-detector.py), [Install Collector And Run OTLP Pipeline](../otel/scripts/2026-09-26-install-collector-and-run-otlp-pipeline.sh)
- **configs** (3): [Collector OTLP Real Pipeline](../otel/configs/collector-otlp-real-pipeline.yaml), [Collector Debug](../OpenTelemetry/configs/collector-debug.yaml), [Collector OTLP Export](../otel/configs/2026-09-30-collector-otlp-export.yaml)

## OpenTofu · 19 files

- **primer:** [OpenTofu](../OpenTofu/notes/0000-primer-opentofu.md)
- **notes** (2): [Following the official OpenTofu quickstart — what tripped me up](../OpenTofu/notes/2026-08-21-opentofu-quickstart-trip-ups.md), [OpenTofu](../OpenTofu/notes/0000-primer-opentofu.md)
- **docs** (4): most recent → [Wiring OpenTofu remote state to an S3 backend with workspace isolation](../OpenTofu/docs/remote-state-s3-backend-workspace-isolation.md), [OpenTofu Provider Development: Creating a Custom Provider](../OpenTofu/docs/opentofu-provider-development-custom-provider.md), [Backup](../OpenTofu/docs/backup.json)
  - _…and 1 more under [OpenTofu/](../OpenTofu/) — browse the folder._
- **scripts** (3): [Tofu Plan Apply With Policy Checks](../OpenTofu/scripts/tofu-plan-apply-with-policy-checks.sh), [S3 Dynamodb Remote State Bootstrap](../OpenTofu/scripts/s3-dynamodb-remote-state-bootstrap.sh), [Install Opentofu And Verify](../OpenTofu/scripts/2026-07-18-install-opentofu-and-verify.sh)
- **configs** (2): [Minimal Local Backend](../OpenTofu/configs/2026-08-25-minimal-local-backend.hcl), [Minimal Local Config](../OpenTofu/configs/2026-07-18-minimal-local-config.tf)
- **notebooks** (2): [Comparing Opentofu And Terraform State Management](../OpenTofu/notebooks/comparing-opentofu-and-terraform-state-management.ipynb), [Comparing Opentofu And Terraform AWS Provisioning](../OpenTofu/notebooks/comparing-opentofu-and-terraform-aws-provisioning.ipynb)
- **templates** (6): most recent → [Versions](../OpenTofu/templates/aws-reusable-module/versions.tf), [Variables](../OpenTofu/templates/aws-reusable-module/variables.tf), [Outputs](../OpenTofu/templates/aws-reusable-module/outputs.tf)
  - _…and 3 more under [OpenTofu/](../OpenTofu/) — browse the folder._

## Prometheus · 40 files

- **primer:** [Prometheus](../Prometheus/notes/0000-primer-prometheus.md)
- **notes** (2): [Prometheus getting started — what tripped me up](../Prometheus/notes/2026-09-05-prometheus-getting-started-trip-ups.md), [Prometheus](../Prometheus/notes/0000-primer-prometheus.md)
- **docs** (4): most recent → [Prometheus recording rules and alert reference](../Prometheus/docs/prometheus-recording-rules-and-alert-reference.md), [Prometheus integration with Kubernetes: service discovery, pod annotations, kube-state-metrics, and managed Prometheus differences](../Prometheus/docs/prometheus-kubernetes-integration.md), [Integrating Prometheus with related tools](../pro/docs/integrating-prometheus-with-related-tools.md)
  - _…and 1 more under [Prometheus/](../Prometheus/) — browse the folder._
- **snippets** (1): [Promql Target Health Check](../Prometheus/snippets/2026-09-05-promql-target-health-check.sh)
- **scripts** (6): most recent → [Custom Metrics Service](../Prometheus/scripts/custom-metrics-service.py), [Custom App Metrics Collector](../Prometheus/scripts/custom-app-metrics-collector.go), [Custom App Exporter](../Prometheus/scripts/custom-app-exporter.py)
  - _…and 3 more under [Prometheus/](../Prometheus/) — browse the folder._
- **configs** (5): most recent → [Recording Vs Alerting Rules](../Prometheus/configs/recording-vs-alerting-rules.yaml), [Prometheus Scrape Config And Remote Write Tuning](../Prometheus/configs/prometheus-scrape-config-and-remote-write-tuning.yaml), [Production Prometheus](../Prometheus/configs/production-prometheus.yml)
  - _…and 2 more under [Prometheus/](../Prometheus/) — browse the folder._
- **manifests** (3): [Prometheus Grafana Stack Deployment](../pro/manifests/prometheus-grafana-stack-deployment.yaml), [Production Prometheus Ha](../Prometheus/manifests/production-prometheus-ha.yaml), [Production Prometheus Ha](../pro/manifests/production-prometheus-ha.yaml)
- **notebooks** (1): [Querying Prometheus With Promql Step Through](../Prometheus/notebooks/querying-prometheus-with-promql-step-through.ipynb)
- **templates** (18): most recent → [Validate Rules](../Prometheus/templates/prometheus-project-scaffold/scripts/validate-rules.sh), [Validate Config](../Prometheus/templates/prometheus-project-scaffold/scripts/validate-config.sh), [Recording](../Prometheus/templates/prometheus-project-scaffold/rules/recording.yml)
  - _…and 15 more under [Prometheus/](../Prometheus/) — browse the folder._

## Pulumi · 25 files

- **primer:** [Pulumi](../plm/notes/0000-primer-plm.md)
- **notes** (2): [Pulumi quickstart — what tripped me up](../plm/notes/2026-09-30-pulumi-quickstart-trip-ups.md), [Pulumi](../plm/notes/0000-primer-plm.md)
- **docs** (2): [How I structured a multi-stack Pulumi project: dev/staging stacks, StackReference, and cross-stack resource wiring](../plm/docs/multi-stack-project-structure.md), [Document plm/ in README Layout + Coverage table](../plm/docs/2026-09-20-plm-readme-layout-and-coverage.md)
- **snippets** (1): [Minimal Bucket With Pulumi Python](../plm/snippets/2026-09-19-minimal-bucket-with-pulumi-python.py)
- **scripts** (4): most recent → [Provision S3 Bucket With Pulumi TS](../plm/scripts/provision-s3-bucket-with-pulumi-ts.ts), [Network Component VPC Subnets](../plm/scripts/network-component-vpc-subnets.py), [Create S3 Bucket With Pulumi](../plm/scripts/2026-09-30-create-s3-bucket-with-pulumi.py)
  - _…and 1 more under [Pulumi/](../Pulumi/) — browse the folder._
- **configs** (3): [Pulumi YAML And Stack Config Reference](../plm/configs/pulumi-yaml-and-stack-config-reference.yaml), [Minimal Project And Stack Config](../plm/configs/minimal-project-and-stack-config.yaml), [Minimal Pulumi Project And Stack Config](../plm/configs/2026-09-30-minimal-pulumi-project-and-stack-config.yaml)
- **templates** (13): most recent → [Tsconfig](../plm/templates/pulumi-typescript-project-scaffold/tsconfig.json), [Package](../plm/templates/pulumi-typescript-project-scaffold/package.json), [Index](../plm/templates/pulumi-typescript-project-scaffold/index.ts)
  - _…and 10 more under [Pulumi/](../Pulumi/) — browse the folder._

## Terraform · 74 files

- **primer:** [Terraform](../Terraform/notes/0000-primer-terraform.md)
- **notes** (6): most recent → [Installing Terraform and my first plan/apply with local_file](../Terraform/notes/2026-09-03-install-terraform-and-first-local-file.md), [Following the Terraform state management tutorial — what tripped me up](../Terraform/notes/2026-08-12-terraform-state-management-tutorial.md), [Following the Terraform providers tutorial](../Terraform/notes/2026-06-24-following-provider-tutorial.md)
  - _…and 3 more under [Terraform/](../Terraform/) — browse the folder._
- **docs** (8): most recent → [How I wired Terraform output values into a dependent module](../Terraform/docs/wiring-terraform-outputs-into-dependent-modules.md), [Terraform vs OpenTofu Migration Guide](../tf/docs/terraform-vs-opentofu-migration-guide.md), [Terraform testing strategies: tflint, terratest, and infrastructure test harnesses](../Terraform/docs/terraform-testing-strategies-tflint-terratest.md)
  - _…and 5 more under [Terraform/](../Terraform/) — browse the folder._
- **snippets** (3): [Reusable Module For Each Validation](../Terraform/snippets/reusable-module-for-each-validation.hcl), [Terraform CLI Exploration](../Terraform/snippets/2026-09-04-terraform-cli-exploration.sh), [Scaffold S3 Bucket Module Remote State](../Terraform/snippets/2026-08-17-scaffold-s3-bucket-module-remote-state.sh)
- **scripts** (4): most recent → [Validate Provider Schema](../Terraform/scripts/validate-provider-schema.go), [Install And Init](../Terraform/scripts/install-and-init.sh), [Generate Ansible Inventory From Terraform State](../Terraform/scripts/generate-ansible-inventory-from-terraform-state.py)
  - _…and 1 more under [Terraform/](../Terraform/) — browse the folder._
- **configs** (10): most recent → [Terraform Module Version Pinning And Migration Plan](../Terraform/configs/terraform-module-version-pinning-and-migration-plan.hcl), [Variables](../Terraform/configs/reusable-s3-module/variables.tf), [Outputs](../Terraform/configs/reusable-s3-module/outputs.tf)
  - _…and 7 more under [Terraform/](../Terraform/) — browse the folder._
- **manifests** (2): [Simple EC2 App](../Terraform/manifests/simple-ec2-app.tf), [Reusable VPC Module](../Terraform/manifests/reusable-vpc-module.hcl)
- **notebooks** (2): [Comparing Terraform Vs Opentofu](../Terraform/notebooks/comparing-terraform-vs-opentofu.ipynb), [Comparing For Each Vs Count](../Terraform/notebooks/2026-07-02-comparing-for-each-vs-count.ipynb)
- **templates** (39): most recent → [Versions](../Terraform/templates/terraform-module-registry-publishing/versions.tf), [Variables](../Terraform/templates/terraform-module-registry-publishing/variables.tf), [Basic Test](../Terraform/templates/terraform-module-registry-publishing/tests/basic_test.go)
  - _…and 36 more under [Terraform/](../Terraform/) — browse the folder._

## Trivy · 17 files

- **primer:** [Trivy](../Trivy/notes/0000-primer-trivy.md)
- **notes** (5): most recent → [Trivy quickstart — what tripped me up](../Trivy/notes/2026-09-02-trivy-quickstart-follow-along.md), [Trivy quickstart — what tripped me up](../Trivy/notes/2026-08-29-trivy-quickstart-trip-ups.md), [Trivy quickstart — what tripped me up](../Trivy/notes/2026-08-14-trivy-quickstart-trip-ups.md)
  - _…and 2 more under [Trivy/](../Trivy/) — browse the folder._
- **docs** (2): [Trivy SBOM Generation and Vulnerability Reporting](../Trivy/docs/trivy-sbom-generation-and-vulnerability-reporting.md), [Trivy scan modes — image vs fs vs repo vs sbom, with a pipeline example](../Trivy/docs/choosing-scan-modes-and-pipeline-wiring.md)
- **snippets** (2): [Scan Image Fail Critical Cves](../Trivy/snippets/2026-08-16-scan-image-fail-critical-cves.py), [Trivy Python Wrapper](../Trivy/snippets/2026-07-12-trivy-python-wrapper.py)
- **scripts** (5): most recent → [Trivy Policy As Code OPA REGO](../Trivy/scripts/trivy-policy-as-code-opa-rego.sh), [Trivy Fs Repo Scan Workflow](../Trivy/scripts/trivy-fs-repo-scan-workflow.sh), [Scan Images From File Consolidated Sarif](../Trivy/scripts/scan-images-from-file-consolidated-sarif.sh)
  - _…and 2 more under [Trivy/](../Trivy/) — browse the folder._
- **configs** (3): [Trivy Operator Admission Control](../Trivy/configs/trivy-operator-admission-control.yaml), [Trivy Config With Scan Policies](../Trivy/configs/2026-08-27-trivy-config-with-scan-policies.yaml), [Trivy Config](../Trivy/configs/2026-08-12-trivy-config.yaml)
