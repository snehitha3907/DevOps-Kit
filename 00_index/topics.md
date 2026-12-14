# Topics

> A map of what's here. For a beginner-to-advanced reading order, see [learning-path.md](learning-path.md).

## AWS  ·  25 files

- **primer:** [0000-primer-aws](../AWS/notes/0000-primer-aws.md)
- **Notes** (2): [0000-primer-aws](../AWS/notes/0000-primer-aws.md), [2026-07-13-primer-already-exists](../AWS/notes/2026-07-13-primer-already-exists.md)
- **Docs** (2): [iam-cross-account-roles-least-privilege](../AWS/docs/iam-cross-account-roles-least-privilege.md), [iam-policy-least-privilege-walkthrough](../AWS/docs/iam-policy-least-privilege-walkthrough.md)
- **Snippets** (3): [2026-08-12-list-ec2-and-s3](../AWS/snippets/2026-08-12-list-ec2-and-s3.sh), [2026-08-16-list-and-tag-ec2-instances](../AWS/snippets/2026-08-16-list-and-tag-ec2-instances.sh), [2026-09-21-create-s3-bucket-and-upload-object](../AWS/snippets/2026-09-21-create-s3-bucket-and-upload-object.py)
- **Scripts** (7): [2026-07-12-install-aws-cli-v2-and-configure](../AWS/scripts/2026-07-12-install-aws-cli-v2-and-configure.sh), [2026-07-13-install-aws-cli-v2-and-configure](../AWS/scripts/2026-07-13-install-aws-cli-v2-and-configure.sh), [2026-08-13-install-aws-cli-v2-and-configure-app-default](../AWS/scripts/2026-08-13-install-aws-cli-v2-and-configure-app-default.sh)
  - _…and 4 more under `AWS/` — browse the folder._
- **Configs** (3): [2026-07-12-minimal-aws-config](../AWS/configs/2026-07-12-minimal-aws-config.ini), [2026-07-13-minimal-aws-config](../AWS/configs/2026-07-13-minimal-aws-config.ini), [ecs-service-deployment-blue-green](../AWS/configs/ecs-service-deployment-blue-green.yaml)
- **Notebooks** (1): [comparing-deployment-approaches-boto3-cloudformation-cdk](../AWS/notebooks/comparing-deployment-approaches-boto3-cloudformation-cdk.ipynb)
- **Templates** (7): [README](../AWS/templates/cloudformation-multi-account-stack-set/README.md), [deploy](../AWS/templates/cloudformation-multi-account-stack-set/examples/deploy.sh), [template](../AWS/templates/cloudformation-multi-account-stack-set/template.yaml)
  - _…and 4 more under `AWS/` — browse the folder._

## Ansible  ·  114 files

- **primer:** [0000-primer-ansible](../Ansible/notes/0000-primer-ansible.md)
- **Notes** (10): [0000-primer-ansible](../Ansible/notes/0000-primer-ansible.md), [2026-06-06-exploring-ansible-cli](../Ansible/notes/2026-06-06-exploring-ansible-cli.md), [2026-06-11-ansible-getting-started](../Ansible/notes/2026-06-11-ansible-getting-started.md)
  - _…and 7 more under `Ansible/` — browse the folder._
- **Docs** (7): [2026-06-15-wiring-ansible-lint](../Ansible/docs/2026-06-15-wiring-ansible-lint.md), [ansible-14-core-2-21-migration-guide](../Ansible/docs/ansible-14-core-2-21-migration-guide.md), [ansible-execution-environments-custom-images](../Ansible/docs/ansible-execution-environments-custom-images.md)
  - _…and 4 more under `Ansible/` — browse the folder._
- **Snippets** (2): [2026-08-12-lint-ansible-playbook](../Ansible/snippets/2026-08-12-lint-ansible-playbook.py), [nginx-playbook](../Ansible/snippets/nginx-playbook.yaml)
- **Scripts** (4): [2026-07-19-install-ansible-and-explore-modules](../Ansible/scripts/2026-07-19-install-ansible-and-explore-modules.sh), [install-and-first-adhoc](../Ansible/scripts/install-and-first-adhoc.sh), [run-first-playbook](../Ansible/scripts/run-first-playbook.sh)
  - _…and 1 more under `Ansible/` — browse the folder._
- **Configs** (10): [2026-07-19-first-inventory-and-ping-playbook](../Ansible/configs/2026-07-19-first-inventory-and-ping-playbook.yaml), [2026-07-19-nginx-phpfpm-ufw-ubuntu](../Ansible/configs/2026-07-19-nginx-phpfpm-ufw-ubuntu.yaml), [ansible-collection-requirements-and-docker-lifecycle-playbook](../Ansible/configs/ansible-collection-requirements-and-docker-lifecycle-playbook.yaml)
  - _…and 7 more under `Ansible/` — browse the folder._
- **Manifests** (10): [ansible-playbook-migration](../Ansible/manifests/ansible-playbook-migration.yaml), [all](../Ansible/manifests/group_vars/all.yaml), [production](../Ansible/manifests/inventory/production.ini)
  - _…and 7 more under `Ansible/` — browse the folder._
- **Notebooks** (2): [ansible-variable-precedence](../Ansible/notebooks/ansible-variable-precedence.ipynb), [comparing-execution-patterns-block-rescue-serial](../Ansible/notebooks/comparing-execution-patterns-block-rescue-serial.ipynb)
- **Dockerfiles** (1): [ansible-control-node](../Ansible/dockerfiles/ansible-control-node.Dockerfile)
- **Templates** (68): [README](../Ansible/templates/ansible-project-scaffold/README.md), [ansible](../Ansible/templates/ansible-project-scaffold/ansible.cfg), [all](../Ansible/templates/ansible-project-scaffold/group_vars/all.yml)
  - _…and 65 more under `Ansible/` — browse the folder._

## ArgoCD  ·  27 files

