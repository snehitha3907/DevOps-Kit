# Topics

> A map of what's here. For a beginner-to-advanced reading order, see [learning-path.md](learning-path.md).

## AWS  ·  21 files

- **primer:** [Primer AWS](../AWS/notes/0000-primer-aws.md)
- **Notes** (2): [Primer Already Exists](../AWS/notes/2026-07-13-primer-already-exists.md), [Primer AWS](../AWS/notes/0000-primer-aws.md)
- **Docs** (2): [IAM Policy Least Privilege Walkthrough](../AWS/docs/iam-policy-least-privilege-walkthrough.md), [IAM Cross Account Roles Least Privilege](../AWS/docs/iam-cross-account-roles-least-privilege.md)
- **Scripts** (7): [Install AWS CLI V2 And Configure](../AWS/scripts/2026-07-13-install-aws-cli-v2-and-configure.sh), [Install AWS CLI V2 And Configure App Default](../AWS/scripts/2026-08-13-install-aws-cli-v2-and-configure-app-default.sh), [AWS CLI Quickstart Walkthrough](../AWS/scripts/2026-08-14-aws-cli-quickstart-walkthrough.sh)
  - _…and 4 more under `AWS/` — browse the folder._
- **Configs** (3): [Minimal AWS Config](../AWS/configs/2026-07-13-minimal-aws-config.ini), [Ecs Service Deployment Blue Green](../AWS/configs/ecs-service-deployment-blue-green.yaml), [Minimal AWS Config](../AWS/configs/2026-07-12-minimal-aws-config.ini)
- **Snippets** (3): [List And Tag EC2 Instances](../AWS/snippets/2026-08-16-list-and-tag-ec2-instances.sh), [Create S3 Bucket And Upload Object](../AWS/snippets/2026-09-21-create-s3-bucket-and-upload-object.py), [List EC2 And S3](../AWS/snippets/2026-08-12-list-ec2-and-s3.sh)
- **Notebooks** (1): [Comparing Deployment Approaches Boto3 Cloudformation Cdk](../AWS/notebooks/comparing-deployment-approaches-boto3-cloudformation-cdk.ipynb)
- **Templates** (3): [Deploy](../AWS/templates/cloudformation-multi-account-stack-set/examples/deploy.sh), [Template](../AWS/templates/cloudformation-multi-account-stack-set/template.yaml), [Readme](../AWS/templates/cloudformation-multi-account-stack-set/README.md)

## Ansible  ·  113 files

- **primer:** [Primer Ansible](../Ansible/notes/0000-primer-ansible.md)
- **Notes** (10): [Exploring Ansible CLI](../Ansible/notes/2026-06-06-exploring-ansible-cli.md), [Ansible Getting Started](../Ansible/notes/2026-06-11-ansible-getting-started.md), [Ansible Playbook Troubleshooting](../Ansible/notes/2026-06-13-ansible-playbook-troubleshooting.md)
  - _…and 7 more under `Ansible/` — browse the folder._
- **Docs** (7): [Ansible 14 Core 2 21 Migration Guide](../Ansible/docs/ansible-14-core-2-21-migration-guide.md), [Ansible Execution Environments Custom Images](../Ansible/docs/ansible-execution-environments-custom-images.md), [Ansible Over Terraform Local Exec](../Ansible/docs/ansible-over-terraform-local-exec.md)
  - _…and 4 more under `Ansible/` — browse the folder._
- **Scripts** (4): [Install And First Adhoc](../Ansible/scripts/install-and-first-adhoc.sh), [Run First Playbook](../Ansible/scripts/run-first-playbook.sh), [Scan Ansible Antipatterns](../Ansible/scripts/scan-ansible-antipatterns.py)
  - _…and 1 more under `Ansible/` — browse the folder._
- **Configs** (10): [Nginx Phpfpm Ufw Ubuntu](../Ansible/configs/2026-07-19-nginx-phpfpm-ufw-ubuntu.yaml), [Ansible Collection Requirements And Docker Lifecycle Playbook](../Ansible/configs/ansible-collection-requirements-and-docker-lifecycle-playbook.yaml), [Awx Job Template And Credential Config](../Ansible/configs/awx-job-template-and-credential-config.yaml)
  - _…and 7 more under `Ansible/` — browse the folder._
- **Manifests** (9): [Main](../Ansible/manifests/roles/webserver/handlers/main.yaml), [Main](../Ansible/manifests/roles/webserver/tasks/main.yaml), [Main](../Ansible/manifests/roles/loadbalancer/handlers/main.yaml)
  - _…and 6 more under `Ansible/` — browse the folder._
- **Snippets** (2): [Nginx Playbook](../Ansible/snippets/nginx-playbook.yaml), [Lint Ansible Playbook](../Ansible/snippets/2026-08-12-lint-ansible-playbook.py)
- **Notebooks** (2): [Comparing Execution Patterns Block Rescue Serial](../Ansible/notebooks/comparing-execution-patterns-block-rescue-serial.ipynb), [Ansible Variable Precedence](../Ansible/notebooks/ansible-variable-precedence.ipynb)
- **Dockerfiles** (1): [Ansible Control Node](../Ansible/dockerfiles/ansible-control-node.Dockerfile)
- **Templates** (68): [Site.conf](../Ansible/templates/production-ansible-project/roles/webserver/templates/site.conf.j2), [Main](../Ansible/templates/production-ansible-project/roles/webserver/vars/main.yml), [Main](../Ansible/templates/production-ansible-project/roles/webserver/handlers/main.yml)
  - _…and 65 more under `Ansible/` — browse the folder._

