# Topics

> A map of what's here. For a beginner-to-advanced reading order, see [learning-path.md](learning-path.md).

## AWS  ·  25 files

- **primer:** [AWS CLI — quick primer](../AWS/notes/0000-primer-aws.md)
- **Notes** (2): [AWS primer already exists](../AWS/notes/2026-07-13-primer-already-exists.md), [AWS CLI — quick primer](../AWS/notes/0000-primer-aws.md)
- **Docs** (2): [IAM cross-account roles with least privilege](../AWS/docs/iam-cross-account-roles-least-privilege.md), [IAM policy walkthrough: scoping least-privilege for a small app stack](../AWS/docs/iam-policy-least-privilege-walkthrough.md)
- **Snippets** (3): [2026-08-16-list-and-tag-ec2-instances.sh](../AWS/snippets/2026-08-16-list-and-tag-ec2-instances.sh), [2026-09-21-create-s3-bucket-and-upload-object.py](../AWS/snippets/2026-09-21-create-s3-bucket-and-upload-object.py), [2026-08-12-list-ec2-and-s3.sh](../AWS/snippets/2026-08-12-list-ec2-and-s3.sh)
- **Scripts** (7): [2026-07-12-install-aws-cli-v2-and-configure.sh](../AWS/scripts/2026-07-12-install-aws-cli-v2-and-configure.sh), [2026-08-14-aws-cli-quickstart-walkthrough.sh](../AWS/scripts/2026-08-14-aws-cli-quickstart-walkthrough.sh), [2026-08-13-install-aws-cli-v2-and-configure-app-default.sh](../AWS/scripts/2026-08-13-install-aws-cli-v2-and-configure-app-default.sh)  
  - _…and 4 more under `AWS/` — browse the folder._
- **Configs** (3): [ecs-service-deployment-blue-green.yaml](../AWS/configs/ecs-service-deployment-blue-green.yaml), [2026-07-12-minimal-aws-config.ini](../AWS/configs/2026-07-12-minimal-aws-config.ini), [2026-07-13-minimal-aws-config.ini](../AWS/configs/2026-07-13-minimal-aws-config.ini)
- **Notebooks** (1): [comparing-deployment-approaches-boto3-cloudformation-cdk.ipynb](../AWS/notebooks/comparing-deployment-approaches-boto3-cloudformation-cdk.ipynb)
- **Templates** (7): [template.yaml](../AWS/templates/cloudformation-multi-account-stack-set/template.yaml), [cloudformation-multi-account-stack-set](../AWS/templates/cloudformation-multi-account-stack-set/README.md), [deploy.sh](../AWS/templates/cloudformation-multi-account-stack-set/examples/deploy.sh)  
  - _…and 4 more under `AWS/` — browse the folder._

## Ansible  ·  114 files

- **primer:** [Ansible — quick primer](../Ansible/notes/0000-primer-ansible.md)
- **Notes** (10): [What tripped me up running my first Ansible playbook](../Ansible/notes/2026-06-13-ansible-playbook-troubleshooting.md), [Ansible — quick primer](../Ansible/notes/0000-primer-ansible.md), [Exploring Ansible CLI](../Ansible/notes/2026-06-06-exploring-ansible-cli.md)  
  - _…and 7 more under `Ansible/` — browse the folder._
- **Docs** (7): [Ansible over Terraform local-exec for post-provisioning tasks](../Ansible/docs/ansible-over-terraform-local-exec.md), [Ansible 14 and ansible-core 2.21 migration guide](../Ansible/docs/ansible-14-core-2-21-migration-guide.md), [Integrating Ansible with Network Devices](../Ansible/docs/integrating-ansible-with-network-devices.md)  
  - _…and 4 more under `Ansible/` — browse the folder._
- **Snippets** (2): [nginx-playbook.yaml](../Ansible/snippets/nginx-playbook.yaml), [2026-08-12-lint-ansible-playbook.py](../Ansible/snippets/2026-08-12-lint-ansible-playbook.py)
- **Scripts** (4): [scan-ansible-antipatterns.py](../Ansible/scripts/scan-ansible-antipatterns.py), [install-and-first-adhoc.sh](../Ansible/scripts/install-and-first-adhoc.sh), [2026-07-19-install-ansible-and-explore-modules.sh](../Ansible/scripts/2026-07-19-install-ansible-and-explore-modules.sh)  
  - _…and 1 more under `Ansible/` — browse the folder._
- **Configs** (10): [2026-07-19-nginx-phpfpm-ufw-ubuntu.yaml](../Ansible/configs/2026-07-19-nginx-phpfpm-ufw-ubuntu.yaml), [docker-lifecycle-playbook.yml](../Ansible/configs/docker-lifecycle-playbook.yml), [2026-07-19-first-inventory-and-ping-playbook.yaml](../Ansible/configs/2026-07-19-first-inventory-and-ping-playbook.yaml)  
  - _…and 7 more under `Ansible/` — browse the folder._
- **Manifests** (10): [playbook-migration.yaml](../ans/manifests/playbook-migration.yaml), [multi-server-deployment.yaml](../Ansible/manifests/multi-server-deployment.yaml), [ansible-playbook-migration.yaml](../Ansible/manifests/ansible-playbook-migration.yaml)  
  - _…and 7 more under `Ansible/` — browse the folder._
- **Notebooks** (2): [comparing-execution-patterns-block-rescue-serial.ipynb](../Ansible/notebooks/comparing-execution-patterns-block-rescue-serial.ipynb), [ansible-variable-precedence.ipynb](../Ansible/notebooks/ansible-variable-precedence.ipynb)
- **Dockerfiles** (1): [ansible-control-node.Dockerfile](../Ansible/dockerfiles/ansible-control-node.Dockerfile)
- **Templates** (68): [nginx-default.conf.j2](../Ansible/templates/nginx-default.conf.j2), [ansible.cfg](../Ansible/templates/ansible-role/ansible.cfg), [site.yml](../Ansible/templates/ansible-role/site.yml)  
  - _…and 65 more under `Ansible/` — browse the folder._

## ArgoCD  ·  27 files