- **primer:** [0000-primer-argocd](../ArgoCD/notes/0000-primer-argocd.md)
- **Notes** (3): [0000-primer-argocd](../ArgoCD/notes/0000-primer-argocd.md), [2026-08-11-argocd-quickstart](../ArgoCD/notes/2026-08-11-argocd-quickstart.md), [install](../ArgoCD/notes/install.yaml)
- **Docs** (2): [argocd-vault-external-secrets](../ArgoCD/docs/argocd-vault-external-secrets.md), [how-i-wired-argocd-with-github-for-gitops-deployment](../ArgoCD/docs/how-i-wired-argocd-with-github-for-gitops-deployment.md)
- **Snippets** (1): [2026-09-09-sync-app-and-verify-health](../ArgoCD/snippets/2026-09-09-sync-app-and-verify-health.sh)
- **Scripts** (3): [2026-07-23-install-argocd-and-access-ui](../ArgoCD/scripts/2026-07-23-install-argocd-and-access-ui.sh), [argocd-application-helper](../ArgoCD/scripts/argocd-application-helper.py), [build-argocd-application-from-scratch](../ArgoCD/scripts/build-argocd-application-from-scratch.sh)
- **Configs** (3): [2026-07-23-first-application-manifest](../ArgoCD/configs/2026-07-23-first-application-manifest.yaml), [2026-08-11-guestbook-applicationset](../ArgoCD/configs/2026-08-11-guestbook-applicationset.yaml), [guestbook-applicationset-multi-cluster](../ArgoCD/configs/guestbook-applicationset-multi-cluster.yaml)
- **Manifests** (2): [deployment](../ArgoCD/manifests/guestbook/deployment.yaml), [multi-cluster-fleet-applicationset](../ArgoCD/manifests/multi-cluster-fleet-applicationset.yaml)
- **Templates** (13): [README](../ArgoCD/templates/multi-cluster-gitops-repo/README.md), [sample-app](../ArgoCD/templates/multi-cluster-gitops-repo/applications/sample-app.yaml), [matrix-generator](../ArgoCD/templates/multi-cluster-gitops-repo/applicationset/matrix-generator.yaml)
  - _…and 10 more under `ArgoCD/` — browse the folder._

## Azure  ·  28 files

- **primer:** [0000-primer-azure](../Azure/notes/0000-primer-azure.md)
- **Notes** (4): [0000-primer-azure](../Azure/notes/0000-primer-azure.md), [2026-08-16-azure-cli-quickstart-trip-ups](../Azure/notes/2026-08-16-azure-cli-quickstart-trip-ups.md), [2026-08-23-azure-quickstart-trip-ups](../Azure/notes/2026-08-23-azure-quickstart-trip-ups.md)
  - _…and 1 more under `Azure/` — browse the folder._
- **Docs** (2): [azure-devops-pipeline-bicep-integration](../Azure/docs/azure-devops-pipeline-bicep-integration.md), [comparing-azure-cli-bicep-python-sdk](../Azure/docs/comparing-azure-cli-bicep-python-sdk.md)
- **Snippets** (3): [2026-07-13-create-resource-group-and-list-regions](../Azure/snippets/2026-07-13-create-resource-group-and-list-regions.sh), [2026-08-23-create-resource-group-and-list-regions](../Azure/snippets/2026-08-23-create-resource-group-and-list-regions.sh), [2026-09-16-create-vnet-nsg-and-linux-vm](../Azure/snippets/2026-09-16-create-vnet-nsg-and-linux-vm.sh)
- **Scripts** (5): [2026-07-13-install-azure-cli-and-login](../Azure/scripts/2026-07-13-install-azure-cli-and-login.sh), [2026-08-17-provision-resource-group-and-storage-account](../Azure/scripts/2026-08-17-provision-resource-group-and-storage-account.sh), [azure-vm-scale-set-autoscaling](../Azure/scripts/azure-vm-scale-set-autoscaling.sh)
  - _…and 2 more under `Azure/` — browse the folder._
- **Configs** (2): [container-apps-microservices](../Azure/configs/container-apps-microservices.yaml), [azure-key-vault-access-policy](../az/configs/azure-key-vault-access-policy.json)
- **Manifests** (2): [production-aks-cluster](../Azure/manifests/production-aks-cluster.bicep), [container-apps-multi-service-deployment](../az/manifests/container-apps-multi-service-deployment.yaml)
- **Templates** (10): [README](../Azure/templates/aks-cluster-with-addons/README.md), [deploy](../Azure/templates/aks-cluster-with-addons/examples/deploy.sh), [main](../Azure/templates/aks-cluster-with-addons/main.bicep)
  - _…and 7 more under `Azure/` — browse the folder._

## Docker  ·  58 files

- **primer:** [0000-primer-docker](../Docker/notes/0000-primer-docker.md)
- **Notes** (6): [0000-primer-docker](../Docker/notes/0000-primer-docker.md), [2026-06-05-explore-docker-cli](../Docker/notes/2026-06-05-explore-docker-cli.md), [2026-06-06-exploring-docker-cli](../Docker/notes/2026-06-06-exploring-docker-cli.md)
  - _…and 3 more under `Docker/` — browse the folder._
- **Docs** (11): [docker-build-cache-and-multi-stage-layering](../Docker/docs/docker-build-cache-and-multi-stage-layering.md), [docker-build-mount-vs-copy-caching](../Docker/docs/docker-build-mount-vs-copy-caching.md), [docker-buildkit-cache-mounts-secrets](../Docker/docs/docker-buildkit-cache-mounts-secrets.md)
  - _…and 8 more under `Docker/` — browse the folder._
- **Snippets** (2): [2026-08-12-build-run-and-cleanup](../Docker/snippets/2026-08-12-build-run-and-cleanup.py), [analyze-image-layers](../Docker/snippets/analyze-image-layers.py)
- **Scripts** (5): [2026-06-12-compose-multi-service](../Docker/scripts/2026-06-12-compose-multi-service.sh), [docker-health-check-and-cleanup](../Docker/scripts/docker-health-check-and-cleanup.sh), [install-and-run-container](../Docker/scripts/install-and-run-container.sh)
  - _…and 2 more under `Docker/` — browse the folder._
- **Configs** (1): [multi-service-app](../Docker/configs/multi-service-app.yaml)
- **Manifests** (9): [2026-06-13-web-db-compose](../Docker/manifests/2026-06-13-web-db-compose.yaml), [2026-06-28-go-redis-compose-healthchecks](../Docker/manifests/2026-06-28-go-redis-compose-healthchecks.yaml), [app-postgres-healthchecks.compose](../Docker/manifests/app-postgres-healthchecks.compose.yaml)
  - _…and 6 more under `Docker/` — browse the folder._