## ArgoCD  ·  27 files

- **primer:** [Primer Argocd](../ArgoCD/notes/0000-primer-argocd.md)
- **Notes** (3): [Argocd Quickstart](../ArgoCD/notes/2026-08-11-argocd-quickstart.md), [Install](../ArgoCD/notes/install.yaml), [Primer Argocd](../ArgoCD/notes/0000-primer-argocd.md)
- **Docs** (2): [Argocd Vault External Secrets](../ArgoCD/docs/argocd-vault-external-secrets.md), [How I Wired Argocd With Github For Gitops Deployment](../ArgoCD/docs/how-i-wired-argocd-with-github-for-gitops-deployment.md)
- **Scripts** (3): [Argocd Application Helper](../ArgoCD/scripts/argocd-application-helper.py), [Build Argocd Application From Scratch](../ArgoCD/scripts/build-argocd-application-from-scratch.sh), [Install Argocd And Access UI](../ArgoCD/scripts/2026-07-23-install-argocd-and-access-ui.sh)
- **Configs** (3): [Guestbook Applicationset](../ArgoCD/configs/2026-08-11-guestbook-applicationset.yaml), [Guestbook Applicationset Multi Cluster](../ArgoCD/configs/guestbook-applicationset-multi-cluster.yaml), [First Application Manifest](../ArgoCD/configs/2026-07-23-first-application-manifest.yaml)
- **Manifests** (2): [Deployment](../ArgoCD/manifests/guestbook/deployment.yaml), [Multi Cluster Fleet Applicationset](../ArgoCD/manifests/multi-cluster-fleet-applicationset.yaml)
- **Snippets** (1): [Sync App And Verify Health](../ArgoCD/snippets/2026-09-09-sync-app-and-verify-health.sh)
- **Templates** (13): [Values](../ArgoCD/templates/multi-cluster-gitops-repo/overlays/staging/values.yaml), [Values](../ArgoCD/templates/multi-cluster-gitops-repo/overlays/prod/values.yaml), [Kustomization](../ArgoCD/templates/multi-cluster-gitops-repo/overlays/staging/kustomization.yaml)
  - _…and 10 more under `ArgoCD/` — browse the folder._

## Azure  ·  26 files

- **primer:** [Primer Azure](../Azure/notes/0000-primer-azure.md)
- **Notes** (4): [Azure CLI Quickstart Trip Ups](../Azure/notes/2026-08-16-azure-cli-quickstart-trip-ups.md), [Azure Quickstart Trip Ups](../Azure/notes/2026-08-23-azure-quickstart-trip-ups.md), [First Login And Resource List](../Azure/notes/2026-09-18-first-login-and-resource-list.md)
  - _…and 1 more under `Azure/` — browse the folder._
- **Docs** (2): [Comparing Azure CLI Bicep Python Sdk](../Azure/docs/comparing-azure-cli-bicep-python-sdk.md), [Azure Devops Pipeline Bicep Integration](../Azure/docs/azure-devops-pipeline-bicep-integration.md)
- **Scripts** (5): [Azure Vm Scale Set Autoscaling](../Azure/scripts/azure-vm-scale-set-autoscaling.sh), [Cleanup Resource Groups](../Azure/scripts/cleanup-resource-groups.sh), [Resource Group Cleanup](../Azure/scripts/resource-group-cleanup.sh)
  - _…and 2 more under `Azure/` — browse the folder._
- **Configs** (1): [Container Apps Microservices](../Azure/configs/container-apps-microservices.yaml)
- **Manifests** (1): [Production AKS Cluster](../Azure/manifests/production-aks-cluster.bicep)
- **Snippets** (3): [Create Resource Group And List Regions](../Azure/snippets/2026-08-23-create-resource-group-and-list-regions.sh), [Create Vnet Nsg And Linux Vm](../Azure/snippets/2026-09-16-create-vnet-nsg-and-linux-vm.sh), [Create Resource Group And List Regions](../Azure/snippets/2026-07-13-create-resource-group-and-list-regions.sh)
- **Templates** (10): [HTTP Routing](../Azure/templates/aks-cluster-with-addons/modules/addons/http-routing.bicep), [Keyvault Provider](../Azure/templates/aks-cluster-with-addons/modules/addons/keyvault-provider.bicep), [Monitoring](../Azure/templates/aks-cluster-with-addons/modules/addons/monitoring.bicep)
  - _…and 7 more under `Azure/` — browse the folder._

## Docker  ·  55 files

- **primer:** [Primer Docker](../Docker/notes/0000-primer-docker.md)
- **Notes** (6): [Explore Docker CLI](../Docker/notes/2026-06-05-explore-docker-cli.md), [Exploring Docker CLI](../Docker/notes/2026-06-06-exploring-docker-cli.md), [Docker Compose Quickstart](../Docker/notes/2026-06-07-docker-compose-quickstart.md)
  - _…and 3 more under `Docker/` — browse the folder._