- **primer:** [ArgoCD — quick primer](../ArgoCD/notes/0000-primer-argocd.md)
- **Notes** (3): [install.yaml](../ArgoCD/notes/install.yaml), [ArgoCD quickstart — what tripped me up](../ArgoCD/notes/2026-08-11-argocd-quickstart.md), [ArgoCD — quick primer](../ArgoCD/notes/0000-primer-argocd.md)
- **Docs** (2): [Argo CD with HashiCorp Vault and External Secrets: keeping secrets out of Git, plus RBAC, notification and webhook patterns that hold up in production](../ArgoCD/docs/argocd-vault-external-secrets.md), [How I wired ArgoCD with GitHub for GitOps deployment](../ArgoCD/docs/how-i-wired-argocd-with-github-for-gitops-deployment.md)
- **Snippets** (1): [2026-09-09-sync-app-and-verify-health.sh](../ArgoCD/snippets/2026-09-09-sync-app-and-verify-health.sh)
- **Scripts** (3): [2026-07-23-install-argocd-and-access-ui.sh](../ArgoCD/scripts/2026-07-23-install-argocd-and-access-ui.sh), [argocd-application-helper.py](../ArgoCD/scripts/argocd-application-helper.py), [build-argocd-application-from-scratch.sh](../ArgoCD/scripts/build-argocd-application-from-scratch.sh)
- **Configs** (3): [2026-08-11-guestbook-applicationset.yaml](../ArgoCD/configs/2026-08-11-guestbook-applicationset.yaml), [2026-07-23-first-application-manifest.yaml](../ArgoCD/configs/2026-07-23-first-application-manifest.yaml), [guestbook-applicationset-multi-cluster.yaml](../ArgoCD/configs/guestbook-applicationset-multi-cluster.yaml)
- **Manifests** (2): [multi-cluster-fleet-applicationset.yaml](../ArgoCD/manifests/multi-cluster-fleet-applicationset.yaml), [deployment.yaml](../ArgoCD/manifests/guestbook/deployment.yaml)
- **Templates** (13): [Multi-Cluster Argo CD GitOps Repository Template](../ArgoCD/templates/multi-cluster-gitops-repo/README.md), [bootstrap-kind.sh](../ArgoCD/templates/multi-cluster-gitops-repo/bootstrap-kind.sh), [matrix-generator.yaml](../ArgoCD/templates/multi-cluster-gitops-repo/applicationset/matrix-generator.yaml)  
  - _…and 10 more under `ArgoCD/` — browse the folder._

## Azure  ·  28 files

- **primer:** [Azure CLI — quick primer](../Azure/notes/0000-primer-azure.md)
- **Notes** (4): [Azure CLI quickstart — what tripped me up](../Azure/notes/2026-08-16-azure-cli-quickstart-trip-ups.md), [First Azure CLI login + resource list](../Azure/notes/2026-09-18-first-login-and-resource-list.md), [Azure CLI — quick primer](../Azure/notes/0000-primer-azure.md)  
  - _…and 1 more under `Azure/` — browse the folder._
- **Docs** (2): [Azure DevOps pipeline integration with Bicep deployments](../Azure/docs/azure-devops-pipeline-bicep-integration.md), [Comparing Azure CLI, Bicep, and the Python SDK for provisioning a small app stack](../Azure/docs/comparing-azure-cli-bicep-python-sdk.md)
- **Snippets** (3): [2026-09-16-create-vnet-nsg-and-linux-vm.sh](../Azure/snippets/2026-09-16-create-vnet-nsg-and-linux-vm.sh), [2026-07-13-create-resource-group-and-list-regions.sh](../Azure/snippets/2026-07-13-create-resource-group-and-list-regions.sh), [2026-08-23-create-resource-group-and-list-regions.sh](../Azure/snippets/2026-08-23-create-resource-group-and-list-regions.sh)
- **Scripts** (5): [resource-group-cleanup.sh](../Azure/scripts/resource-group-cleanup.sh), [2026-08-17-provision-resource-group-and-storage-account.sh](../Azure/scripts/2026-08-17-provision-resource-group-and-storage-account.sh), [azure-vm-scale-set-autoscaling.sh](../Azure/scripts/azure-vm-scale-set-autoscaling.sh)  
  - _…and 2 more under `Azure/` — browse the folder._
- **Configs** (2): [container-apps-microservices.yaml](../Azure/configs/container-apps-microservices.yaml), [azure-key-vault-access-policy.json](../az/configs/azure-key-vault-access-policy.json)
- **Manifests** (2): [production-aks-cluster.bicep](../Azure/manifests/production-aks-cluster.bicep), [container-apps-multi-service-deployment.yaml](../az/manifests/container-apps-multi-service-deployment.yaml)
- **Templates** (10): [main.bicep](../Azure/templates/aks-cluster-with-addons/main.bicep), [aks-cluster-with-addons](../Azure/templates/aks-cluster-with-addons/README.md), [deploy.sh](../Azure/templates/aks-cluster-with-addons/examples/deploy.sh)  
  - _…and 7 more under `Azure/` — browse the folder._

## Docker  ·  58 files

- **primer:** [Docker — quick primer](../Docker/notes/0000-primer-docker.md)
- **Notes** (6): [Docker Get Started tutorial — what tripped me up](../Docker/notes/2026-08-12-docker-tutorial-tripups.md), [Exploring Docker CLI](../Docker/notes/2026-06-05-explore-docker-cli.md), [Exploring the Docker CLI — images, containers, and Docker Hub](../Docker/notes/2026-06-06-exploring-docker-cli.md)  
  - _…and 3 more under `Docker/` — browse the folder._
- **Docs** (11): [Docker production hardening runbook](../docker/docs/docker-production-hardening-runbook.md), [docker-compose.yml](../Docker/docs/docker-compose.yml), [Docker build --mount vs COPY for dependency caching in multi-stage builds](../Docker/docs/docker-build-mount-vs-copy-caching.md)  
  - _…and 8 more under `Docker/` — browse the folder._
- **Snippets** (2): [2026-08-12-build-run-and-cleanup.py](../Docker/snippets/2026-08-12-build-run-and-cleanup.py), [analyze-image-layers.py](../Docker/snippets/analyze-image-layers.py)
- **Scripts** (5): [install-and-run-first-container.sh](../Docker/scripts/install-and-run-first-container.sh), [install-and-run-container.sh](../Docker/scripts/install-and-run-container.sh), [2026-06-12-compose-multi-service.sh](../Docker/scripts/2026-06-12-compose-multi-service.sh)  
  - _…and 2 more under `Docker/` — browse the folder._
- **Configs** (1): [multi-service-app.yaml](../Docker/configs/multi-service-app.yaml)
- **Manifests** (9): [docker-compose-multi-stage.yaml](../docker/manifests/docker-compose-multi-stage.yaml), [production-docker-deployment-with-ha.yaml](../docker/manifests/production-docker-deployment-with-ha.yaml), [2026-06-13-web-db-compose.yaml](../Docker/manifests/2026-06-13-web-db-compose.yaml)  
  - _…and 6 more under `Docker/` — browse the folder._