- **Notebooks** (3): [comparing-compose-swarm-kubernetes-local-orchestration](../Docker/notebooks/comparing-compose-swarm-kubernetes-local-orchestration.ipynb), [comparing-docker-build-strategies](../Docker/notebooks/comparing-docker-build-strategies.ipynb), [comparing-docker-networking-drivers](../Docker/notebooks/comparing-docker-networking-drivers.ipynb)
- **Dockerfiles** (9): [build-and-run-first](../Docker/dockerfiles/build-and-run-first.Dockerfile), [first-docker-image](../Docker/dockerfiles/first-docker-image.Dockerfile), [multi-stage-go-http-server](../Docker/dockerfiles/multi-stage-go-http-server.Dockerfile)
  - _…and 6 more under `Docker/` — browse the folder._
- **Templates** (12): [.dockerignore](../Docker/templates/go-microservice/.dockerignore), [Dockerfile](../Docker/templates/go-microservice/Dockerfile), [Makefile](../Docker/templates/go-microservice/Makefile)
  - _…and 9 more under `Docker/` — browse the folder._

## Flux CD  ·  8 files

- **Notes** (2): [2026-09-19-explore-flux-cli-command-surface](../FluxCD/notes/2026-09-19-explore-flux-cli-command-surface.md), [2026-09-30-flux-quickstart-trip-ups](../FluxCD/notes/2026-09-30-flux-quickstart-trip-ups.md)
- **Docs** (2): [2026-09-20-flux-cd-readme-coverage-and-topics-update](../FluxCD/docs/2026-09-20-flux-cd-readme-coverage-and-topics-update.md), [how-i-wired-flux-cd-with-github-for-gitops-deployment](../FluxCD/docs/how-i-wired-flux-cd-with-github-for-gitops-deployment.md)
- **Scripts** (2): [2026-09-19-install-flux-cli-and-run-flux-check-pre](../FluxCD/scripts/2026-09-19-install-flux-cli-and-run-flux-check-pre.sh), [bootstrap-flux-on-kind](../FluxCD/scripts/bootstrap-flux-on-kind.sh)
- **Configs** (2): [2026-09-30-minimal-gitrepository-and-kustomization](../FluxCD/configs/2026-09-30-minimal-gitrepository-and-kustomization.yaml), [helmrelease-image-automation](../FluxCD/configs/helmrelease-image-automation.yaml)

## GCP  ·  15 files

- **primer:** [0000-primer-gcp](../GCP/notes/0000-primer-gcp.md)
- **Notes** (2): [0000-primer-gcp](../GCP/notes/0000-primer-gcp.md), [2026-09-20-gcloud-sdk-quickstart-trip-ups](../GCP/notes/2026-09-20-gcloud-sdk-quickstart-trip-ups.md)
- **Docs** (1): [2026-09-28-gcp-readme-coverage-and-topics](../GCP/docs/2026-09-28-gcp-readme-coverage-and-topics.md)
- **Snippets** (2): [2026-07-16-list-compute-and-gcs-with-gcloud](../GCP/snippets/2026-07-16-list-compute-and-gcs-with-gcloud.sh), [2026-08-23-list-compute-and-gcs-with-gcloud](../GCP/snippets/2026-08-23-list-compute-and-gcs-with-gcloud.sh)
- **Scripts** (6): [2026-07-16-install-gcloud-cli-and-configure-creds](../GCP/scripts/2026-07-16-install-gcloud-cli-and-configure-creds.sh), [2026-08-23-install-gcloud-cli-and-configure-creds](../GCP/scripts/2026-08-23-install-gcloud-cli-and-configure-creds.sh), [2026-09-21-launch-vm-firewall-and-ssh](../GCP/scripts/2026-09-21-launch-vm-firewall-and-ssh.sh)
  - _…and 3 more under `GCP/` — browse the folder._
- **Configs** (4): [2026-08-14-minimal-gcloud-config-and-startup-script](../GCP/configs/2026-08-14-minimal-gcloud-config-and-startup-script.yaml), [2026-09-21-instance-template-with-startup-script](../GCP/configs/2026-09-21-instance-template-with-startup-script.yaml), [service-account-and-iam-config](../GCP/configs/service-account-and-iam-config.yaml)
  - _…and 1 more under `GCP/` — browse the folder._

## Git  ·  85 files

- **primer:** [0000-primer-git](../Git/notes/0000-primer-git.md)
- **Notes** (6): [0000-primer-git](../Git/notes/0000-primer-git.md), [2026-06-04-explore-git-cli](../Git/notes/2026-06-04-explore-git-cli.md), [2026-06-04-install-git](../Git/notes/2026-06-04-install-git.md)
  - _…and 3 more under `Git/` — browse the folder._
- **Docs** (15): [.pre-commit-config](../Git/docs/.pre-commit-config.yaml), [2026-08-04-git-folder-readme-coverage](../Git/docs/2026-08-04-git-folder-readme-coverage.md), [2026-08-22-document-git-docs-folder-in-readme](../Git/docs/2026-08-22-document-git-docs-folder-in-readme.md)
  - _…and 12 more under `Git/` — browse the folder._
- **Snippets** (1): [first-commit](../Git/snippets/first-commit.sh)
- **Scripts** (14): [2026-06-10-merge-conflict-practice](../Git/scripts/2026-06-10-merge-conflict-practice.sh), [batch-git-ops](../Git/scripts/batch-git-ops.sh), [bisect-automation-runner](../Git/scripts/bisect-automation-runner.sh)
  - _…and 11 more under `Git/` — browse the folder._
- **Notebooks** (3): [comparing-git-merge-strategies](../Git/notebooks/comparing-git-merge-strategies.ipynb), [merge-rebase-squash-comparison](../Git/notebooks/merge-rebase-squash-comparison.ipynb), [merge-rebase-squash-comparison](../git/notebooks/merge-rebase-squash-comparison.ipynb)
- **Templates** (46): [commit-msg](../Git/templates/git-hooks/commit-msg), [post-checkout](../Git/templates/git-hooks/post-checkout), [post-commit](../Git/templates/git-hooks/post-commit)
  - _…and 43 more under `Git/` — browse the folder._

## GitHub  ·  56 files

- **primer:** [0000-primer-github](../GitHub/notes/0000-primer-github.md)
- **Notes** (11): [0000-primer-github](../GitHub/notes/0000-primer-github.md), [2026-06-07-explore-github-web-and-cli](../GitHub/notes/2026-06-07-explore-github-web-and-cli.md), [2026-06-10-exploring-github-repos-issues-prs](../GitHub/notes/2026-06-10-exploring-github-repos-issues-prs.md)
  - _…and 8 more under `GitHub/` — browse the folder._