- **Docs** (10): [Docker Build Mount Vs Copy Caching](../Docker/docs/docker-build-mount-vs-copy-caching.md), [Docker Buildkit Cache Mounts Secrets](../Docker/docs/docker-buildkit-cache-mounts-secrets.md), [Docker Compose](../Docker/docs/docker-compose.yml)
  - _…and 7 more under `Docker/` — browse the folder._
- **Scripts** (5): [Docker Health Check And Cleanup](../Docker/scripts/docker-health-check-and-cleanup.sh), [Install And Run Container](../Docker/scripts/install-and-run-container.sh), [Install And Run First Container](../Docker/scripts/install-and-run-first-container.sh)
  - _…and 2 more under `Docker/` — browse the folder._
- **Configs** (1): [Multi Service App](../Docker/configs/multi-service-app.yaml)
- **Manifests** (7): [Go Redis Compose Healthchecks](../Docker/manifests/2026-06-28-go-redis-compose-healthchecks.yaml), [App Postgres Healthchecks.compose](../Docker/manifests/app-postgres-healthchecks.compose.yaml), [Go Redis Prometheus Compose](../Docker/manifests/go-redis-prometheus-compose.yaml)
  - _…and 4 more under `Docker/` — browse the folder._
- **Snippets** (2): [Analyze Image Layers](../Docker/snippets/analyze-image-layers.py), [Build Run And Cleanup](../Docker/snippets/2026-08-12-build-run-and-cleanup.py)
- **Notebooks** (3): [Comparing Docker Build Strategies](../Docker/notebooks/comparing-docker-build-strategies.ipynb), [Comparing Docker Networking Drivers](../Docker/notebooks/comparing-docker-networking-drivers.ipynb), [Comparing Compose Swarm Kubernetes Local Orchestration](../Docker/notebooks/comparing-compose-swarm-kubernetes-local-orchestration.ipynb)
- **Dockerfiles** (9): [Main](../Docker/dockerfiles/multi-stage-go-http-server/main.go), [Production Python Web Service](../Docker/dockerfiles/production-python-web-service.Dockerfile), [Production Ready Go HTTP Server](../Docker/dockerfiles/production-ready-go-http-server.Dockerfile)
  - _…and 6 more under `Docker/` — browse the folder._
- **Templates** (12): [Compose](../Docker/templates/multi-service-compose-with-healthchecks/compose.yaml), [Dockerfile](../Docker/templates/multi-service-compose-with-healthchecks/app/Dockerfile), [App](../Docker/templates/multi-service-compose-with-healthchecks/app/app.py)
  - _…and 9 more under `Docker/` — browse the folder._

## Flux CD  ·  8 files

- **Notes** (2): [Flux Quickstart Trip Ups](../FluxCD/notes/2026-09-30-flux-quickstart-trip-ups.md), [Explore Flux CLI Command Surface](../FluxCD/notes/2026-09-19-explore-flux-cli-command-surface.md)
- **Docs** (2): [How I Wired Flux CD With Github For Gitops Deployment](../FluxCD/docs/how-i-wired-flux-cd-with-github-for-gitops-deployment.md), [Flux CD Readme Coverage And Topics Update](../FluxCD/docs/2026-09-20-flux-cd-readme-coverage-and-topics-update.md)
- **Scripts** (2): [Bootstrap Flux On Kind](../FluxCD/scripts/bootstrap-flux-on-kind.sh), [Install Flux CLI And Run Flux Check Pre](../FluxCD/scripts/2026-09-19-install-flux-cli-and-run-flux-check-pre.sh)
- **Configs** (2): [Helmrelease Image Automation](../FluxCD/configs/helmrelease-image-automation.yaml), [Minimal Gitrepository And Kustomization](../FluxCD/configs/2026-09-30-minimal-gitrepository-and-kustomization.yaml)

## GCP  ·  13 files

- **primer:** [Primer GCP](../GCP/notes/0000-primer-gcp.md)
- **Notes** (2): [Gcloud Sdk Quickstart Trip Ups](../GCP/notes/2026-09-20-gcloud-sdk-quickstart-trip-ups.md), [Primer GCP](../GCP/notes/0000-primer-gcp.md)
- **Docs** (1): [GCP Readme Coverage And Topics](../GCP/docs/2026-09-28-gcp-readme-coverage-and-topics.md)
- **Scripts** (5): [Install Gcloud CLI And Configure Creds](../GCP/scripts/2026-08-23-install-gcloud-cli-and-configure-creds.sh), [Launch Vm Firewall And SSH](../GCP/scripts/2026-09-21-launch-vm-firewall-and-ssh.sh), [Build Cloud Run Service Terraform](../GCP/scripts/build-cloud-run-service-terraform.py)
  - _…and 2 more under `GCP/` — browse the folder._
- **Configs** (3): [Instance Template With Startup Script](../GCP/configs/2026-09-21-instance-template-with-startup-script.yaml), [Service Account And IAM Config](../GCP/configs/service-account-and-iam-config.yaml), [Minimal Gcloud Config And Startup Script](../GCP/configs/2026-08-14-minimal-gcloud-config-and-startup-script.yaml)
- **Snippets** (2): [List Compute And Gcs With Gcloud](../GCP/snippets/2026-08-23-list-compute-and-gcs-with-gcloud.sh), [List Compute And Gcs With Gcloud](../GCP/snippets/2026-07-16-list-compute-and-gcs-with-gcloud.sh)