- **Notebooks** (3): [comparing-docker-networking-drivers.ipynb](../Docker/notebooks/comparing-docker-networking-drivers.ipynb), [comparing-docker-build-strategies.ipynb](../Docker/notebooks/comparing-docker-build-strategies.ipynb), [comparing-compose-swarm-kubernetes-local-orchestration.ipynb](../Docker/notebooks/comparing-compose-swarm-kubernetes-local-orchestration.ipynb)
- **Dockerfiles** (9): [simple-go-server.Dockerfile](../Docker/dockerfiles/simple-go-server.Dockerfile), [multi-stage-go-http-server.Dockerfile](../Docker/dockerfiles/multi-stage-go-http-server.Dockerfile), [build-and-run-first.Dockerfile](../Docker/dockerfiles/build-and-run-first.Dockerfile)  
  - _…and 6 more under `Docker/` — browse the folder._
- **Templates** (12): [.env.example](../Docker/templates/multi-service-compose-with-healthchecks/.env.example), [Multi-Service Compose Scaffold with Health Checks](../Docker/templates/multi-service-compose-with-healthchecks/README.md), [compose.yaml](../Docker/templates/multi-service-compose-with-healthchecks/compose.yaml)  
  - _…and 9 more under `Docker/` — browse the folder._

## Flux CD  ·  8 files

- **primer:** [Flux quickstart, and what tripped me up](../FluxCD/notes/2026-09-30-flux-quickstart-trip-ups.md)
- **Notes** (2): [Flux quickstart, and what tripped me up](../FluxCD/notes/2026-09-30-flux-quickstart-trip-ups.md), [Exploring the Flux CLI command surface](../FluxCD/notes/2026-09-19-explore-flux-cli-command-surface.md)
- **Docs** (2): [Flux CD: README Coverage table and topics.md update](../FluxCD/docs/2026-09-20-flux-cd-readme-coverage-and-topics-update.md), [Wiring Flux CD with GitHub for GitOps Deployment](../FluxCD/docs/how-i-wired-flux-cd-with-github-for-gitops-deployment.md)
- **Scripts** (2): [bootstrap-flux-on-kind.sh](../FluxCD/scripts/bootstrap-flux-on-kind.sh), [2026-09-19-install-flux-cli-and-run-flux-check-pre.sh](../FluxCD/scripts/2026-09-19-install-flux-cli-and-run-flux-check-pre.sh)
- **Configs** (2): [helmrelease-image-automation.yaml](../FluxCD/configs/helmrelease-image-automation.yaml), [2026-09-30-minimal-gitrepository-and-kustomization.yaml](../FluxCD/configs/2026-09-30-minimal-gitrepository-and-kustomization.yaml)

## GCP  ·  15 files

- **primer:** [Google Cloud SDK — quick primer](../GCP/notes/0000-primer-gcp.md)
- **Notes** (2): [Following the gcloud quickstart — what tripped me up](../GCP/notes/2026-09-20-gcloud-sdk-quickstart-trip-ups.md), [Google Cloud SDK — quick primer](../GCP/notes/0000-primer-gcp.md)
- **Docs** (1): [GCP/ coverage note — 2026-09-28](../GCP/docs/2026-09-28-gcp-readme-coverage-and-topics.md)
- **Snippets** (2): [2026-08-23-list-compute-and-gcs-with-gcloud.sh](../GCP/snippets/2026-08-23-list-compute-and-gcs-with-gcloud.sh), [2026-07-16-list-compute-and-gcs-with-gcloud.sh](../GCP/snippets/2026-07-16-list-compute-and-gcs-with-gcloud.sh)
- **Scripts** (6): [2026-09-21-launch-vm-firewall-and-ssh.sh](../GCP/scripts/2026-09-21-launch-vm-firewall-and-ssh.sh), [2026-08-23-install-gcloud-cli-and-configure-creds.sh](../GCP/scripts/2026-08-23-install-gcloud-cli-and-configure-creds.sh), [build-cloud-run-service-terraform.py](../GCP/scripts/build-cloud-run-service-terraform.py)  
  - _…and 3 more under `GCP/` — browse the folder._
- **Configs** (4): [2026-09-21-instance-template-with-startup-script.yaml](../GCP/configs/2026-09-21-instance-template-with-startup-script.yaml), [service-account-and-iam-config.yaml](../GCP/configs/service-account-and-iam-config.yaml), [2026-08-14-minimal-gcloud-config-and-startup-script.yaml](../GCP/configs/2026-08-14-minimal-gcloud-config-and-startup-script.yaml)  
  - _…and 1 more under `GCP/` — browse the folder._

## Git  ·  85 files

- **primer:** [Git — quick primer](../Git/notes/0000-primer-git.md)
- **Notes** (6): [Exploring the Git CLI — init, add, commit, log](../Git/notes/2026-06-04-explore-git-cli.md), [Installing Git — first try](../Git/notes/2026-06-04-install-git.md), [Git branching tutorial — what tripped me up](../Git/notes/2026-08-11-git-branching-tutorial.md)  
  - _…and 3 more under `Git/` — browse the folder._
- **Docs** (15): [git/ folder README coverage](../Git/docs/2026-08-04-git-folder-readme-coverage.md), [Document Git/docs/ folder in README Layout](../Git/docs/2026-08-22-document-git-docs-folder-in-readme.md), [Git worktrees for parallel feature development](../Git/docs/git-worktrees-parallel-feature-development-setup-workflow-gotchas.md)  
  - _…and 12 more under `Git/` — browse the folder._
- **Snippets** (1): [first-commit.sh](../Git/snippets/first-commit.sh)
- **Scripts** (14): [changelog-from-conventional-commits.py](../Git/scripts/changelog-from-conventional-commits.py), [minimal-branching-workflow.sh](../Git/scripts/minimal-branching-workflow.sh), [squash-wip-commits.sh](../Git/scripts/squash-wip-commits.sh)  
  - _…and 11 more under `Git/` — browse the folder._
- **Notebooks** (3): [comparing-git-merge-strategies.ipynb](../Git/notebooks/comparing-git-merge-strategies.ipynb), [merge-rebase-squash-comparison.ipynb](../Git/notebooks/merge-rebase-squash-comparison.ipynb), [merge-rebase-squash-comparison.ipynb](../git/notebooks/merge-rebase-squash-comparison.ipynb)
- **Templates** (46): [pre-rebase](../Git/templates/git-hooks/pre-rebase), [post-commit](../Git/templates/git-hooks/post-commit), [post-checkout](../Git/templates/git-hooks/post-checkout)  
  - _…and 43 more under `Git/` — browse the folder._

## GitHub  ·  56 files

- **primer:** [GitHub — quick primer](../GitHub/notes/0000-primer-github.md)
- **Notes** (11): [Following the GitHub CLI quickstart](../GitHub/notes/2026-06-11-following-github-cli-quickstart.md), [Repos, issues, and PRs — first look](../GitHub/notes/2026-06-10-repos-issues-and-prs.md), [Exploring the GitHub web UI — profile, repo creation, and issues](../GitHub/notes/2026-06-15-explore-github-web-ui.md)  
  - _…and 8 more under `GitHub/` — browse the folder._