- **Docs** (7): [2026-08-22-document-github-docs-in-readme](../GitHub/docs/2026-08-22-document-github-docs-in-readme.md), [2026-08-22-document-github-notebooks-in-readme](../GitHub/docs/2026-08-22-document-github-notebooks-in-readme.md), [branch-protection-and-required-reviews-for-ci](../GitHub/docs/branch-protection-and-required-reviews-for-ci.md)
  - _…and 4 more under `GitHub/` — browse the folder._
- **Snippets** (3): [github-issues-api](../GitHub/snippets/github-issues-api.py), [list-repos-with-python](../GitHub/snippets/list-repos-with-python.py), [open-pr-and-wait-for-ci](../GitHub/snippets/open-pr-and-wait-for-ci.sh)
- **Scripts** (7): [2026-06-10-auth-and-explore-profile](../GitHub/scripts/2026-06-10-auth-and-explore-profile.sh), [2026-06-12-create-repo-and-pr](../GitHub/scripts/2026-06-12-create-repo-and-pr.sh), [auth-and-profile](../GitHub/scripts/auth-and-profile.sh)
  - _…and 4 more under `GitHub/` — browse the folder._
- **Configs** (7): [2026-08-22-pr-checker-workflow](../GitHub/configs/2026-08-22-pr-checker-workflow.yaml), [config](../GitHub/configs/dot-github-repository/config.yml), [bug-report](../GitHub/configs/dot-github-repository/issue-forms/bug-report.yaml)
  - _…and 4 more under `GitHub/` — browse the folder._
- **Manifests** (1): [github-environments-deployment-protection](../GitHub/manifests/github-environments-deployment-protection.yaml)
- **Notebooks** (2): [analyzing-github-actions-usage-across-org-repos](../GitHub/notebooks/analyzing-github-actions-usage-across-org-repos.ipynb), [comparing-api-approaches-release-automation](../GitHub/notebooks/comparing-api-approaches-release-automation.ipynb)
- **Dockerfiles** (1): [self-hosted-runner](../GitHub/dockerfiles/self-hosted-runner.Dockerfile)
- **Templates** (17): [bug_report](../GitHub/templates/github-repo-scaffold/.github/ISSUE_TEMPLATE/bug_report.yml), [documentation](../GitHub/templates/github-repo-scaffold/.github/ISSUE_TEMPLATE/documentation.yml), [feature_request](../GitHub/templates/github-repo-scaffold/.github/ISSUE_TEMPLATE/feature_request.yml)
  - _…and 14 more under `GitHub/` — browse the folder._

## GitHub Actions  ·  26 files

- **primer:** [0000-primer-github-actions](../GitHub Actions/notes/0000-primer-github-actions.md)
- **Notes** (5): [0000-primer-github-actions](../GitHub Actions/notes/0000-primer-github-actions.md), [2026-06-23-following-github-actions-quickstart](../GitHub Actions/notes/2026-06-23-following-github-actions-quickstart.md), [2026-07-13-primer-already-exists](../GitHub Actions/notes/2026-07-13-primer-already-exists.md)
  - _…and 2 more under `GitHub Actions/` — browse the folder._
- **Docs** (7): [ci](../GitHub Actions/docs/.github/workflows/ci.yml), [2026-08-07-github-actions-quickstart-tripups](../GitHub Actions/docs/2026-08-07-github-actions-quickstart-tripups.md), [choosing-between-artifacts-cache-external-storage](../GitHub Actions/docs/choosing-between-artifacts-cache-external-storage.md)
  - _…and 4 more under `GitHub Actions/` — browse the folder._
- **Snippets** (1): [2026-08-15-trigger-workflow-dispatch-poll-status](../GitHub Actions/snippets/2026-08-15-trigger-workflow-dispatch-poll-status.py)
- **Scripts** (4): [2026-07-11-install-gh-extension-and-list-runs](../GitHub Actions/scripts/2026-07-11-install-gh-extension-and-list-runs.sh), [2026-07-13-install-gh-actions-extension](../GitHub Actions/scripts/2026-07-13-install-gh-actions-extension.sh), [manage-secrets-across-repos](../GitHub Actions/scripts/manage-secrets-across-repos.py)
  - _…and 1 more under `GitHub Actions/` — browse the folder._
- **Configs** (5): [2026-06-23-first-ci-workflow-with-env-and-secrets](../GitHub Actions/configs/2026-06-23-first-ci-workflow-with-env-and-secrets.yaml), [2026-07-11-first-ci-workflow-hello](../GitHub Actions/configs/2026-07-11-first-ci-workflow-hello.yaml), [2026-07-13-hello-workflow](../GitHub Actions/configs/2026-07-13-hello-workflow.yaml)
  - _…and 2 more under `GitHub Actions/` — browse the folder._
- **Dockerfiles** (1): [custom-runner](../GitHub Actions/dockerfiles/custom-runner.Dockerfile)
- **Templates** (3): [README](../GitHub Actions/templates/multi-env-deploy/README.md), [deploy-caller](../GitHub Actions/templates/multi-env-deploy/deploy-caller.yml), [reusable-deploy](../GitHub Actions/templates/multi-env-deploy/reusable-deploy.yml)

## GitLab CI  ·  26 files

- **primer:** [0000-primer-gitlab-ci-cd](../GitLab CI/notes/0000-primer-gitlab-ci-cd.md)
- **Notes** (4): [.gitlab-ci](../GitLab CI/notes/.gitlab-ci.yml), [0000-primer-gitlab-ci-cd](../GitLab CI/notes/0000-primer-gitlab-ci-cd.md), [2026-06-24-following-gitlab-ci-quickstart](../GitLab CI/notes/2026-06-24-following-gitlab-ci-quickstart.md)
  - _…and 1 more under `GitLab CI/` — browse the folder._
- **Docs** (2): [gitlab-ci-cd-pipeline-library-patterns](../GitLab CI/docs/gitlab-ci-cd-pipeline-library-patterns.md), [gitlab-ci-cd-with-kubernetes](../GitLab CI/docs/gitlab-ci-cd-with-kubernetes.md)
- **Snippets** (1): [2026-09-20-trigger-pipeline-and-poll-jobs](../GitLab CI/snippets/2026-09-20-trigger-pipeline-and-poll-jobs.sh)
- **Scripts** (5): [2026-06-22-install-runner-and-register](../GitLab CI/scripts/2026-06-22-install-runner-and-register.sh), [2026-06-24-run-first-local-pipeline](../GitLab CI/scripts/2026-06-24-run-first-local-pipeline.sh), [2026-09-21-local-ci-pipeline-validator](../GitLab CI/scripts/2026-09-21-local-ci-pipeline-validator.sh)
  - _…and 2 more under `GitLab CI/` — browse the folder._