## Git  ·  82 files

- **primer:** [Primer GIT](../Git/notes/0000-primer-git.md)
- **Notes** (6): [Explore GIT CLI](../Git/notes/2026-06-04-explore-git-cli.md), [Install GIT](../Git/notes/2026-06-04-install-git.md), [GIT Branching Tutorial](../Git/notes/2026-06-07-git-branching-tutorial.md)
  - _…and 3 more under `Git/` — browse the folder._
- **Docs** (14): [Regression Test](../Git/docs/scripts/regression-test.sh), [Wiring GIT Hooks Into Pre Commit Workflow](../Git/docs/wiring-git-hooks-into-pre-commit-workflow.md), [Worktree Workflows Parallel Branches](../Git/docs/worktree-workflows-parallel-branches.md)
  - _…and 11 more under `Git/` — browse the folder._
- **Scripts** (13): [Batch GIT OPS](../Git/scripts/batch-git-ops.sh), [Bisect Automation Runner](../Git/scripts/bisect-automation-runner.sh), [Branch Management And Tag Creation](../Git/scripts/branch-management-and-tag-creation.sh)
  - _…and 10 more under `Git/` — browse the folder._
- **Snippets** (1): [First Commit](../Git/snippets/first-commit.sh)
- **Notebooks** (2): [Merge Rebase Squash Comparison](../Git/notebooks/merge-rebase-squash-comparison.ipynb), [Comparing GIT Merge Strategies](../Git/notebooks/comparing-git-merge-strategies.ipynb)
- **Templates** (46): [Install Hooks](../Git/templates/git-workflow-automation/scripts/install-hooks.sh), [Semantic Version](../Git/templates/git-workflow-automation/scripts/semantic-version.sh), [Setup Workflow](../Git/templates/git-workflow-automation/scripts/setup-workflow.sh)
  - _…and 43 more under `Git/` — browse the folder._

## GitHub  ·  56 files

- **primer:** [Primer Github](../GitHub/notes/0000-primer-github.md)
- **Notes** (11): [Primer Already Exists](../GitHub/notes/2026-06-19-primer-already-exists.md), [Gh CLI Quickstart Trip Ups](../GitHub/notes/2026-09-19-gh-cli-quickstart-trip-ups.md), [Explore Github Web And CLI](../GitHub/notes/2026-06-07-explore-github-web-and-cli.md)
  - _…and 8 more under `GitHub/` — browse the folder._
- **Docs** (7): [Document Github Notebooks In Readme](../GitHub/docs/2026-08-22-document-github-notebooks-in-readme.md), [Branch Protection And Required Reviews For CI](../GitHub/docs/branch-protection-and-required-reviews-for-ci.md), [Github Apps Vs Oauth Apps](../GitHub/docs/github-apps-vs-oauth-apps.md)
  - _…and 4 more under `GitHub/` — browse the folder._
- **Scripts** (7): [Create Repo And Pr](../GitHub/scripts/2026-06-12-create-repo-and-pr.sh), [Auth And Profile](../GitHub/scripts/auth-and-profile.sh), [Dependabot Merge Automation](../GitHub/scripts/dependabot-merge-automation.py)
  - _…and 4 more under `GitHub/` — browse the folder._
- **Configs** (7): [Feature Request](../GitHub/configs/dot-github-repository/issue-forms/feature-request.yaml), [Labels](../GitHub/configs/dot-github-repository/labels.yaml), [Stale](../GitHub/configs/dot-github-repository/stale.yml)
  - _…and 4 more under `GitHub/` — browse the folder._
- **Manifests** (1): [Github Environments Deployment Protection](../GitHub/manifests/github-environments-deployment-protection.yaml)
- **Snippets** (3): [List Repos With Python](../GitHub/snippets/list-repos-with-python.py), [Open Pr And Wait For CI](../GitHub/snippets/open-pr-and-wait-for-ci.sh), [Github Issues API](../GitHub/snippets/github-issues-api.py)
- **Notebooks** (2): [Comparing API Approaches Release Automation](../GitHub/notebooks/comparing-api-approaches-release-automation.ipynb), [Analyzing Github Actions Usage Across Org Repos](../GitHub/notebooks/analyzing-github-actions-usage-across-org-repos.ipynb)
- **Dockerfiles** (1): [Self Hosted Runner](../GitHub/dockerfiles/self-hosted-runner.Dockerfile)
- **Templates** (17): [Pull Request Template](../GitHub/templates/github-security-compliance/.github/PULL_REQUEST_TEMPLATE.md), [Dependabot](../GitHub/templates/github-security-compliance/.github/dependabot.yml), [Compliance](../GitHub/templates/github-security-compliance/COMPLIANCE.md)
  - _…and 14 more under `GitHub/` — browse the folder._

## GitHub Actions  ·  26 files