- **Docs** (7): [GitHub release automation: tags, milestones, and Releases end-to-end](../GitHub/docs/release-automation-tags-milestones-and-releases-end-to-end.md), [How I set up branch protection rules and required reviews for CI](../GitHub/docs/branch-protection-and-required-reviews-for-ci.md), [protection.json](../GitHub/docs/protection.json)  
  - _…and 4 more under `GitHub/` — browse the folder._
- **Snippets** (3): [list-repos-with-python.py](../GitHub/snippets/list-repos-with-python.py), [github-issues-api.py](../GitHub/snippets/github-issues-api.py), [open-pr-and-wait-for-ci.sh](../GitHub/snippets/open-pr-and-wait-for-ci.sh)
- **Scripts** (7): [tried-auth-and-profile.sh](../GitHub/scripts/tried-auth-and-profile.sh), [2026-06-10-auth-and-explore-profile.sh](../GitHub/scripts/2026-06-10-auth-and-explore-profile.sh), [tried-commenting-on-first-issue.sh](../GitHub/scripts/tried-commenting-on-first-issue.sh)  
  - _…and 4 more under `GitHub/` — browse the folder._
- **Configs** (7): [issue-templates-and-labels.yaml](../GitHub/configs/issue-templates-and-labels.yaml), [2026-08-22-pr-checker-workflow.yaml](../GitHub/configs/2026-08-22-pr-checker-workflow.yaml), [labels.yaml](../GitHub/configs/dot-github-repository/labels.yaml)  
  - _…and 4 more under `GitHub/` — browse the folder._
- **Manifests** (1): [github-environments-deployment-protection.yaml](../GitHub/manifests/github-environments-deployment-protection.yaml)
- **Notebooks** (2): [comparing-api-approaches-release-automation.ipynb](../GitHub/notebooks/comparing-api-approaches-release-automation.ipynb), [analyzing-github-actions-usage-across-org-repos.ipynb](../GitHub/notebooks/analyzing-github-actions-usage-across-org-repos.ipynb)
- **Dockerfiles** (1): [self-hosted-runner.Dockerfile](../GitHub/dockerfiles/self-hosted-runner.Dockerfile)
- **Templates** (17): [Compliance Checklist](../GitHub/templates/github-security-compliance/COMPLIANCE.md), [Security Policy](../GitHub/templates/github-security-compliance/SECURITY.md), [GitHub Repository Security & Compliance Template](../GitHub/templates/github-security-compliance/README.md)  
  - _…and 14 more under `GitHub/` — browse the folder._

## GitHub Actions  ·  26 files

- **primer:** [GitHub Actions — quick primer](../GitHub Actions/notes/0000-primer-github-actions.md)
- **Notes** (5): [GitHub Actions quickstart — what tripped me up](../GitHub Actions/notes/2026-06-23-following-github-actions-quickstart.md), [ci.yml](../GitHub Actions/notes/ci.yml), [GitHub Actions primer already exists](../GitHub Actions/notes/2026-07-13-primer-already-exists.md)  
  - _…and 2 more under `GitHub Actions/` — browse the folder._
- **Docs** (7): [Choosing between artifacts, cache, and external storage for build outputs in GitHub Actions](../GitHub Actions/docs/choosing-between-artifacts-cache-external-storage.md), [ci.yml](../GitHub Actions/docs/ci.yml), [GitHub Actions quickstart — what tripped me up](../GitHub Actions/docs/2026-08-07-github-actions-quickstart-tripups.md)  
  - _…and 4 more under `GitHub Actions/` — browse the folder._
- **Snippets** (1): [2026-08-15-trigger-workflow-dispatch-poll-status.py](../GitHub Actions/snippets/2026-08-15-trigger-workflow-dispatch-poll-status.py)
- **Scripts** (4): [2026-07-13-install-gh-actions-extension.sh](../GitHub Actions/scripts/2026-07-13-install-gh-actions-extension.sh), [manage-secrets-across-repos.py](../GitHub Actions/scripts/manage-secrets-across-repos.py), [self-hosted-runner-registration-cleanup.sh](../GitHub Actions/scripts/self-hosted-runner-registration-cleanup.sh)  
  - _…and 1 more under `GitHub Actions/` — browse the folder._
- **Configs** (5): [2026-06-23-first-ci-workflow-with-env-and-secrets.yaml](../GitHub Actions/configs/2026-06-23-first-ci-workflow-with-env-and-secrets.yaml), [2026-07-11-first-ci-workflow-hello.yaml](../GitHub Actions/configs/2026-07-11-first-ci-workflow-hello.yaml), [reusable-deployment-workflow-environment-gates-approval.yaml](../GitHub Actions/configs/reusable-deployment-workflow-environment-gates-approval.yaml)  
  - _…and 2 more under `GitHub Actions/` — browse the folder._
- **Dockerfiles** (1): [custom-runner.Dockerfile](../GitHub Actions/dockerfiles/custom-runner.Dockerfile)
- **Templates** (3): [deploy-caller.yml](../GitHub Actions/templates/multi-env-deploy/deploy-caller.yml), [Multi-environment deploy template](../GitHub Actions/templates/multi-env-deploy/README.md), [reusable-deploy.yml](../GitHub Actions/templates/multi-env-deploy/reusable-deploy.yml)

## GitLab CI  ·  26 files

- **primer:** [GitLab CI/CD — quick primer](../GitLab CI/notes/0000-primer-gitlab-ci-cd.md)
- **Notes** (4): [.gitlab-ci.yml](../GitLab CI/notes/.gitlab-ci.yml), [Following the GitLab CI/CD quickstart](../GitLab CI/notes/2026-06-24-following-gitlab-ci-quickstart.md), [GitLab CI/CD — quick primer](../GitLab CI/notes/0000-primer-gitlab-ci-cd.md)  
  - _…and 1 more under `GitLab CI/` — browse the folder._
- **Docs** (2): [GitLab CI/CD pipeline library patterns](../GitLab CI/docs/gitlab-ci-cd-pipeline-library-patterns.md), [GitLab CI/CD with Kubernetes — end-to-end walkthrough](../GitLab CI/docs/gitlab-ci-cd-with-kubernetes.md)
- **Snippets** (1): [2026-09-20-trigger-pipeline-and-poll-jobs.sh](../GitLab CI/snippets/2026-09-20-trigger-pipeline-and-poll-jobs.sh)
- **Scripts** (5): [2026-06-22-install-runner-and-register.sh](../GitLab CI/scripts/2026-06-22-install-runner-and-register.sh), [dynamic-child-pipeline.sh](../GitLab CI/scripts/dynamic-child-pipeline.sh), [2026-06-24-run-first-local-pipeline.sh](../GitLab CI/scripts/2026-06-24-run-first-local-pipeline.sh)  
  - _…and 2 more under `GitLab CI/` — browse the folder._