- **Configs** (5): [2026-06-22-first-pipeline](../GitLab CI/configs/2026-06-22-first-pipeline.yaml), [2026-09-20-minimal-pipeline-stages-cache-artifacts](../GitLab CI/configs/2026-09-20-minimal-pipeline-stages-cache-artifacts.yaml), [2026-09-22-multi-project-pipeline-with-triggers](../GitLab CI/configs/2026-09-22-multi-project-pipeline-with-triggers.yaml)
  - _…and 2 more under `GitLab CI/` — browse the folder._
- **Dockerfiles** (1): [gitlab-runner-dind-kaniko](../GitLab CI/dockerfiles/gitlab-runner-dind-kaniko.Dockerfile)
- **Templates** (8): [.gitlab-ci](../GitLab CI/templates/modular-pipeline-repo/.gitlab-ci.yml), [build](../GitLab CI/templates/modular-pipeline-repo/.gitlab/ci/build.yml), [deploy](../GitLab CI/templates/modular-pipeline-repo/.gitlab/ci/deploy.yml)
  - _…and 5 more under `GitLab CI/` — browse the folder._

## Grafana  ·  13 files

- **primer:** [0000-primer-grafana](../graf/notes/0000-primer-grafana.md)
- **Notes** (4): [0000-primer-grafana](../graf/notes/0000-primer-grafana.md), [2026-09-25-explore-grafana-ui](../graf/notes/2026-09-25-explore-grafana-ui.md), [2026-09-29-grafana-quickstart-trip-ups](../graf/notes/2026-09-29-grafana-quickstart-trip-ups.md)
  - _…and 1 more under `Grafana/` — browse the folder._
- **Docs** (3): [2026-09-25-grafana-coverage-and-topics](../graf/docs/2026-09-25-grafana-coverage-and-topics.md), [2026-09-25-grafana-navigation-dedup](../graf/docs/2026-09-25-grafana-navigation-dedup.md), [how-i-wired-grafana-into-prometheus-and-alertmanager-for-unified-metrics-and-alert-visibility](../graf/docs/how-i-wired-grafana-into-prometheus-and-alertmanager-for-unified-metrics-and-alert-visibility.md)
- **Scripts** (2): [2026-09-25-install-grafana-with-docker](../graf/scripts/2026-09-25-install-grafana-with-docker.sh), [build-multi-panel-service-dashboard-via-http-api](../graf/scripts/build-multi-panel-service-dashboard-via-http-api.py)
- **Configs** (4): [app-overview-dashboard](../Grafana/configs/app-overview-dashboard.json), [dashboards-provider](../Grafana/configs/dashboards-provider.yaml), [prometheus-datasource](../Grafana/configs/prometheus-datasource.yaml)
  - _…and 1 more under `Grafana/` — browse the folder._

## Grafana Cloud  ·  8 files

- **Notes** (2): [2026-09-30-first-hosted-dashboard](../grafc/notes/2026-09-30-first-hosted-dashboard.md), [2026-10-13-grafana-cloud-quickstart-trip-ups](../grafc/notes/2026-10-13-grafana-cloud-quickstart-trip-ups.md)
- **Snippets** (1): [2026-09-30-first-dashboard-over-http](../grafc/snippets/2026-09-30-first-dashboard-over-http.js)
- **Scripts** (1): [2026-10-19-create-stack-and-send-metrics](../grafc/scripts/2026-10-19-create-stack-and-send-metrics.py)
- **Configs** (4): [grafana-cloud-datasource](../Grafana Cloud/configs/grafana-cloud-datasource.yaml), [prometheus-remote-write-grafana-cloud](../Grafana Cloud/configs/prometheus-remote-write-grafana-cloud.yaml), [2026-09-30-minimal-metrics-scrape-config](../grafc/configs/2026-09-30-minimal-metrics-scrape-config.yaml)
  - _…and 1 more under `Grafana Cloud/` — browse the folder._

## HashiCorp Vault  ·  12 files

- **primer:** [0000-primer-vlt](../vlt/notes/0000-primer-vlt.md)
- **Notes** (3): [0000-primer-vlt](../vlt/notes/0000-primer-vlt.md), [2026-09-19-explore-vault-cli-secrets-policies](../vlt/notes/2026-09-19-explore-vault-cli-secrets-policies.md), [2026-10-07-vault-quickstart-trip-ups](../vlt/notes/2026-10-07-vault-quickstart-trip-ups.md)
- **Docs** (2): [2026-09-19-vlt-readme-layout-and-coverage](../vlt/docs/2026-09-19-vlt-readme-layout-and-coverage.md), [vault-agent-secret-injection](../vlt/docs/vault-agent-secret-injection.md)
- **Scripts** (4): [2026-09-19-install-vault-cli-and-start-dev-server](../vlt/scripts/2026-09-19-install-vault-cli-and-start-dev-server.sh), [2026-09-30-install-vault-and-first-secrets-engine](../vlt/scripts/2026-09-30-install-vault-and-first-secrets-engine.sh), [2026-10-07-write-read-list-kv-v2-secret](../vlt/scripts/2026-10-07-write-read-list-kv-v2-secret.py)
  - _…and 1 more under `Vault/` — browse the folder._
- **Configs** (3): [app-read-only-policy](../Vault/configs/app-read-only-policy.hcl), [2026-10-07-minimal-read-only-policy-bound-to-group](../vlt/configs/2026-10-07-minimal-read-only-policy-bound-to-group.hcl), [vault-approle](../vlt/configs/vault-approle.hcl)

## Helm  ·  63 files

- **primer:** [0000-primer-helm](../Helm/notes/0000-primer-helm.md)
- **Notes** (3): [0000-primer-helm](../Helm/notes/0000-primer-helm.md), [2026-08-07-helm-quickstart-tripups](../Helm/notes/2026-08-07-helm-quickstart-tripups.md), [values](../Helm/notes/values.yaml)
- **Docs** (6): [2026-07-22-helm-added-to-readme](../Helm/docs/2026-07-22-helm-added-to-readme.md), [2026-07-25-add-helm-to-readme-layout-and-coverage](../Helm/docs/2026-07-25-add-helm-to-readme-layout-and-coverage.md), [2026-07-25-helm-readme-already-documented](../Helm/docs/2026-07-25-helm-readme-already-documented.md)
  - _…and 3 more under `Helm/` — browse the folder._