- **primer:** [Primer Github Actions](../GitHub Actions/notes/0000-primer-github-actions.md)
- **Notes** (5): [Following Github Actions Quickstart](../GitHub Actions/notes/2026-06-23-following-github-actions-quickstart.md), [Primer Already Exists](../GitHub Actions/notes/2026-07-13-primer-already-exists.md), [CI](../GitHub Actions/notes/ci.yml)
  - _…and 2 more under `GitHub Actions/` — browse the folder._
- **Docs** (7): [CI](../GitHub Actions/docs/.github/workflows/ci.yml), [Github Actions Quickstart Tripups](../GitHub Actions/docs/2026-08-07-github-actions-quickstart-tripups.md), [Choosing Between Artifacts Cache External Storage](../GitHub Actions/docs/choosing-between-artifacts-cache-external-storage.md)
  - _…and 4 more under `GitHub Actions/` — browse the folder._
- **Scripts** (4): [Install Gh Actions Extension](../GitHub Actions/scripts/2026-07-13-install-gh-actions-extension.sh), [Manage Secrets Across Repos](../GitHub Actions/scripts/manage-secrets-across-repos.py), [Self Hosted Runner Registration Cleanup](../GitHub Actions/scripts/self-hosted-runner-registration-cleanup.sh)
  - _…and 1 more under `GitHub Actions/` — browse the folder._
- **Configs** (5): [First CI Workflow Hello](../GitHub Actions/configs/2026-07-11-first-ci-workflow-hello.yaml), [Hello Workflow](../GitHub Actions/configs/2026-07-13-hello-workflow.yaml), [Matrix Node Workflow](../GitHub Actions/configs/2026-08-07-matrix-node-workflow.yaml)
  - _…and 2 more under `GitHub Actions/` — browse the folder._
- **Snippets** (1): [Trigger Workflow Dispatch Poll Status](../GitHub Actions/snippets/2026-08-15-trigger-workflow-dispatch-poll-status.py)
- **Dockerfiles** (1): [Custom Runner](../GitHub Actions/dockerfiles/custom-runner.Dockerfile)
- **Templates** (3): [Deploy Caller](../GitHub Actions/templates/multi-env-deploy/deploy-caller.yml), [Reusable Deploy](../GitHub Actions/templates/multi-env-deploy/reusable-deploy.yml), [Readme](../GitHub Actions/templates/multi-env-deploy/README.md)

## GitLab CI  ·  26 files

- **primer:** [Primer Gitlab CI CD](../GitLab CI/notes/0000-primer-gitlab-ci-cd.md)
- **Notes** (4): [Primer Gitlab CI CD](../GitLab CI/notes/0000-primer-gitlab-ci-cd.md), [Following Gitlab CI Quickstart](../GitLab CI/notes/2026-06-24-following-gitlab-ci-quickstart.md), [Gitlab CI Runner Variables Artifacts](../GitLab CI/notes/2026-09-19-gitlab-ci-runner-variables-artifacts.md)
  - _…and 1 more under `GitLab CI/` — browse the folder._
- **Docs** (2): [Gitlab CI CD With Kubernetes](../GitLab CI/docs/gitlab-ci-cd-with-kubernetes.md), [Gitlab CI CD Pipeline Library Patterns](../GitLab CI/docs/gitlab-ci-cd-pipeline-library-patterns.md)
- **Scripts** (5): [Run First Local Pipeline](../GitLab CI/scripts/2026-06-24-run-first-local-pipeline.sh), [Local CI Pipeline Validator](../GitLab CI/scripts/2026-09-21-local-ci-pipeline-validator.sh), [Dynamic Child Pipeline](../GitLab CI/scripts/dynamic-child-pipeline.sh)
  - _…and 2 more under `GitLab CI/` — browse the folder._
- **Configs** (5): [Minimal Pipeline Stages Cache Artifacts](../GitLab CI/configs/2026-09-20-minimal-pipeline-stages-cache-artifacts.yaml), [Multi Project Pipeline With Triggers](../GitLab CI/configs/2026-09-22-multi-project-pipeline-with-triggers.yaml), [Gitlab CI Sample App Build Scan Push](../GitLab CI/configs/gitlab-ci-sample-app-build-scan-push.yml)
  - _…and 2 more under `GitLab CI/` — browse the folder._
- **Snippets** (1): [Trigger Pipeline And Poll Jobs](../GitLab CI/snippets/2026-09-20-trigger-pipeline-and-poll-jobs.sh)
- **Dockerfiles** (1): [Gitlab Runner Dind Kaniko](../GitLab CI/dockerfiles/gitlab-runner-dind-kaniko.Dockerfile)
- **Templates** (8): [Kind Runner Bootstrap](../GitLab CI/templates/modular-pipeline-repo/scripts/kind-runner-bootstrap.sh), [Deploy](../GitLab CI/templates/modular-pipeline-repo/.gitlab/ci/deploy.yml), [Helpers](../GitLab CI/templates/modular-pipeline-repo/.gitlab/ci/helpers.sh)
  - _…and 5 more under `GitLab CI/` — browse the folder._

## Grafana  ·  3 files

- **Configs** (3): [Dashboards Provider](../Grafana/configs/dashboards-provider.yaml), [Prometheus Datasource](../Grafana/configs/prometheus-datasource.yaml), [App Overview Dashboard](../Grafana/configs/app-overview-dashboard.json)

## Grafana Cloud  ·  2 files