- **Configs** (5): [2026-09-22-multi-project-pipeline-with-triggers.yaml](../GitLab CI/configs/2026-09-22-multi-project-pipeline-with-triggers.yaml), [minimal-gitlab-ci-docker-build-deploy-kubernetes.yaml](../GitLab CI/configs/minimal-gitlab-ci-docker-build-deploy-kubernetes.yaml), [gitlab-ci-sample-app-build-scan-push.yml](../GitLab CI/configs/gitlab-ci-sample-app-build-scan-push.yml)  
  - _…and 2 more under `GitLab CI/` — browse the folder._
- **Dockerfiles** (1): [gitlab-runner-dind-kaniko.Dockerfile](../GitLab CI/dockerfiles/gitlab-runner-dind-kaniko.Dockerfile)
- **Templates** (8): [.gitlab-ci.yml](../GitLab CI/templates/modular-pipeline-repo/.gitlab-ci.yml), [Modular GitLab CI/CD pipeline repository](../GitLab CI/templates/modular-pipeline-repo/README.md), [lib.yml](../GitLab CI/templates/modular-pipeline-repo/.gitlab/ci/lib.yml)  
  - _…and 5 more under `GitLab CI/` — browse the folder._

## Grafana  ·  13 files

- **primer:** [Grafana — quick primer](../graf/notes/0000-primer-grafana.md)
- **Notes** (4): [Poking around the Grafana UI — data sources, panels, dashboards](../graf/notes/2026-09-25-explore-grafana-ui.md), [Grafana — quick primer](../graf/notes/0000-primer-grafana.md), [2026-09-29-grafana-quickstart-trip-ups.md](../graf/notes/2026-09-29-grafana-quickstart-trip-ups.md)  
  - _…and 1 more under `Grafana/` — browse the folder._
- **Docs** (3): [How I wired Grafana into Prometheus and Alertmanager for unified metrics and alert visibility](../graf/docs/how-i-wired-grafana-into-prometheus-and-alertmanager-for-unified-metrics-and-alert-visibility.md), [graf/ navigation dedup note — 2026-09-25](../graf/docs/2026-09-25-grafana-navigation-dedup.md), [graf/ coverage note — 2026-09-25](../graf/docs/2026-09-25-grafana-coverage-and-topics.md)
- **Scripts** (2): [2026-09-25-install-grafana-with-docker.sh](../graf/scripts/2026-09-25-install-grafana-with-docker.sh), [build-multi-panel-service-dashboard-via-http-api.py](../graf/scripts/build-multi-panel-service-dashboard-via-http-api.py)
- **Configs** (4): [dashboards-provider.yaml](../Grafana/configs/dashboards-provider.yaml), [app-overview-dashboard.json](../Grafana/configs/app-overview-dashboard.json), [prometheus-datasource.yaml](../Grafana/configs/prometheus-datasource.yaml)  
  - _…and 1 more under `Grafana/` — browse the folder._

## Grafana Cloud  ·  8 files

- **primer:** [My first hosted dashboard in Grafana Cloud](../grafc/notes/2026-09-30-first-hosted-dashboard.md)
- **Notes** (2): [My first hosted dashboard in Grafana Cloud](../grafc/notes/2026-09-30-first-hosted-dashboard.md), [Grafana Cloud quickstart — what tripped me up](../grafc/notes/2026-10-13-grafana-cloud-quickstart-trip-ups.md)
- **Snippets** (1): [2026-09-30-first-dashboard-over-http.js](../grafc/snippets/2026-09-30-first-dashboard-over-http.js)
- **Scripts** (1): [2026-10-19-create-stack-and-send-metrics.py](../grafc/scripts/2026-10-19-create-stack-and-send-metrics.py)
- **Configs** (4): [prometheus-remote-write-grafana-cloud.yaml](../Grafana Cloud/configs/prometheus-remote-write-grafana-cloud.yaml), [grafana-cloud-datasource.yaml](../Grafana Cloud/configs/grafana-cloud-datasource.yaml), [2026-09-30-minimal-metrics-scrape-config.yaml](../grafc/configs/2026-09-30-minimal-metrics-scrape-config.yaml)  
  - _…and 1 more under `Grafana Cloud/` — browse the folder._

## HashiCorp Vault  ·  12 files