- **Snippets** (1): [2026-08-11-nginx-helm-chart-custom-values](../Helm/snippets/2026-08-11-nginx-helm-chart-custom-values.sh)
- **Scripts** (5): [2026-07-23-install-helm-and-explore-cli](../Helm/scripts/2026-07-23-install-helm-and-explore-cli.sh), [demo-web-service-chart](../Helm/scripts/demo-web-service-chart.sh), [dummy-test](../Helm/scripts/dummy-test.sh)
  - _…and 2 more under `Helm/` — browse the folder._
- **Configs** (5): [2026-07-23-first-helm-chart-inspection](../Helm/configs/2026-07-23-first-helm-chart-inspection.yaml), [2026-08-29-live-values](../Helm/configs/2026-08-29-live-values.yaml), [2026-08-30-production-deployment-values](../Helm/configs/2026-08-30-production-deployment-values.yaml)
  - _…and 2 more under `Helm/` — browse the folder._
- **Manifests** (15): [Chart](../Helm/manifests/demo-chart/Chart.yaml), [README](../Helm/manifests/demo-chart/README.md), [_helpers](../Helm/manifests/demo-chart/templates/_helpers.tpl)
  - _…and 12 more under `Helm/` — browse the folder._
- **Notebooks** (1): [release-lifecycle-drill](../Helm/notebooks/release-lifecycle-drill.ipynb)
- **Templates** (27): [Chart](../Helm/templates/helm-library-scaffold/Chart.yaml), [README](../Helm/templates/helm-library-scaffold/README.md), [_helpers](../Helm/templates/helm-library-scaffold/templates/_helpers.tpl)
  - _…and 24 more under `Helm/` — browse the folder._

## Jenkins  ·  4 files

- **primer:** [0000-primer-jenkins](../jnk/notes/0000-primer-jenkins.md)
- **Notes** (2): [0000-primer-jenkins](../jnk/notes/0000-primer-jenkins.md), [2026-10-27-install-jenkins-and-run-first-cli-command](../jnk/notes/2026-10-27-install-jenkins-and-run-first-cli-command.md)
- **Scripts** (2): [Jenkinsfile](../Jenkins/scripts/Jenkinsfile), [2026-10-27-trigger-first-jenkins-job-via-cli](../jnk/scripts/2026-10-27-trigger-first-jenkins-job-via-cli.sh)

## Kubernetes  ·  104 files

- **primer:** [0000-primer-kubernetes](../Kubernetes/notes/0000-primer-kubernetes.md)
- **Notes** (10): [0000-primer-kubernetes](../Kubernetes/notes/0000-primer-kubernetes.md), [2026-06-06-exploring-kubectl](../Kubernetes/notes/2026-06-06-exploring-kubectl.md), [2026-06-08-kubernetes-interactive-tutorial](../Kubernetes/notes/2026-06-08-kubernetes-interactive-tutorial.md)
  - _…and 7 more under `Kubernetes/` — browse the folder._
- **Docs** (6): [gateway-api-migration-from-ingress](../Kubernetes/docs/gateway-api-migration-from-ingress.md), [ingress-path-based-routing](../Kubernetes/docs/ingress-path-based-routing.md), [ingress](../Kubernetes/docs/ingress.yaml)
  - _…and 3 more under `Kubernetes/` — browse the folder._
- **Snippets** (2): [2026-09-18-first-pod-and-service-with-kubectl](../Kubernetes/snippets/2026-09-18-first-pod-and-service-with-kubectl.sh), [pod-troubleshoot-shell](../Kubernetes/snippets/pod-troubleshoot-shell.sh)
- **Scripts** (5): [custom-resource-reconciliation-controller](../Kubernetes/scripts/custom-resource-reconciliation-controller.go), [inject-failure](../Kubernetes/scripts/inject-failure.sh), [install-kind-and-first-cluster](../Kubernetes/scripts/install-kind-and-first-cluster.sh)
  - _…and 2 more under `Kubernetes/` — browse the folder._
- **Configs** (2): [2026-08-12-deployment-service-go-app-with-probes](../Kubernetes/configs/2026-08-12-deployment-service-go-app-with-probes.yaml), [incident-runbook](../Kubernetes/configs/incident-runbook.yaml)
- **Manifests** (7): [2026-06-15-configmap-secret-mounted-pod](../Kubernetes/manifests/2026-06-15-configmap-secret-mounted-pod.yaml), [cluster-api-bootstrap](../Kubernetes/manifests/cluster-api-bootstrap.yaml), [deployment-service-with-probes-limits](../Kubernetes/manifests/deployment-service-with-probes-limits.yaml)
  - _…and 4 more under `Kubernetes/` — browse the folder._
- **Notebooks** (2): [2026-09-07-comparing-kubernetes-workload-types](../Kubernetes/notebooks/2026-09-07-comparing-kubernetes-workload-types.ipynb), [comparing-kubernetes-workload-types](../Kubernetes/notebooks/comparing-kubernetes-workload-types.ipynb)
- **Templates** (70): [Chart](../Kubernetes/templates/k8s-deployment-helm-chart-kustomize-overlay/helm/Chart.yaml), [_helpers](../Kubernetes/templates/k8s-deployment-helm-chart-kustomize-overlay/helm/templates/_helpers.tpl), [deployment](../Kubernetes/templates/k8s-deployment-helm-chart-kustomize-overlay/helm/templates/deployment.yaml)
  - _…and 67 more under `Kubernetes/` — browse the folder._

## OpenTelemetry  ·  12 files