- **Configs** (2): [Prometheus Remote Write Grafana Cloud](../Grafana Cloud/configs/prometheus-remote-write-grafana-cloud.yaml), [Grafana Cloud Datasource](../Grafana Cloud/configs/grafana-cloud-datasource.yaml)

## Helm  ·  63 files

- **primer:** [Primer Helm](../Helm/notes/0000-primer-helm.md)
- **Notes** (3): [Helm Quickstart Tripups](../Helm/notes/2026-08-07-helm-quickstart-tripups.md), [Values](../Helm/notes/values.yaml), [Primer Helm](../Helm/notes/0000-primer-helm.md)
- **Docs** (6): [Add Helm To Readme Layout And Coverage](../Helm/docs/2026-07-25-add-helm-to-readme-layout-and-coverage.md), [Helm Readme Already Documented](../Helm/docs/2026-07-25-helm-readme-already-documented.md), [Chart Testing Ct Lint](../Helm/docs/chart-testing-ct-lint.md)
  - _…and 3 more under `Helm/` — browse the folder._
- **Scripts** (5): [Demo Web Service Chart](../Helm/scripts/demo-web-service-chart.sh), [Dummy Test](../Helm/scripts/dummy-test.sh), [Helm Dep Validate](../Helm/scripts/helm-dep-validate.go)
  - _…and 2 more under `Helm/` — browse the folder._
- **Configs** (5): [Live Values](../Helm/configs/2026-08-29-live-values.yaml), [Production Deployment Values](../Helm/configs/2026-08-30-production-deployment-values.yaml), [Live Release Values](../Helm/configs/2026-09-02-live-release-values.yaml)
  - _…and 2 more under `Helm/` — browse the folder._
- **Manifests** (15): [Service](../Helm/manifests/redis-chart/templates/service.yaml), [Values](../Helm/manifests/redis-chart/values.yaml), [Deployment](../Helm/manifests/redis-chart/templates/deployment.yaml)
  - _…and 12 more under `Helm/` — browse the folder._
- **Snippets** (1): [Nginx Helm Chart Custom Values](../Helm/snippets/2026-08-11-nginx-helm-chart-custom-values.sh)
- **Notebooks** (1): [Release Lifecycle Drill](../Helm/notebooks/release-lifecycle-drill.ipynb)
- **Templates** (27): [Migrate Job](../Helm/templates/microservice-chart/templates/migrate-job.yaml), [Pdb](../Helm/templates/microservice-chart/templates/pdb.yaml), [Service](../Helm/templates/microservice-chart/templates/service.yaml)
  - _…and 24 more under `Helm/` — browse the folder._

## HashiCorp Vault  ·  1 files

- **Configs** (1): [App Read Only Policy](../Vault/configs/app-read-only-policy.hcl)

## Jenkins  ·  1 files

- **Scripts** (1): [Jenkinsfile](../Jenkins/scripts/Jenkinsfile)

## Kubernetes  ·  63 files

- **primer:** [Primer Kubernetes](../Kubernetes/notes/0000-primer-kubernetes.md)
- **Notes** (9): [Primer Kubernetes](../Kubernetes/notes/0000-primer-kubernetes.md), [Exploring Kubectl](../Kubernetes/notes/2026-06-06-exploring-kubectl.md), [Kubernetes Interactive Tutorial](../Kubernetes/notes/2026-06-08-kubernetes-interactive-tutorial.md)
  - _…and 6 more under `Kubernetes/` — browse the folder._
- **Docs** (5): [Ingress Path Based Routing](../Kubernetes/docs/ingress-path-based-routing.md), [Ingress](../Kubernetes/docs/ingress.yaml), [Integrating Kubernetes With Prometheus](../Kubernetes/docs/integrating-kubernetes-with-prometheus.md)
  - _…and 2 more under `Kubernetes/` — browse the folder._
- **Scripts** (5): [Inject Failure](../Kubernetes/scripts/inject-failure.sh), [Install Kind And First Cluster](../Kubernetes/scripts/install-kind-and-first-cluster.sh), [Pod Lifecycle](../Kubernetes/scripts/pod-lifecycle.sh)
  - _…and 2 more under `Kubernetes/` — browse the folder._
- **Configs** (2): [Incident Runbook](../Kubernetes/configs/incident-runbook.yaml), [Deployment Service Go App With Probes](../Kubernetes/configs/2026-08-12-deployment-service-go-app-with-probes.yaml)
- **Manifests** (6): [Cluster API Bootstrap](../Kubernetes/manifests/cluster-api-bootstrap.yaml), [Deployment Service With Probes Limits](../Kubernetes/manifests/deployment-service-with-probes-limits.yaml), [Go Service Deployment With Probes Hpa](../Kubernetes/manifests/go-service-deployment-with-probes-hpa.yaml)
  - _…and 3 more under `Kubernetes/` — browse the folder._