- **primer:** [HashiCorp Vault — quick primer](../vlt/notes/0000-primer-vlt.md)
- **Notes** (3): [Exploring the vault CLI — secrets, policies, and what's there](../vlt/notes/2026-09-19-explore-vault-cli-secrets-policies.md), [HashiCorp Vault — quick primer](../vlt/notes/0000-primer-vlt.md), [Vault dev-mode quickstart — what tripped me up](../vlt/notes/2026-10-07-vault-quickstart-trip-ups.md)
- **Docs** (2): [Document vlt/ in README Layout + Coverage table and topics.md](../vlt/docs/2026-09-19-vlt-readme-layout-and-coverage.md), [Wiring Vault Agent into a containerized app for secret injection](../vlt/docs/vault-agent-secret-injection.md)
- **Scripts** (4): [dynamic-database-credentials.py](../vlt/scripts/dynamic-database-credentials.py), [2026-09-30-install-vault-and-first-secrets-engine.sh](../vlt/scripts/2026-09-30-install-vault-and-first-secrets-engine.sh), [2026-09-19-install-vault-cli-and-start-dev-server.sh](../vlt/scripts/2026-09-19-install-vault-cli-and-start-dev-server.sh)  
  - _…and 1 more under `Vault/` — browse the folder._
- **Configs** (3): [app-read-only-policy.hcl](../Vault/configs/app-read-only-policy.hcl), [vault-approle.hcl](../vlt/configs/vault-approle.hcl), [2026-10-07-minimal-read-only-policy-bound-to-group.hcl](../vlt/configs/2026-10-07-minimal-read-only-policy-bound-to-group.hcl)

## Helm  ·  63 files

- **primer:** [Helm — quick primer](../Helm/notes/0000-primer-helm.md)
- **Notes** (3): [Helm quickstart — what tripped me up](../Helm/notes/2026-08-07-helm-quickstart-tripups.md), [Helm — quick primer](../Helm/notes/0000-primer-helm.md), [values.yaml](../Helm/notes/values.yaml)
- **Docs** (6): [Helm chart testing strategies](../Helm/docs/helm-chart-testing-strategies.md), [Helm chart testing with chart-testing and `ct lint`](../Helm/docs/chart-testing-ct-lint.md), [Add Helm/ folder to DevOps-Kit README Layout and Coverage table](../Helm/docs/2026-07-25-add-helm-to-readme-layout-and-coverage.md)  
  - _…and 3 more under `Helm/` — browse the folder._
- **Snippets** (1): [2026-08-11-nginx-helm-chart-custom-values.sh](../Helm/snippets/2026-08-11-nginx-helm-chart-custom-values.sh)
- **Scripts** (5): [dummy-test.sh](../Helm/scripts/dummy-test.sh), [helm-dep-validate.go](../Helm/scripts/helm-dep-validate.go), [validate-chart-values-across-environments.sh](../Helm/scripts/validate-chart-values-across-environments.sh)  
  - _…and 2 more under `Helm/` — browse the folder._
- **Configs** (5): [2026-07-23-first-helm-chart-inspection.yaml](../Helm/configs/2026-07-23-first-helm-chart-inspection.yaml), [2026-08-29-live-values.yaml](../Helm/configs/2026-08-29-live-values.yaml), [multi-cluster-gitops-values.yaml](../Helm/configs/multi-cluster-gitops-values.yaml)  
  - _…and 2 more under `Helm/` — browse the folder._
- **Manifests** (15): [flux-helmrelease-and-helmchart.yaml](../Helm/manifests/flux-helmrelease-and-helmchart.yaml), [values-common.yaml](../Helm/manifests/demo-chart/values-common.yaml), [values-production.yaml](../Helm/manifests/demo-chart/values-production.yaml)  
  - _…and 12 more under `Helm/` — browse the folder._
- **Notebooks** (1): [release-lifecycle-drill.ipynb](../Helm/notebooks/release-lifecycle-drill.ipynb)
- **Templates** (27): [.helmignore](../Helm/templates/microservice-chart/.helmignore), [values.schema.json](../Helm/templates/microservice-chart/values.schema.json), [Chart.yaml](../Helm/templates/microservice-chart/Chart.yaml)  
  - _…and 24 more under `Helm/` — browse the folder._

## Jenkins  ·  4 files

- **primer:** [Jenkins — quick primer](../jnk/notes/0000-primer-jenkins.md)
- **Notes** (2): [Jenkins — quick primer](../jnk/notes/0000-primer-jenkins.md), [Jenkins — install and run my first CLI command](../jnk/notes/2026-10-27-install-jenkins-and-run-first-cli-command.md)
- **Scripts** (2): [Jenkinsfile](../Jenkins/scripts/Jenkinsfile), [2026-10-27-trigger-first-jenkins-job-via-cli.sh](../jnk/scripts/2026-10-27-trigger-first-jenkins-job-via-cli.sh)

## Kubernetes  ·  104 files

- **primer:** [Kubernetes — quick primer](../Kubernetes/notes/0000-primer-kubernetes.md)
- **Notes** (10): [Installing kubectl and minikube — first Pod](../Kubernetes/notes/2026-09-04-kubectl-minikube-first-pod.md), [Following the Kubernetes interactive tutorial](../Kubernetes/notes/2026-06-08-kubernetes-interactive-tutorial.md), [Following the Kubernetes tutorial — what tripped me up](../Kubernetes/notes/2026-08-12-kubernetes-tutorial-what-tripped-me-up.md)  
  - _…and 7 more under `Kubernetes/` — browse the folder._
- **Docs** (6): [ingress.yaml](../Kubernetes/docs/ingress.yaml), [Kubernetes ingress with path-based routing for multiple services](../Kubernetes/docs/ingress-path-based-routing.md), [Kubernetes Gateway API migration from Ingress](../Kubernetes/docs/gateway-api-migration-from-ingress.md)  
  - _…and 3 more under `Kubernetes/` — browse the folder._
- **Snippets** (2): [pod-troubleshoot-shell.sh](../Kubernetes/snippets/pod-troubleshoot-shell.sh), [2026-09-18-first-pod-and-service-with-kubectl.sh](../Kubernetes/snippets/2026-09-18-first-pod-and-service-with-kubectl.sh)
- **Scripts** (5): [rollout-status-and-pod-readiness.sh](../Kubernetes/scripts/rollout-status-and-pod-readiness.sh), [pod-lifecycle.sh](../Kubernetes/scripts/pod-lifecycle.sh), [inject-failure.sh](../Kubernetes/scripts/inject-failure.sh)  
  - _…and 2 more under `Kubernetes/` — browse the folder._
- **Configs** (2): [2026-08-12-deployment-service-go-app-with-probes.yaml](../Kubernetes/configs/2026-08-12-deployment-service-go-app-with-probes.yaml), [incident-runbook.yaml](../Kubernetes/configs/incident-runbook.yaml)
- **Manifests** (7): [production-deployment-hpa-pdb-networkpolicies.yaml](../Kubernetes/manifests/production-deployment-hpa-pdb-networkpolicies.yaml), [stateless-app.yaml](../Kubernetes/manifests/stateless-app.yaml), [cluster-api-bootstrap.yaml](../Kubernetes/manifests/cluster-api-bootstrap.yaml)  
  - _…and 4 more under `Kubernetes/` — browse the folder._
- **Notebooks** (2): [comparing-kubernetes-workload-types.ipynb](../Kubernetes/notebooks/comparing-kubernetes-workload-types.ipynb), [2026-09-07-comparing-kubernetes-workload-types.ipynb](../Kubernetes/notebooks/2026-09-07-comparing-kubernetes-workload-types.ipynb)
- **Templates** (70): [kustomization.yaml](../Kubernetes/templates/k8s-deployment-helm-chart-kustomize-overlay/kustomize/overlays/dev/kustomization.yaml), [kustomization.yaml](../Kubernetes/templates/k8s-deployment-helm-chart-kustomize-overlay/kustomize/overlays/prod/kustomization.yaml), [kustomization.yaml](../Kubernetes/templates/k8s-deployment-helm-chart-kustomize-overlay/kustomize/base/kustomization.yaml)  
  - _…and 67 more under `Kubernetes/` — browse the folder._

## OpenTelemetry  ·  12 files

- **primer:** [OpenTelemetry — quick primer](../otel/notes/0000-primer-opentelemetry.md)
- **Notes** (2): [Following the OpenTelemetry quickstart — what tripped me up](../otel/notes/2026-09-30-quickstart-trip-ups.md), [OpenTelemetry — quick primer](../otel/notes/0000-primer-opentelemetry.md)
- **Docs** (2): [otel/ coverage note — 2026-09-25](../otel/docs/2026-09-25-opentelemetry-readme-coverage.md), [Context propagation with OpenTelemetry: W3C tracecontext vs B3](../otel/docs/context-propagation-w3c-vs-b3.md)
- **Snippets** (2): [2026-09-26-first-trace-span.py](../otel/snippets/2026-09-26-first-trace-span.py), [2026-09-30-instrumented-http-server.go](../otel/snippets/2026-09-30-instrumented-http-server.go)
- **Scripts** (3): [demo-app.py](../OpenTelemetry/scripts/demo-app.py), [2026-09-26-install-collector-and-run-otlp-pipeline.sh](../otel/scripts/2026-09-26-install-collector-and-run-otlp-pipeline.sh), [custom-span-processor-resource-detector.py](../otel/scripts/custom-span-processor-resource-detector.py)
- **Configs** (3): [collector-debug.yaml](../OpenTelemetry/configs/collector-debug.yaml), [2026-09-30-collector-otlp-export.yaml](../otel/configs/2026-09-30-collector-otlp-export.yaml), [collector-otlp-real-pipeline.yaml](../otel/configs/collector-otlp-real-pipeline.yaml)

## OpenTofu  ·  19 files

- **primer:** [OpenTofu — quick primer](../OpenTofu/notes/0000-primer-opentofu.md)
- **Notes** (2): [OpenTofu — quick primer](../OpenTofu/notes/0000-primer-opentofu.md), [Following the official OpenTofu quickstart — what tripped me up](../OpenTofu/notes/2026-08-21-opentofu-quickstart-trip-ups.md)
- **Docs** (4): [backup.json](../OpenTofu/docs/backup.json), [OpenTofu Provider Development: Creating a Custom Provider](../OpenTofu/docs/opentofu-provider-development-custom-provider.md), [What I learned doing the OpenTofu state management tutorial](../OpenTofu/docs/2026-08-25-state-management-tutorial-notes.md)  
  - _…and 1 more under `OpenTofu/` — browse the folder._
- **Scripts** (3): [s3-dynamodb-remote-state-bootstrap.sh](../OpenTofu/scripts/s3-dynamodb-remote-state-bootstrap.sh), [2026-07-18-install-opentofu-and-verify.sh](../OpenTofu/scripts/2026-07-18-install-opentofu-and-verify.sh), [tofu-plan-apply-with-policy-checks.sh](../OpenTofu/scripts/tofu-plan-apply-with-policy-checks.sh)
- **Configs** (2): [2026-08-25-minimal-local-backend.hcl](../OpenTofu/configs/2026-08-25-minimal-local-backend.hcl), [2026-07-18-minimal-local-config.tf](../OpenTofu/configs/2026-07-18-minimal-local-config.tf)
- **Notebooks** (2): [comparing-opentofu-and-terraform-aws-provisioning.ipynb](../OpenTofu/notebooks/comparing-opentofu-and-terraform-aws-provisioning.ipynb), [comparing-opentofu-and-terraform-state-management.ipynb](../OpenTofu/notebooks/comparing-opentofu-and-terraform-state-management.ipynb)
- **Templates** (6): [main.tf](../OpenTofu/templates/aws-reusable-module/main.tf), [versions.tf](../OpenTofu/templates/aws-reusable-module/versions.tf), [variables.tf](../OpenTofu/templates/aws-reusable-module/variables.tf)  
  - _…and 3 more under `OpenTofu/` — browse the folder._

## Prometheus  ·  40 files

- **primer:** [Prometheus — quick primer](../Prometheus/notes/0000-primer-prometheus.md)
- **Notes** (2): [Prometheus getting started — what tripped me up](../Prometheus/notes/2026-09-05-prometheus-getting-started-trip-ups.md), [Prometheus — quick primer](../Prometheus/notes/0000-primer-prometheus.md)
- **Docs** (4): [Integrating Prometheus with related tools](../pro/docs/integrating-prometheus-with-related-tools.md), [Wiring Prometheus Alertmanager with PagerDuty for on-call rotations](../Prometheus/docs/alertmanager-pagerduty-oncall-rotations.md), [Prometheus recording rules and alert reference](../Prometheus/docs/prometheus-recording-rules-and-alert-reference.md)  
  - _…and 1 more under `Prometheus/` — browse the folder._
- **Snippets** (1): [2026-09-05-promql-target-health-check.sh](../Prometheus/snippets/2026-09-05-promql-target-health-check.sh)
- **Scripts** (6): [2026-10-29-prometheus-alerting-rule-validation.sh](../pro/scripts/2026-10-29-prometheus-alerting-rule-validation.sh), [2026-07-23-install-prometheus-and-verify-metrics.sh](../Prometheus/scripts/2026-07-23-install-prometheus-and-verify-metrics.sh), [custom-app-exporter.py](../Prometheus/scripts/custom-app-exporter.py)  
  - _…and 3 more under `Prometheus/` — browse the folder._
- **Configs** (5): [recording-vs-alerting-rules.yaml](../Prometheus/configs/recording-vs-alerting-rules.yaml), [2026-09-05-minimal-container-monitoring-config.yml](../Prometheus/configs/2026-09-05-minimal-container-monitoring-config.yml), [2026-07-23-minimal-scrape-config.yml](../Prometheus/configs/2026-07-23-minimal-scrape-config.yml)  
  - _…and 2 more under `Prometheus/` — browse the folder._
- **Manifests** (3): [production-prometheus-ha.yaml](../pro/manifests/production-prometheus-ha.yaml), [prometheus-grafana-stack-deployment.yaml](../pro/manifests/prometheus-grafana-stack-deployment.yaml), [production-prometheus-ha.yaml](../Prometheus/manifests/production-prometheus-ha.yaml)
- **Notebooks** (1): [querying-prometheus-with-promql-step-through.ipynb](../Prometheus/notebooks/querying-prometheus-with-promql-step-through.ipynb)
- **Templates** (18): [Prometheus project scaffold](../Prometheus/templates/prometheus-project-scaffold/README.md), [recording.yml](../Prometheus/templates/prometheus-project-scaffold/rules/recording.yml), [alerts.yml](../Prometheus/templates/prometheus-project-scaffold/rules/alerts.yml)  
  - _…and 15 more under `Prometheus/` — browse the folder._

## Pulumi  ·  25 files

- **primer:** [Pulumi — quick primer](../plm/notes/0000-primer-plm.md)
- **Notes** (2): [Pulumi quickstart — what tripped me up](../plm/notes/2026-09-30-pulumi-quickstart-trip-ups.md), [Pulumi — quick primer](../plm/notes/0000-primer-plm.md)
- **Docs** (2): [Document plm/ in README Layout + Coverage table](../plm/docs/2026-09-20-plm-readme-layout-and-coverage.md), [How I structured a multi-stack Pulumi project: dev/staging stacks, StackReference, and cross-stack resource wiring](../plm/docs/multi-stack-project-structure.md)
- **Snippets** (1): [2026-09-19-minimal-bucket-with-pulumi-python.py](../plm/snippets/2026-09-19-minimal-bucket-with-pulumi-python.py)
- **Scripts** (4): [network-component-vpc-subnets.py](../plm/scripts/network-component-vpc-subnets.py), [2026-09-30-create-s3-bucket-with-pulumi.py](../plm/scripts/2026-09-30-create-s3-bucket-with-pulumi.py), [provision-s3-bucket-with-pulumi-ts.ts](../plm/scripts/provision-s3-bucket-with-pulumi-ts.ts)  
  - _…and 1 more under `Pulumi/` — browse the folder._
- **Configs** (3): [pulumi-yaml-and-stack-config-reference.yaml](../plm/configs/pulumi-yaml-and-stack-config-reference.yaml), [2026-09-30-minimal-pulumi-project-and-stack-config.yaml](../plm/configs/2026-09-30-minimal-pulumi-project-and-stack-config.yaml), [minimal-project-and-stack-config.yaml](../plm/configs/minimal-project-and-stack-config.yaml)
- **Templates** (13): [__init__.py](../Pulumi/templates/pulumi-python-project-scaffold/__init__.py), [Pulumi.prod.yaml](../Pulumi/templates/pulumi-python-project-scaffold/Pulumi.prod.yaml), [Pulumi.dev.yaml](../Pulumi/templates/pulumi-python-project-scaffold/Pulumi.dev.yaml)  
  - _…and 10 more under `Pulumi/` — browse the folder._

## Terraform  ·  74 files

- **primer:** [Terraform — quick primer](../Terraform/notes/0000-primer-terraform.md)
- **Notes** (6): [Following the Terraform providers tutorial](../Terraform/notes/2026-06-24-following-provider-tutorial.md), [Installing Terraform and my first plan/apply with local_file](../Terraform/notes/2026-09-03-install-terraform-and-first-local-file.md), [Terraform — quick primer](../Terraform/notes/0000-primer-terraform.md)  
  - _…and 3 more under `Terraform/` — browse the folder._
- **Docs** (8): [How I wired Terraform workspaces and remote state locking with S3 + DynamoDB](../Terraform/docs/how-i-wired-terraform-workspaces-and-remote-state-locking.md), [Terraform State Locking and Remote Backend Reference](../Terraform/docs/terraform-state-locking-remote-backend-reference.md), [Terraform 1.9 migration guide: new features and breaking changes](../Terraform/docs/terraform-1-9-migration-guide.md)  
  - _…and 5 more under `Terraform/` — browse the folder._
- **Snippets** (3): [reusable-module-for-each-validation.hcl](../Terraform/snippets/reusable-module-for-each-validation.hcl), [2026-08-17-scaffold-s3-bucket-module-remote-state.sh](../Terraform/snippets/2026-08-17-scaffold-s3-bucket-module-remote-state.sh), [2026-09-04-terraform-cli-exploration.sh](../Terraform/snippets/2026-09-04-terraform-cli-exploration.sh)
- **Scripts** (4): [generate-ansible-inventory-from-terraform-state.py](../Terraform/scripts/generate-ansible-inventory-from-terraform-state.py), [validate-provider-schema.go](../Terraform/scripts/validate-provider-schema.go), [2026-06-12-bootstrap-terraform-project.sh](../Terraform/scripts/2026-06-12-bootstrap-terraform-project.sh)  
  - _…and 1 more under `Terraform/` — browse the folder._
- **Configs** (10): [terraform-module-version-pinning-and-migration-plan.hcl](../Terraform/configs/terraform-module-version-pinning-and-migration-plan.hcl), [provider-schema-contract.json](../Terraform/configs/provider-schema-contract.json), [2026-06-12-tried-local-with-vars.tf](../Terraform/configs/2026-06-12-tried-local-with-vars.tf)  
  - _…and 7 more under `Terraform/` — browse the folder._
- **Manifests** (2): [reusable-vpc-module.hcl](../Terraform/manifests/reusable-vpc-module.hcl), [simple-ec2-app.tf](../Terraform/manifests/simple-ec2-app.tf)
- **Notebooks** (2): [2026-07-02-comparing-for-each-vs-count.ipynb](../Terraform/notebooks/2026-07-02-comparing-for-each-vs-count.ipynb), [comparing-terraform-vs-opentofu.ipynb](../Terraform/notebooks/comparing-terraform-vs-opentofu.ipynb)
- **Templates** (39): [main.tf](../Terraform/templates/terraform-module-registry-publishing/main.tf), [versions.tf](../Terraform/templates/terraform-module-registry-publishing/versions.tf), [providers.tf](../Terraform/templates/terraform-module-registry-publishing/providers.tf)  
  - _…and 36 more under `Terraform/` — browse the folder._

## Trivy  ·  17 files

- **primer:** [Trivy — quick primer](../Trivy/notes/0000-primer-trivy.md)
- **Notes** (5): [Trivy quickstart — what tripped me up](../Trivy/notes/2026-09-02-trivy-quickstart-follow-along.md), [Trivy quickstart — what tripped me up](../Trivy/notes/2026-08-14-trivy-quickstart-trip-ups.md), [Trivy CLI exploration — what can I scan and how do I read the output](../Trivy/notes/2026-06-25-exploring-trivy-cli.md)  
  - _…and 2 more under `Trivy/` — browse the folder._
- **Docs** (2): [Trivy scan modes — image vs fs vs repo vs sbom, with a pipeline example](../Trivy/docs/choosing-scan-modes-and-pipeline-wiring.md), [Trivy SBOM Generation and Vulnerability Reporting](../Trivy/docs/trivy-sbom-generation-and-vulnerability-reporting.md)
- **Snippets** (2): [2026-07-12-trivy-python-wrapper.py](../Trivy/snippets/2026-07-12-trivy-python-wrapper.py), [2026-08-16-scan-image-fail-critical-cves.py](../Trivy/snippets/2026-08-16-scan-image-fail-critical-cves.py)
- **Scripts** (5): [2026-07-12-install-trivy-and-scan-filesystem.sh](../Trivy/scripts/2026-07-12-install-trivy-and-scan-filesystem.sh), [trivy-policy-as-code-opa-rego.sh](../Trivy/scripts/trivy-policy-as-code-opa-rego.sh), [trivy-fs-repo-scan-workflow.sh](../Trivy/scripts/trivy-fs-repo-scan-workflow.sh)  
  - _…and 2 more under `Trivy/` — browse the folder._
- **Configs** (3): [trivy-operator-admission-control.yaml](../Trivy/configs/trivy-operator-admission-control.yaml), [2026-08-12-trivy-config.yaml](../Trivy/configs/2026-08-12-trivy-config.yaml), [2026-08-27-trivy-config-with-scan-policies.yaml](../Trivy/configs/2026-08-27-trivy-config-with-scan-policies.yaml)