- **primer:** [0000-primer-opentelemetry](../otel/notes/0000-primer-opentelemetry.md)
- **Notes** (2): [0000-primer-opentelemetry](../otel/notes/0000-primer-opentelemetry.md), [2026-09-30-quickstart-trip-ups](../otel/notes/2026-09-30-quickstart-trip-ups.md)
- **Docs** (2): [2026-09-25-opentelemetry-readme-coverage](../otel/docs/2026-09-25-opentelemetry-readme-coverage.md), [context-propagation-w3c-vs-b3](../otel/docs/context-propagation-w3c-vs-b3.md)
- **Snippets** (2): [2026-09-26-first-trace-span](../otel/snippets/2026-09-26-first-trace-span.py), [2026-09-30-instrumented-http-server](../otel/snippets/2026-09-30-instrumented-http-server.go)
- **Scripts** (3): [demo-app](../OpenTelemetry/scripts/demo-app.py), [2026-09-26-install-collector-and-run-otlp-pipeline](../otel/scripts/2026-09-26-install-collector-and-run-otlp-pipeline.sh), [custom-span-processor-resource-detector](../otel/scripts/custom-span-processor-resource-detector.py)
- **Configs** (3): [collector-debug](../OpenTelemetry/configs/collector-debug.yaml), [2026-09-30-collector-otlp-export](../otel/configs/2026-09-30-collector-otlp-export.yaml), [collector-otlp-real-pipeline](../otel/configs/collector-otlp-real-pipeline.yaml)

## OpenTofu  ·  19 files

- **primer:** [0000-primer-opentofu](../OpenTofu/notes/0000-primer-opentofu.md)
- **Notes** (2): [0000-primer-opentofu](../OpenTofu/notes/0000-primer-opentofu.md), [2026-08-21-opentofu-quickstart-trip-ups](../OpenTofu/notes/2026-08-21-opentofu-quickstart-trip-ups.md)
- **Docs** (4): [2026-08-25-state-management-tutorial-notes](../OpenTofu/docs/2026-08-25-state-management-tutorial-notes.md), [backup](../OpenTofu/docs/backup.json), [opentofu-provider-development-custom-provider](../OpenTofu/docs/opentofu-provider-development-custom-provider.md)
  - _…and 1 more under `OpenTofu/` — browse the folder._
- **Scripts** (3): [2026-07-18-install-opentofu-and-verify](../OpenTofu/scripts/2026-07-18-install-opentofu-and-verify.sh), [s3-dynamodb-remote-state-bootstrap](../OpenTofu/scripts/s3-dynamodb-remote-state-bootstrap.sh), [tofu-plan-apply-with-policy-checks](../OpenTofu/scripts/tofu-plan-apply-with-policy-checks.sh)
- **Configs** (2): [2026-07-18-minimal-local-config](../OpenTofu/configs/2026-07-18-minimal-local-config.tf), [2026-08-25-minimal-local-backend](../OpenTofu/configs/2026-08-25-minimal-local-backend.hcl)
- **Notebooks** (2): [comparing-opentofu-and-terraform-aws-provisioning](../OpenTofu/notebooks/comparing-opentofu-and-terraform-aws-provisioning.ipynb), [comparing-opentofu-and-terraform-state-management](../OpenTofu/notebooks/comparing-opentofu-and-terraform-state-management.ipynb)
- **Templates** (6): [README](../OpenTofu/templates/aws-reusable-module/README.md), [main](../OpenTofu/templates/aws-reusable-module/examples/basic/main.tf), [main](../OpenTofu/templates/aws-reusable-module/main.tf)
  - _…and 3 more under `OpenTofu/` — browse the folder._

## Prometheus  ·  40 files

- **primer:** [0000-primer-prometheus](../Prometheus/notes/0000-primer-prometheus.md)
- **Notes** (2): [0000-primer-prometheus](../Prometheus/notes/0000-primer-prometheus.md), [2026-09-05-prometheus-getting-started-trip-ups](../Prometheus/notes/2026-09-05-prometheus-getting-started-trip-ups.md)
- **Docs** (4): [alertmanager-pagerduty-oncall-rotations](../Prometheus/docs/alertmanager-pagerduty-oncall-rotations.md), [prometheus-kubernetes-integration](../Prometheus/docs/prometheus-kubernetes-integration.md), [prometheus-recording-rules-and-alert-reference](../Prometheus/docs/prometheus-recording-rules-and-alert-reference.md)
  - _…and 1 more under `Prometheus/` — browse the folder._
- **Snippets** (1): [2026-09-05-promql-target-health-check](../Prometheus/snippets/2026-09-05-promql-target-health-check.sh)
- **Scripts** (6): [2026-07-23-install-prometheus-and-verify-metrics](../Prometheus/scripts/2026-07-23-install-prometheus-and-verify-metrics.sh), [2026-10-29-prometheus-alerting-rule-validation](../Prometheus/scripts/2026-10-29-prometheus-alerting-rule-validation.sh), [custom-app-exporter](../Prometheus/scripts/custom-app-exporter.py)
  - _…and 3 more under `Prometheus/` — browse the folder._
- **Configs** (5): [2026-07-23-minimal-scrape-config](../Prometheus/configs/2026-07-23-minimal-scrape-config.yml), [2026-09-05-minimal-container-monitoring-config](../Prometheus/configs/2026-09-05-minimal-container-monitoring-config.yml), [production-prometheus](../Prometheus/configs/production-prometheus.yml)
  - _…and 2 more under `Prometheus/` — browse the folder._
- **Manifests** (3): [production-prometheus-ha](../Prometheus/manifests/production-prometheus-ha.yaml), [production-prometheus-ha](../pro/manifests/production-prometheus-ha.yaml), [prometheus-grafana-stack-deployment](../pro/manifests/prometheus-grafana-stack-deployment.yaml)
- **Notebooks** (1): [querying-prometheus-with-promql-step-through](../Prometheus/notebooks/querying-prometheus-with-promql-step-through.ipynb)
- **Templates** (18): [.env](../Prometheus/templates/prometheus-alertmanager-grafana-stack/.env.example), [README](../Prometheus/templates/prometheus-alertmanager-grafana-stack/README.md), [alertmanager](../Prometheus/templates/prometheus-alertmanager-grafana-stack/alertmanager.yml)
  - _…and 15 more under `Prometheus/` — browse the folder._

## Pulumi  ·  25 files

- **primer:** [0000-primer-plm](../plm/notes/0000-primer-plm.md)
- **Notes** (2): [0000-primer-plm](../plm/notes/0000-primer-plm.md), [2026-09-30-pulumi-quickstart-trip-ups](../plm/notes/2026-09-30-pulumi-quickstart-trip-ups.md)
- **Docs** (2): [2026-09-20-plm-readme-layout-and-coverage](../plm/docs/2026-09-20-plm-readme-layout-and-coverage.md), [multi-stack-project-structure](../plm/docs/multi-stack-project-structure.md)
- **Snippets** (1): [2026-09-19-minimal-bucket-with-pulumi-python](../plm/snippets/2026-09-19-minimal-bucket-with-pulumi-python.py)
- **Scripts** (4): [2026-09-19-install-pulumi-cli-and-init-project](../plm/scripts/2026-09-19-install-pulumi-cli-and-init-project.sh), [2026-09-30-create-s3-bucket-with-pulumi](../plm/scripts/2026-09-30-create-s3-bucket-with-pulumi.py), [network-component-vpc-subnets](../plm/scripts/network-component-vpc-subnets.py)
  - _…and 1 more under `Pulumi/` — browse the folder._