- **Snippets** (2): [Pod Troubleshoot Shell](../Kubernetes/snippets/pod-troubleshoot-shell.sh), [First Pod And Service With Kubectl](../Kubernetes/snippets/2026-09-18-first-pod-and-service-with-kubectl.sh)
- **Notebooks** (2): [Comparing Kubernetes Workload Types](../Kubernetes/notebooks/comparing-kubernetes-workload-types.ipynb), [Comparing Kubernetes Workload Types](../Kubernetes/notebooks/2026-09-07-comparing-kubernetes-workload-types.ipynb)
- **Templates** (32): [Kustomization](../Kubernetes/templates/kubebuilder-operator-scaffold/config/samples/kustomization.yaml), [Webapp Controller](../Kubernetes/templates/kubebuilder-operator-scaffold/controllers/webapp_controller.go), [Go](../Kubernetes/templates/kubebuilder-operator-scaffold/go.mod)
  - _…and 29 more under `Kubernetes/` — browse the folder._

## OpenTelemetry  ·  2 files

- **Scripts** (1): [Demo App](../OpenTelemetry/scripts/demo-app.py)
- **Configs** (1): [Collector Debug](../OpenTelemetry/configs/collector-debug.yaml)

## OpenTofu  ·  19 files

- **primer:** [Primer Opentofu](../OpenTofu/notes/0000-primer-opentofu.md)
- **Notes** (2): [Opentofu Quickstart Trip Ups](../OpenTofu/notes/2026-08-21-opentofu-quickstart-trip-ups.md), [Primer Opentofu](../OpenTofu/notes/0000-primer-opentofu.md)
- **Docs** (4): [Backup](../OpenTofu/docs/backup.json), [Opentofu Provider Development Custom Provider](../OpenTofu/docs/opentofu-provider-development-custom-provider.md), [Remote State S3 Backend Workspace Isolation](../OpenTofu/docs/remote-state-s3-backend-workspace-isolation.md)
  - _…and 1 more under `OpenTofu/` — browse the folder._
- **Scripts** (3): [S3 Dynamodb Remote State Bootstrap](../OpenTofu/scripts/s3-dynamodb-remote-state-bootstrap.sh), [Tofu Plan Apply With Policy Checks](../OpenTofu/scripts/tofu-plan-apply-with-policy-checks.sh), [Install Opentofu And Verify](../OpenTofu/scripts/2026-07-18-install-opentofu-and-verify.sh)
- **Configs** (2): [Minimal Local Backend](../OpenTofu/configs/2026-08-25-minimal-local-backend.hcl), [Minimal Local Config](../OpenTofu/configs/2026-07-18-minimal-local-config.tf)
- **Notebooks** (2): [Comparing Opentofu And Terraform State Management](../OpenTofu/notebooks/comparing-opentofu-and-terraform-state-management.ipynb), [Comparing Opentofu And Terraform AWS Provisioning](../OpenTofu/notebooks/comparing-opentofu-and-terraform-aws-provisioning.ipynb)
- **Templates** (6): [Main](../OpenTofu/templates/aws-reusable-module/examples/basic/main.tf), [Main](../OpenTofu/templates/aws-reusable-module/main.tf), [Outputs](../OpenTofu/templates/aws-reusable-module/outputs.tf)
  - _…and 3 more under `OpenTofu/` — browse the folder._

## Prometheus  ·  36 files

- **primer:** [Primer Prometheus](../Prometheus/notes/0000-primer-prometheus.md)
- **Notes** (2): [Prometheus Getting Started Trip Ups](../Prometheus/notes/2026-09-05-prometheus-getting-started-trip-ups.md), [Primer Prometheus](../Prometheus/notes/0000-primer-prometheus.md)
- **Docs** (3): [Prometheus Kubernetes Integration](../Prometheus/docs/prometheus-kubernetes-integration.md), [Prometheus Recording Rules And Alert Reference](../Prometheus/docs/prometheus-recording-rules-and-alert-reference.md), [Alertmanager Pagerduty Oncall Rotations](../Prometheus/docs/alertmanager-pagerduty-oncall-rotations.md)
- **Scripts** (5): [Custom App Exporter](../Prometheus/scripts/custom-app-exporter.py), [Custom App Metrics Collector](../Prometheus/scripts/custom-app-metrics-collector.go), [Custom Metrics Service](../Prometheus/scripts/custom-metrics-service.py)
  - _…and 2 more under `Prometheus/` — browse the folder._
- **Configs** (5): [Minimal Container Monitoring Config](../Prometheus/configs/2026-09-05-minimal-container-monitoring-config.yml), [Production Prometheus](../Prometheus/configs/production-prometheus.yml), [Prometheus Scrape Config And Remote Write Tuning](../Prometheus/configs/prometheus-scrape-config-and-remote-write-tuning.yaml)
  - _…and 2 more under `Prometheus/` — browse the folder._
- **Manifests** (1): [Production Prometheus Ha](../Prometheus/manifests/production-prometheus-ha.yaml)
- **Snippets** (1): [Promql Target Health Check](../Prometheus/snippets/2026-09-05-promql-target-health-check.sh)
- **Notebooks** (1): [Querying Prometheus With Promql Step Through](../Prometheus/notebooks/querying-prometheus-with-promql-step-through.ipynb)
- **Templates** (18): [Validate Rules](../Prometheus/templates/prometheus-project-scaffold/scripts/validate-rules.sh), [Recording](../Prometheus/templates/prometheus-project-scaffold/rules/recording.yml), [Validate Config](../Prometheus/templates/prometheus-project-scaffold/scripts/validate-config.sh)
  - _…and 15 more under `Prometheus/` — browse the folder._