- **Configs** (3): [2026-09-30-minimal-pulumi-project-and-stack-config](../plm/configs/2026-09-30-minimal-pulumi-project-and-stack-config.yaml), [minimal-project-and-stack-config](../plm/configs/minimal-project-and-stack-config.yaml), [pulumi-yaml-and-stack-config-reference](../plm/configs/pulumi-yaml-and-stack-config-reference.yaml)
- **Templates** (13): [Pulumi.dev](../Pulumi/templates/pulumi-python-project-scaffold/Pulumi.dev.yaml), [Pulumi.prod](../Pulumi/templates/pulumi-python-project-scaffold/Pulumi.prod.yaml), [Pulumi](../Pulumi/templates/pulumi-python-project-scaffold/Pulumi.yaml)
  - _…and 10 more under `Pulumi/` — browse the folder._

## Terraform  ·  74 files

- **primer:** [0000-primer-terraform](../Terraform/notes/0000-primer-terraform.md)
- **Notes** (6): [0000-primer-terraform](../Terraform/notes/0000-primer-terraform.md), [2026-06-06-exploring-terraform-cli](../Terraform/notes/2026-06-06-exploring-terraform-cli.md), [2026-06-10-terraform-getting-started](../Terraform/notes/2026-06-10-terraform-getting-started.md)
  - _…and 3 more under `Terraform/` — browse the folder._
- **Docs** (8): [2026-06-29-terraform-workspaces-and-remote-state-locking](../Terraform/docs/2026-06-29-terraform-workspaces-and-remote-state-locking.md), [2026-09-17-coverage-correction](../Terraform/docs/2026-09-17-coverage-correction.md), [how-i-wired-terraform-workspaces-and-remote-state-locking](../Terraform/docs/how-i-wired-terraform-workspaces-and-remote-state-locking.md)
  - _…and 5 more under `Terraform/` — browse the folder._
- **Snippets** (3): [2026-08-17-scaffold-s3-bucket-module-remote-state](../Terraform/snippets/2026-08-17-scaffold-s3-bucket-module-remote-state.sh), [2026-09-04-terraform-cli-exploration](../Terraform/snippets/2026-09-04-terraform-cli-exploration.sh), [reusable-module-for-each-validation](../Terraform/snippets/reusable-module-for-each-validation.hcl)
- **Scripts** (4): [2026-06-12-bootstrap-terraform-project](../Terraform/scripts/2026-06-12-bootstrap-terraform-project.sh), [generate-ansible-inventory-from-terraform-state](../Terraform/scripts/generate-ansible-inventory-from-terraform-state.py), [install-and-init](../Terraform/scripts/install-and-init.sh)
  - _…and 1 more under `Terraform/` — browse the folder._
- **Configs** (10): [2026-06-12-tried-local-with-vars](../Terraform/configs/2026-06-12-tried-local-with-vars.tf), [2026-09-19-local-file-random-provider](../Terraform/configs/2026-09-19-local-file-random-provider.hcl), [local-file](../Terraform/configs/local-file.tf)
  - _…and 7 more under `Terraform/` — browse the folder._
- **Manifests** (2): [reusable-vpc-module](../Terraform/manifests/reusable-vpc-module.hcl), [simple-ec2-app](../Terraform/manifests/simple-ec2-app.tf)
- **Notebooks** (2): [2026-07-02-comparing-for-each-vs-count](../Terraform/notebooks/2026-07-02-comparing-for-each-vs-count.ipynb), [comparing-terraform-vs-opentofu](../Terraform/notebooks/comparing-terraform-vs-opentofu.ipynb)
- **Templates** (39): [README](../Terraform/templates/multi-environment-terraform-workspaces-remote-state/README.md), [backend](../Terraform/templates/multi-environment-terraform-workspaces-remote-state/environments/dev/backend.tf), [terraform](../Terraform/templates/multi-environment-terraform-workspaces-remote-state/environments/dev/terraform.tfvars)
  - _…and 36 more under `Terraform/` — browse the folder._

## Trivy  ·  17 files

- **primer:** [0000-primer-trivy](../Trivy/notes/0000-primer-trivy.md)
- **Notes** (5): [0000-primer-trivy](../Trivy/notes/0000-primer-trivy.md), [2026-06-25-exploring-trivy-cli](../Trivy/notes/2026-06-25-exploring-trivy-cli.md), [2026-08-14-trivy-quickstart-trip-ups](../Trivy/notes/2026-08-14-trivy-quickstart-trip-ups.md)
  - _…and 2 more under `Trivy/` — browse the folder._
- **Docs** (2): [choosing-scan-modes-and-pipeline-wiring](../Trivy/docs/choosing-scan-modes-and-pipeline-wiring.md), [trivy-sbom-generation-and-vulnerability-reporting](../Trivy/docs/trivy-sbom-generation-and-vulnerability-reporting.md)
- **Snippets** (2): [2026-07-12-trivy-python-wrapper](../Trivy/snippets/2026-07-12-trivy-python-wrapper.py), [2026-08-16-scan-image-fail-critical-cves](../Trivy/snippets/2026-08-16-scan-image-fail-critical-cves.py)
- **Scripts** (5): [2026-06-26-scanned-first-container-image](../Trivy/scripts/2026-06-26-scanned-first-container-image.sh), [2026-07-12-install-trivy-and-scan-filesystem](../Trivy/scripts/2026-07-12-install-trivy-and-scan-filesystem.sh), [scan-images-from-file-consolidated-sarif](../Trivy/scripts/scan-images-from-file-consolidated-sarif.sh)
  - _…and 2 more under `Trivy/` — browse the folder._
- **Configs** (3): [2026-08-12-trivy-config](../Trivy/configs/2026-08-12-trivy-config.yaml), [2026-08-27-trivy-config-with-scan-policies](../Trivy/configs/2026-08-27-trivy-config-with-scan-policies.yaml), [trivy-operator-admission-control](../Trivy/configs/trivy-operator-admission-control.yaml)