## Pulumi  ·  6 files

- **Templates** (6): [Pulumi.prod](../Pulumi/templates/pulumi-python-project-scaffold/Pulumi.prod.yaml), [Pulumi](../Pulumi/templates/pulumi-python-project-scaffold/Pulumi.yaml), [Readme](../Pulumi/templates/pulumi-python-project-scaffold/README.md)
  - _…and 3 more under `Pulumi/` — browse the folder._

## Terraform  ·  58 files

- **primer:** [Primer Terraform](../Terraform/notes/0000-primer-terraform.md)
- **Notes** (6): [Exploring Terraform CLI](../Terraform/notes/2026-06-06-exploring-terraform-cli.md), [Terraform Getting Started](../Terraform/notes/2026-06-10-terraform-getting-started.md), [Following Provider Tutorial](../Terraform/notes/2026-06-24-following-provider-tutorial.md)
  - _…and 3 more under `Terraform/` — browse the folder._
- **Docs** (7): [Coverage Correction](../Terraform/docs/2026-09-17-coverage-correction.md), [How I Wired Terraform Workspaces And Remote State Locking](../Terraform/docs/how-i-wired-terraform-workspaces-and-remote-state-locking.md), [Terraform 1 9 Migration Guide](../Terraform/docs/terraform-1-9-migration-guide.md)
  - _…and 4 more under `Terraform/` — browse the folder._
- **Scripts** (4): [Generate Ansible Inventory From Terraform State](../Terraform/scripts/generate-ansible-inventory-from-terraform-state.py), [Install And Init](../Terraform/scripts/install-and-init.sh), [Validate Provider Schema](../Terraform/scripts/validate-provider-schema.go)
  - _…and 1 more under `Terraform/` — browse the folder._
- **Configs** (10): [Main](../Terraform/configs/reusable-s3-module/examples/basic/main.tf), [Main](../Terraform/configs/reusable-s3-module/main.tf), [Outputs](../Terraform/configs/reusable-s3-module/outputs.tf)
  - _…and 7 more under `Terraform/` — browse the folder._
- **Manifests** (2): [Simple EC2 App](../Terraform/manifests/simple-ec2-app.tf), [Reusable VPC Module](../Terraform/manifests/reusable-vpc-module.hcl)
- **Snippets** (3): [Terraform CLI Exploration](../Terraform/snippets/2026-09-04-terraform-cli-exploration.sh), [Reusable Module For Each Validation](../Terraform/snippets/reusable-module-for-each-validation.hcl), [Scaffold S3 Bucket Module Remote State](../Terraform/snippets/2026-08-17-scaffold-s3-bucket-module-remote-state.sh)
- **Notebooks** (2): [Comparing Terraform Vs Opentofu](../Terraform/notebooks/comparing-terraform-vs-opentofu.ipynb), [Comparing For Each Vs Count](../Terraform/notebooks/2026-07-02-comparing-for-each-vs-count.ipynb)
- **Templates** (24): [Outputs](../Terraform/templates/terraform-module-registry-publishing/examples/basic/outputs.tf), [Variables](../Terraform/templates/terraform-module-registry-publishing/examples/basic/variables.tf), [Main](../Terraform/templates/terraform-module-registry-publishing/main.tf)
  - _…and 21 more under `Terraform/` — browse the folder._

## Trivy  ·  17 files

- **primer:** [Primer Trivy](../Trivy/notes/0000-primer-trivy.md)
- **Notes** (5): [Exploring Trivy CLI](../Trivy/notes/2026-06-25-exploring-trivy-cli.md), [Trivy Quickstart Trip Ups](../Trivy/notes/2026-08-14-trivy-quickstart-trip-ups.md), [Trivy Quickstart Trip Ups](../Trivy/notes/2026-08-29-trivy-quickstart-trip-ups.md)
  - _…and 2 more under `Trivy/` — browse the folder._
- **Docs** (2): [Trivy Sbom Generation And Vulnerability Reporting](../Trivy/docs/trivy-sbom-generation-and-vulnerability-reporting.md), [Choosing Scan Modes And Pipeline Wiring](../Trivy/docs/choosing-scan-modes-and-pipeline-wiring.md)
- **Scripts** (5): [Install Trivy And Scan Filesystem](../Trivy/scripts/2026-07-12-install-trivy-and-scan-filesystem.sh), [Scan Images From File Consolidated Sarif](../Trivy/scripts/scan-images-from-file-consolidated-sarif.sh), [Trivy Fs Repo Scan Workflow](../Trivy/scripts/trivy-fs-repo-scan-workflow.sh)
  - _…and 2 more under `Trivy/` — browse the folder._
- **Configs** (3): [Trivy Config With Scan Policies](../Trivy/configs/2026-08-27-trivy-config-with-scan-policies.yaml), [Trivy Operator Admission Control](../Trivy/configs/trivy-operator-admission-control.yaml), [Trivy Config](../Trivy/configs/2026-08-12-trivy-config.yaml)
- **Snippets** (2): [Scan Image Fail Critical Cves](../Trivy/snippets/2026-08-16-scan-image-fail-critical-cves.py), [Trivy Python Wrapper](../Trivy/snippets/2026-07-12-trivy-python-wrapper.py)

