# Topics

> A map of what's here. For a beginner-to-advanced reading order, see [learning-path.md](learning-path.md).

## AWS  ·  25 files

- **primer:** [0000-primer-aws](../AWS/notes/0000-primer-aws.md)
- **Notes** (2): [2026-07-13-primer-already-exists](../AWS/notes/2026-07-13-primer-already-exists.md), [0000-primer-aws](../AWS/notes/0000-primer-aws.md)
- **Docs** (2): [iam-policy-least-privilege-walkthrough](../AWS/docs/iam-policy-least-privilege-walkthrough.md), [iam-cross-account-roles-least-privilege](../AWS/docs/iam-cross-account-roles-least-privilege.md)
- **Snippets** (3): [2026-09-21-create-s3-bucket-and-upload-object](../AWS/snippets/2026-09-21-create-s3-bucket-and-upload-object.py), [2026-08-16-list-and-tag-ec2-instances](../AWS/snippets/2026-08-16-list-and-tag-ec2-instances.sh), [2026-08-12-list-ec2-and-s3](../AWS/snippets/2026-08-12-list-ec2-and-s3.sh)
- **Scripts** (7): [vpc-with-private-endpoints](../AWS/scripts/vpc-with-private-endpoints.py), [build-vpc-ec2-rds-stack](../AWS/scripts/build-vpc-ec2-rds-stack.py), [2026-08-15-deploy-static-website-to-s3](../AWS/scripts/2026-08-15-deploy-static-website-to-s3.sh)
  - _…and 4 more under `AWS/` — browse the folder._
- **Configs** (3): [ecs-service-deployment-blue-green](../AWS/configs/ecs-service-deployment-blue-green.yaml), [2026-07-13-minimal-aws-config](../AWS/configs/2026-07-13-minimal-aws-config.ini), [2026-07-12-minimal-aws-config](../AWS/configs/2026-07-12-minimal-aws-config.ini)
- **Notebooks** (1): [comparing-deployment-approaches-boto3-cloudformation-cdk](../AWS/notebooks/comparing-deployment-approaches-boto3-cloudformation-cdk.ipynb)
- **Templates** (7): [variables](../aws/templates/aws-control-tower-landing-zone/variables.tf), [outputs](../aws/templates/aws-control-tower-landing-zone/outputs.tf), [main](../aws/templates/aws-control-tower-landing-zone/main.tf)
  - _…and 4 more under `AWS/` — browse the folder._

## Ansible  ·  114 files

- **primer:** [0000-primer-ansible](../Ansible/notes/0000-primer-ansible.md)
- **Notes** (10): [all](../Ansible/notes/group_vars/all.yml), [ansible](../Ansible/notes/ansible.cfg), [2026-09-04-ansible-quickstart-trip-ups](../Ansible/notes/2026-09-04-ansible-quickstart-trip-ups.md)
  - _…and 7 more under `Ansible/` — browse the folder._
- **Docs** (7): [integrating-ansible-with-network-devices](../Ansible/docs/integrating-ansible-with-network-devices.md), [integrated-ansible-docker-ci-pipeline-testing](../Ansible/docs/integrated-ansible-docker-ci-pipeline-testing.md), [ansible-upgrade-playbook-and-preflight-checks](../Ansible/docs/ansible-upgrade-playbook-and-preflight-checks.md)
  - _…and 4 more under `Ansible/` — browse the folder._
- **Snippets** (2): [nginx-playbook](../Ansible/snippets/nginx-playbook.yaml), [2026-08-12-lint-ansible-playbook](../Ansible/snippets/2026-08-12-lint-ansible-playbook.py)
- **Scripts** (4): [scan-ansible-antipatterns](../Ansible/scripts/scan-ansible-antipatterns.py), [run-first-playbook](../Ansible/scripts/run-first-playbook.sh), [install-and-first-adhoc](../Ansible/scripts/install-and-first-adhoc.sh)
  - _…and 1 more under `Ansible/` — browse the folder._
- **Configs** (10): [nginx-webserver](../Ansible/configs/nginx-webserver.yaml), [lab-inventory](../Ansible/configs/lab-inventory.ini), [docker-python-setup](../Ansible/configs/docker-python-setup.yaml)
  - _…and 7 more under `Ansible/` — browse the folder._
- **Manifests** (10): [playbook-migration](../ans/manifests/playbook-migration.yaml), [main](../Ansible/manifests/roles/webserver/tasks/main.yaml), [main](../Ansible/manifests/roles/webserver/handlers/main.yaml)
  - _…and 7 more under `Ansible/` — browse the folder._
- **Notebooks** (2): [comparing-execution-patterns-block-rescue-serial](../Ansible/notebooks/comparing-execution-patterns-block-rescue-serial.ipynb), [ansible-variable-precedence](../Ansible/notebooks/ansible-variable-precedence.ipynb)
- **Dockerfiles** (1): [ansible-control-node](../Ansible/dockerfiles/ansible-control-node.Dockerfile)
- **Templates** (68): [main](../Ansible/templates/production-ansible-project/roles/webserver/vars/main.yml), [site.conf](../Ansible/templates/production-ansible-project/roles/webserver/templates/site.conf.j2), [nginx.conf](../Ansible/templates/production-ansible-project/roles/webserver/templates/nginx.conf.j2)
  - _…and 65 more under `Ansible/` — browse the folder._

## ArgoCD  ·  27 files

- **primer:** [0000-primer-argocd](../ArgoCD/notes/0000-primer-argocd.md)
- **Notes** (3): [install](../ArgoCD/notes/install.yaml), [2026-08-11-argocd-quickstart](../ArgoCD/notes/2026-08-11-argocd-quickstart.md), [0000-primer-argocd](../ArgoCD/notes/0000-primer-argocd.md)
- **Docs** (2): [how-i-wired-argocd-with-github-for-gitops-deployment](../ArgoCD/docs/how-i-wired-argocd-with-github-for-gitops-deployment.md), [argocd-vault-external-secrets](../ArgoCD/docs/argocd-vault-external-secrets.md)
- **Snippets** (1): [2026-09-09-sync-app-and-verify-health](../ArgoCD/snippets/2026-09-09-sync-app-and-verify-health.sh)
- **Scripts** (3): [build-argocd-application-from-scratch](../ArgoCD/scripts/build-argocd-application-from-scratch.sh), [argocd-application-helper](../ArgoCD/scripts/argocd-application-helper.py), [2026-07-23-install-argocd-and-access-ui](../ArgoCD/scripts/2026-07-23-install-argocd-and-access-ui.sh)
- **Configs** (3): [guestbook-applicationset-multi-cluster](../ArgoCD/configs/guestbook-applicationset-multi-cluster.yaml), [2026-08-11-guestbook-applicationset](../ArgoCD/configs/2026-08-11-guestbook-applicationset.yaml), [2026-07-23-first-application-manifest](../ArgoCD/configs/2026-07-23-first-application-manifest.yaml)
- **Manifests** (2): [multi-cluster-fleet-applicationset](../ArgoCD/manifests/multi-cluster-fleet-applicationset.yaml), [deployment](../ArgoCD/manifests/guestbook/deployment.yaml)
- **Templates** (13): [values](../ArgoCD/templates/multi-cluster-gitops-repo/overlays/staging/values.yaml), [kustomization](../ArgoCD/templates/multi-cluster-gitops-repo/overlays/staging/kustomization.yaml), [values](../ArgoCD/templates/multi-cluster-gitops-repo/overlays/prod/values.yaml)
  - _…and 10 more under `ArgoCD/` — browse the folder._

## Azure  ·  28 files

- **primer:** [0000-primer-azure](../Azure/notes/0000-primer-azure.md)
- **Notes** (4): [2026-09-18-first-login-and-resource-list](../Azure/notes/2026-09-18-first-login-and-resource-list.md), [2026-08-23-azure-quickstart-trip-ups](../Azure/notes/2026-08-23-azure-quickstart-trip-ups.md), [2026-08-16-azure-cli-quickstart-trip-ups](../Azure/notes/2026-08-16-azure-cli-quickstart-trip-ups.md)
  - _…and 1 more under `Azure/` — browse the folder._
- **Docs** (2): [comparing-azure-cli-bicep-python-sdk](../Azure/docs/comparing-azure-cli-bicep-python-sdk.md), [azure-devops-pipeline-bicep-integration](../Azure/docs/azure-devops-pipeline-bicep-integration.md)
- **Snippets** (3): [2026-09-16-create-vnet-nsg-and-linux-vm](../Azure/snippets/2026-09-16-create-vnet-nsg-and-linux-vm.sh), [2026-08-23-create-resource-group-and-list-regions](../Azure/snippets/2026-08-23-create-resource-group-and-list-regions.sh), [2026-07-13-create-resource-group-and-list-regions](../Azure/snippets/2026-07-13-create-resource-group-and-list-regions.sh)
- **Scripts** (5): [resource-group-cleanup](../Azure/scripts/resource-group-cleanup.sh), [cleanup-resource-groups](../Azure/scripts/cleanup-resource-groups.sh), [azure-vm-scale-set-autoscaling](../Azure/scripts/azure-vm-scale-set-autoscaling.sh)
  - _…and 2 more under `Azure/` — browse the folder._
- **Configs** (2): [azure-key-vault-access-policy](../az/configs/azure-key-vault-access-policy.json), [container-apps-microservices](../Azure/configs/container-apps-microservices.yaml)
- **Manifests** (2): [container-apps-multi-service-deployment](../az/manifests/container-apps-multi-service-deployment.yaml), [production-aks-cluster](../Azure/manifests/production-aks-cluster.bicep)
- **Templates** (10): [aks-cluster](../Azure/templates/aks-cluster-with-addons/modules/aks-cluster.bicep), [policy](../Azure/templates/aks-cluster-with-addons/modules/addons/policy.bicep), [network-policy](../Azure/templates/aks-cluster-with-addons/modules/addons/network-policy.bicep)
  - _…and 7 more under `Azure/` — browse the folder._

## Docker  ·  58 files

- **primer:** [0000-primer-docker](../Docker/notes/0000-primer-docker.md)
- **Notes** (6): [compose](../Docker/notes/compose.yaml), [2026-08-12-docker-tutorial-tripups](../Docker/notes/2026-08-12-docker-tutorial-tripups.md), [2026-06-07-docker-compose-quickstart](../Docker/notes/2026-06-07-docker-compose-quickstart.md)
  - _…and 3 more under `Docker/` — browse the folder._
- **Docs** (11): [docker-production-hardening-runbook](../docker/docs/docker-production-hardening-runbook.md), [package](../Docker/docs/package.json), [integrating-docker-with-kubernetes](../Docker/docs/integrating-docker-with-kubernetes.md)
  - _…and 8 more under `Docker/` — browse the folder._
- **Snippets** (2): [analyze-image-layers](../Docker/snippets/analyze-image-layers.py), [2026-08-12-build-run-and-cleanup](../Docker/snippets/2026-08-12-build-run-and-cleanup.py)
- **Scripts** (5): [multi-stage-go-dockerfile](../Docker/scripts/multi-stage-go-dockerfile.sh), [install-and-run-first-container](../Docker/scripts/install-and-run-first-container.sh), [install-and-run-container](../Docker/scripts/install-and-run-container.sh)
  - _…and 2 more under `Docker/` — browse the folder._
- **Configs** (1): [multi-service-app](../Docker/configs/multi-service-app.yaml)
- **Manifests** (9): [production-docker-deployment-with-ha](../docker/manifests/production-docker-deployment-with-ha.yaml), [docker-compose-multi-stage](../docker/manifests/docker-compose-multi-stage.yaml), [prometheus](../Docker/manifests/prometheus.yml)
  - _…and 6 more under `Docker/` — browse the folder._
- **Notebooks** (3): [comparing-docker-networking-drivers](../Docker/notebooks/comparing-docker-networking-drivers.ipynb), [comparing-docker-build-strategies](../Docker/notebooks/comparing-docker-build-strategies.ipynb), [comparing-compose-swarm-kubernetes-local-orchestration](../Docker/notebooks/comparing-compose-swarm-kubernetes-local-orchestration.ipynb)
- **Dockerfiles** (9): [tried-building-first-image](../Docker/dockerfiles/tried-building-first-image.Dockerfile), [simple-go-server](../Docker/dockerfiles/simple-go-server.Dockerfile), [production-ready-go-http-server](../Docker/dockerfiles/production-ready-go-http-server.Dockerfile)
  - _…and 6 more under `Docker/` — browse the folder._
- **Templates** (12): [compose](../Docker/templates/multi-service-compose-with-healthchecks/compose.yaml), [app](../Docker/templates/multi-service-compose-with-healthchecks/app/app.py), [Dockerfile](../Docker/templates/multi-service-compose-with-healthchecks/app/Dockerfile)
  - _…and 9 more under `Docker/` — browse the folder._

## Flux CD  ·  8 files

- **Notes** (2): [2026-09-30-flux-quickstart-trip-ups](../FluxCD/notes/2026-09-30-flux-quickstart-trip-ups.md), [2026-09-19-explore-flux-cli-command-surface](../FluxCD/notes/2026-09-19-explore-flux-cli-command-surface.md)
- **Docs** (2): [how-i-wired-flux-cd-with-github-for-gitops-deployment](../FluxCD/docs/how-i-wired-flux-cd-with-github-for-gitops-deployment.md), [2026-09-20-flux-cd-readme-coverage-and-topics-update](../FluxCD/docs/2026-09-20-flux-cd-readme-coverage-and-topics-update.md)
- **Scripts** (2): [bootstrap-flux-on-kind](../FluxCD/scripts/bootstrap-flux-on-kind.sh), [2026-09-19-install-flux-cli-and-run-flux-check-pre](../FluxCD/scripts/2026-09-19-install-flux-cli-and-run-flux-check-pre.sh)
- **Configs** (2): [helmrelease-image-automation](../FluxCD/configs/helmrelease-image-automation.yaml), [2026-09-30-minimal-gitrepository-and-kustomization](../FluxCD/configs/2026-09-30-minimal-gitrepository-and-kustomization.yaml)

## GCP  ·  15 files

- **primer:** [0000-primer-gcp](../GCP/notes/0000-primer-gcp.md)
- **Notes** (2): [2026-09-20-gcloud-sdk-quickstart-trip-ups](../GCP/notes/2026-09-20-gcloud-sdk-quickstart-trip-ups.md), [0000-primer-gcp](../GCP/notes/0000-primer-gcp.md)
- **Docs** (1): [2026-09-28-gcp-readme-coverage-and-topics](../GCP/docs/2026-09-28-gcp-readme-coverage-and-topics.md)
- **Snippets** (2): [2026-08-23-list-compute-and-gcs-with-gcloud](../GCP/snippets/2026-08-23-list-compute-and-gcs-with-gcloud.sh), [2026-07-16-list-compute-and-gcs-with-gcloud](../GCP/snippets/2026-07-16-list-compute-and-gcs-with-gcloud.sh)
- **Scripts** (6): [cloud-run-terraform-from-scratch](../gcp/scripts/cloud-run-terraform-from-scratch.py), [create-gcs-bucket-and-setup-iam](../GCP/scripts/create-gcs-bucket-and-setup-iam.sh), [build-cloud-run-service-terraform](../GCP/scripts/build-cloud-run-service-terraform.py)
  - _…and 3 more under `GCP/` — browse the folder._
- **Configs** (4): [gcloud-iam-config](../gcp/configs/gcloud-iam-config.yaml), [service-account-and-iam-config](../GCP/configs/service-account-and-iam-config.yaml), [2026-09-21-instance-template-with-startup-script](../GCP/configs/2026-09-21-instance-template-with-startup-script.yaml)
  - _…and 1 more under `GCP/` — browse the folder._

## Git  ·  85 files

- **primer:** [0000-primer-git](../Git/notes/0000-primer-git.md)
- **Notes** (6): [README](../Git/notes/README.md), [2026-08-11-git-branching-tutorial](../Git/notes/2026-08-11-git-branching-tutorial.md), [2026-06-07-git-branching-tutorial](../Git/notes/2026-06-07-git-branching-tutorial.md)
  - _…and 3 more under `Git/` — browse the folder._
- **Docs** (15): [git-production-rollback-and-recovery-runbook](../git/docs/git-production-rollback-and-recovery-runbook.md), [worktree-workflows-parallel-branches](../Git/docs/worktree-workflows-parallel-branches.md), [wiring-git-hooks-into-pre-commit-workflow](../Git/docs/wiring-git-hooks-into-pre-commit-workflow.md)
  - _…and 12 more under `Git/` — browse the folder._
- **Snippets** (1): [first-commit](../Git/snippets/first-commit.sh)
- **Scripts** (14): [pre-receive-hook-integrity-and-quota-enforcement](../git/scripts/pre-receive-hook-integrity-and-quota-enforcement.sh), [squash-wip-commits](../Git/scripts/squash-wip-commits.sh), [setup-gitattributes-filters-and-merge](../Git/scripts/setup-gitattributes-filters-and-merge.sh)
  - _…and 11 more under `Git/` — browse the folder._
- **Notebooks** (3): [merge-rebase-squash-comparison](../git/notebooks/merge-rebase-squash-comparison.ipynb), [merge-rebase-squash-comparison](../Git/notebooks/merge-rebase-squash-comparison.ipynb), [comparing-git-merge-strategies](../Git/notebooks/comparing-git-merge-strategies.ipynb)
- **Templates** (46): [setup-workflow](../Git/templates/git-workflow-automation/scripts/setup-workflow.sh), [semantic-version](../Git/templates/git-workflow-automation/scripts/semantic-version.sh), [install-hooks](../Git/templates/git-workflow-automation/scripts/install-hooks.sh)
  - _…and 43 more under `Git/` — browse the folder._

## GitHub  ·  56 files

- **primer:** [0000-primer-github](../GitHub/notes/0000-primer-github.md)
- **Notes** (11): [2026-09-19-gh-cli-quickstart-trip-ups](../GitHub/notes/2026-09-19-gh-cli-quickstart-trip-ups.md), [2026-06-19-primer-already-exists](../GitHub/notes/2026-06-19-primer-already-exists.md), [2026-06-15-hello-world-guide-and-github-flow](../GitHub/notes/2026-06-15-hello-world-guide-and-github-flow.md)
  - _…and 8 more under `GitHub/` — browse the folder._
- **Docs** (7): [release-automation-tags-milestones-and-releases-end-to-end](../GitHub/docs/release-automation-tags-milestones-and-releases-end-to-end.md), [protection](../GitHub/docs/protection.json), [how-i-wired-deploy-keys-vs-fine-grained-pats-for-cicd](../GitHub/docs/how-i-wired-deploy-keys-vs-fine-grained-pats-for-cicd.md)
  - _…and 4 more under `GitHub/` — browse the folder._
- **Snippets** (3): [open-pr-and-wait-for-ci](../GitHub/snippets/open-pr-and-wait-for-ci.sh), [list-repos-with-python](../GitHub/snippets/list-repos-with-python.py), [github-issues-api](../GitHub/snippets/github-issues-api.py)
- **Scripts** (7): [tried-commenting-on-first-issue](../GitHub/scripts/tried-commenting-on-first-issue.sh), [tried-auth-and-profile](../GitHub/scripts/tried-auth-and-profile.sh), [provision-repo-with-api](../GitHub/scripts/provision-repo-with-api.py)
  - _…and 4 more under `GitHub/` — browse the folder._
- **Configs** (7): [issue-templates-and-labels](../GitHub/configs/issue-templates-and-labels.yaml), [stale](../GitHub/configs/dot-github-repository/stale.yml), [labels](../GitHub/configs/dot-github-repository/labels.yaml)
  - _…and 4 more under `GitHub/` — browse the folder._
- **Manifests** (1): [github-environments-deployment-protection](../GitHub/manifests/github-environments-deployment-protection.yaml)
- **Notebooks** (2): [comparing-api-approaches-release-automation](../GitHub/notebooks/comparing-api-approaches-release-automation.ipynb), [analyzing-github-actions-usage-across-org-repos](../GitHub/notebooks/analyzing-github-actions-usage-across-org-repos.ipynb)
- **Dockerfiles** (1): [self-hosted-runner](../GitHub/dockerfiles/self-hosted-runner.Dockerfile)
- **Templates** (17): [SECURITY](../GitHub/templates/github-security-compliance/SECURITY.md), [README](../GitHub/templates/github-security-compliance/README.md), [COMPLIANCE](../GitHub/templates/github-security-compliance/COMPLIANCE.md)
  - _…and 14 more under `GitHub/` — browse the folder._

## GitHub Actions  ·  26 files

- **primer:** [0000-primer-github-actions](../GitHub Actions/notes/0000-primer-github-actions.md)
- **Notes** (5): [test](../GitHub Actions/notes/test.yml), [ci](../GitHub Actions/notes/ci.yml), [2026-07-13-primer-already-exists](../GitHub Actions/notes/2026-07-13-primer-already-exists.md)
  - _…and 2 more under `GitHub Actions/` — browse the folder._
- **Docs** (7): [test](../GitHub Actions/docs/test.yml), [github-actions-oidc-with-aws](../GitHub Actions/docs/github-actions-oidc-with-aws.md), [composite-actions-vs-reusable-workflows](../GitHub Actions/docs/composite-actions-vs-reusable-workflows.md)
  - _…and 4 more under `GitHub Actions/` — browse the folder._
- **Snippets** (1): [2026-08-15-trigger-workflow-dispatch-poll-status](../GitHub Actions/snippets/2026-08-15-trigger-workflow-dispatch-poll-status.py)
- **Scripts** (4): [self-hosted-runner-registration-cleanup](../GitHub Actions/scripts/self-hosted-runner-registration-cleanup.sh), [manage-secrets-across-repos](../GitHub Actions/scripts/manage-secrets-across-repos.py), [2026-07-13-install-gh-actions-extension](../GitHub Actions/scripts/2026-07-13-install-gh-actions-extension.sh)
  - _…and 1 more under `GitHub Actions/` — browse the folder._
- **Configs** (5): [reusable-deployment-workflow-environment-gates-approval](../GitHub Actions/configs/reusable-deployment-workflow-environment-gates-approval.yaml), [2026-08-07-matrix-node-workflow](../GitHub Actions/configs/2026-08-07-matrix-node-workflow.yaml), [2026-07-13-hello-workflow](../GitHub Actions/configs/2026-07-13-hello-workflow.yaml)
  - _…and 2 more under `GitHub Actions/` — browse the folder._
- **Dockerfiles** (1): [custom-runner](../GitHub Actions/dockerfiles/custom-runner.Dockerfile)
- **Templates** (3): [reusable-deploy](../GitHub Actions/templates/multi-env-deploy/reusable-deploy.yml), [deploy-caller](../GitHub Actions/templates/multi-env-deploy/deploy-caller.yml), [README](../GitHub Actions/templates/multi-env-deploy/README.md)

## GitLab CI  ·  26 files

- **primer:** [0000-primer-gitlab-ci-cd](../GitLab CI/notes/0000-primer-gitlab-ci-cd.md)
- **Notes** (4): [2026-09-19-gitlab-ci-runner-variables-artifacts](../GitLab CI/notes/2026-09-19-gitlab-ci-runner-variables-artifacts.md), [2026-06-24-following-gitlab-ci-quickstart](../GitLab CI/notes/2026-06-24-following-gitlab-ci-quickstart.md), [0000-primer-gitlab-ci-cd](../GitLab CI/notes/0000-primer-gitlab-ci-cd.md)
  - _…and 1 more under `GitLab CI/` — browse the folder._
- **Docs** (2): [gitlab-ci-cd-with-kubernetes](../GitLab CI/docs/gitlab-ci-cd-with-kubernetes.md), [gitlab-ci-cd-pipeline-library-patterns](../GitLab CI/docs/gitlab-ci-cd-pipeline-library-patterns.md)
- **Snippets** (1): [2026-09-20-trigger-pipeline-and-poll-jobs](../GitLab CI/snippets/2026-09-20-trigger-pipeline-and-poll-jobs.sh)
- **Scripts** (5): [gitlab-pipeline-helper](../GitLab CI/scripts/gitlab-pipeline-helper.py), [dynamic-child-pipeline](../GitLab CI/scripts/dynamic-child-pipeline.sh), [2026-09-21-local-ci-pipeline-validator](../GitLab CI/scripts/2026-09-21-local-ci-pipeline-validator.sh)
  - _…and 2 more under `GitLab CI/` — browse the folder._
- **Configs** (5): [minimal-gitlab-ci-docker-build-deploy-kubernetes](../GitLab CI/configs/minimal-gitlab-ci-docker-build-deploy-kubernetes.yaml), [gitlab-ci-sample-app-build-scan-push](../GitLab CI/configs/gitlab-ci-sample-app-build-scan-push.yml), [2026-09-22-multi-project-pipeline-with-triggers](../GitLab CI/configs/2026-09-22-multi-project-pipeline-with-triggers.yaml)
  - _…and 2 more under `GitLab CI/` — browse the folder._
- **Dockerfiles** (1): [gitlab-runner-dind-kaniko](../GitLab CI/dockerfiles/gitlab-runner-dind-kaniko.Dockerfile)
- **Templates** (8): [kind-runner-bootstrap](../GitLab CI/templates/modular-pipeline-repo/scripts/kind-runner-bootstrap.sh), [README](../GitLab CI/templates/modular-pipeline-repo/README.md), [test](../GitLab CI/templates/modular-pipeline-repo/.gitlab/ci/test.yml)
  - _…and 5 more under `GitLab CI/` — browse the folder._

## Grafana  ·  13 files

- **primer:** [0000-primer-grafana](../graf/notes/0000-primer-grafana.md)
- **Notes** (4): [2026-10-13-grafana-quickstart-trip-ups](../graf/notes/2026-10-13-grafana-quickstart-trip-ups.md), [2026-09-29-grafana-quickstart-trip-ups](../graf/notes/2026-09-29-grafana-quickstart-trip-ups.md), [2026-09-25-explore-grafana-ui](../graf/notes/2026-09-25-explore-grafana-ui.md)
  - _…and 1 more under `Grafana/` — browse the folder._
- **Docs** (3): [how-i-wired-grafana-into-prometheus-and-alertmanager-for-unified-metrics-and-alert-visibility](../graf/docs/how-i-wired-grafana-into-prometheus-and-alertmanager-for-unified-metrics-and-alert-visibility.md), [2026-09-25-grafana-navigation-dedup](../graf/docs/2026-09-25-grafana-navigation-dedup.md), [2026-09-25-grafana-coverage-and-topics](../graf/docs/2026-09-25-grafana-coverage-and-topics.md)
- **Scripts** (2): [build-multi-panel-service-dashboard-via-http-api](../graf/scripts/build-multi-panel-service-dashboard-via-http-api.py), [2026-09-25-install-grafana-with-docker](../graf/scripts/2026-09-25-install-grafana-with-docker.sh)
- **Configs** (4): [2026-10-13-minimal-datasource-dashboard-provisioning](../graf/configs/2026-10-13-minimal-datasource-dashboard-provisioning.yaml), [prometheus-datasource](../Grafana/configs/prometheus-datasource.yaml), [dashboards-provider](../Grafana/configs/dashboards-provider.yaml)
  - _…and 1 more under `Grafana/` — browse the folder._

## Grafana Cloud  ·  8 files

- **Notes** (2): [2026-10-13-grafana-cloud-quickstart-trip-ups](../grafc/notes/2026-10-13-grafana-cloud-quickstart-trip-ups.md), [2026-09-30-first-hosted-dashboard](../grafc/notes/2026-09-30-first-hosted-dashboard.md)
- **Snippets** (1): [2026-09-30-first-dashboard-over-http](../grafc/snippets/2026-09-30-first-dashboard-over-http.js)
- **Scripts** (1): [2026-10-19-create-stack-and-send-metrics](../grafc/scripts/2026-10-19-create-stack-and-send-metrics.py)
- **Configs** (4): [2026-10-19-prometheus-remote-write-grafana-cloud](../grafc/configs/2026-10-19-prometheus-remote-write-grafana-cloud.yaml), [2026-09-30-minimal-metrics-scrape-config](../grafc/configs/2026-09-30-minimal-metrics-scrape-config.yaml), [prometheus-remote-write-grafana-cloud](../Grafana Cloud/configs/prometheus-remote-write-grafana-cloud.yaml)
  - _…and 1 more under `Grafana Cloud/` — browse the folder._

## Helm  ·  63 files

- **primer:** [0000-primer-helm](../Helm/notes/0000-primer-helm.md)
- **Notes** (3): [values](../Helm/notes/values.yaml), [2026-08-07-helm-quickstart-tripups](../Helm/notes/2026-08-07-helm-quickstart-tripups.md), [0000-primer-helm](../Helm/notes/0000-primer-helm.md)
- **Docs** (6): [values-management-approaches](../Helm/docs/values-management-approaches.md), [helm-chart-testing-strategies](../Helm/docs/helm-chart-testing-strategies.md), [chart-testing-ct-lint](../Helm/docs/chart-testing-ct-lint.md)
  - _…and 3 more under `Helm/` — browse the folder._
- **Snippets** (1): [2026-08-11-nginx-helm-chart-custom-values](../Helm/snippets/2026-08-11-nginx-helm-chart-custom-values.sh)
- **Scripts** (5): [validate-chart-values-across-environments](../Helm/scripts/validate-chart-values-across-environments.sh), [helm-dep-validate](../Helm/scripts/helm-dep-validate.go), [dummy-test](../Helm/scripts/dummy-test.sh)
  - _…and 2 more under `Helm/` — browse the folder._
- **Configs** (5): [multi-cluster-gitops-values](../Helm/configs/multi-cluster-gitops-values.yaml), [2026-09-02-live-release-values](../Helm/configs/2026-09-02-live-release-values.yaml), [2026-08-30-production-deployment-values](../Helm/configs/2026-08-30-production-deployment-values.yaml)
  - _…and 2 more under `Helm/` — browse the folder._
- **Manifests** (15): [values](../Helm/manifests/redis-chart/values.yaml), [service](../Helm/manifests/redis-chart/templates/service.yaml), [deployment](../Helm/manifests/redis-chart/templates/deployment.yaml)
  - _…and 12 more under `Helm/` — browse the folder._
- **Notebooks** (1): [release-lifecycle-drill](../Helm/notebooks/release-lifecycle-drill.ipynb)
- **Templates** (27): [values](../Helm/templates/microservice-chart/values.yaml), [values.schema](../Helm/templates/microservice-chart/values.schema.json), [test-connection](../Helm/templates/microservice-chart/templates/tests/test-connection.yaml)
  - _…and 24 more under `Helm/` — browse the folder._

## Jenkins  ·  4 files

- **primer:** [0000-primer-jenkins](../jnk/notes/0000-primer-jenkins.md)
- **Notes** (2): [2026-10-27-install-jenkins-and-run-first-cli-command](../jnk/notes/2026-10-27-install-jenkins-and-run-first-cli-command.md), [0000-primer-jenkins](../jnk/notes/0000-primer-jenkins.md)
- **Scripts** (2): [2026-10-27-trigger-first-jenkins-job-via-cli](../jnk/scripts/2026-10-27-trigger-first-jenkins-job-via-cli.sh), [Jenkinsfile](../Jenkins/scripts/Jenkinsfile)

## Kubernetes  ·  104 files

- **primer:** [0000-primer-kubernetes](../Kubernetes/notes/0000-primer-kubernetes.md)
- **Notes** (10): [2026-10-27-install-kubectl-and-explore-first-cluster](../k8s/notes/2026-10-27-install-kubectl-and-explore-first-cluster.md), [my-first-pod](../Kubernetes/notes/my-first-pod.yaml), [deployment](../Kubernetes/notes/deployment.yaml)
  - _…and 7 more under `Kubernetes/` — browse the folder._
- **Docs** (6): [kubernetes-service-mesh-comparison](../k8s/docs/kubernetes-service-mesh-comparison.md), [prometheus](../Kubernetes/docs/prometheus.yml), [integrating-kubernetes-with-prometheus](../Kubernetes/docs/integrating-kubernetes-with-prometheus.md)
  - _…and 3 more under `Kubernetes/` — browse the folder._
- **Snippets** (2): [pod-troubleshoot-shell](../Kubernetes/snippets/pod-troubleshoot-shell.sh), [2026-09-18-first-pod-and-service-with-kubectl](../Kubernetes/snippets/2026-09-18-first-pod-and-service-with-kubectl.sh)
- **Scripts** (5): [rollout-status-and-pod-readiness](../Kubernetes/scripts/rollout-status-and-pod-readiness.sh), [pod-lifecycle](../Kubernetes/scripts/pod-lifecycle.sh), [install-kind-and-first-cluster](../Kubernetes/scripts/install-kind-and-first-cluster.sh)
  - _…and 2 more under `Kubernetes/` — browse the folder._
- **Configs** (2): [incident-runbook](../Kubernetes/configs/incident-runbook.yaml), [2026-08-12-deployment-service-go-app-with-probes](../Kubernetes/configs/2026-08-12-deployment-service-go-app-with-probes.yaml)
- **Manifests** (7): [2026-10-27-deploy-my-first-nginx-pod-with-kubectl](../k8s/manifests/2026-10-27-deploy-my-first-nginx-pod-with-kubectl.yaml), [stateless-app](../Kubernetes/manifests/stateless-app.yaml), [production-deployment-hpa-pdb-networkpolicies](../Kubernetes/manifests/production-deployment-hpa-pdb-networkpolicies.yaml)
  - _…and 4 more under `Kubernetes/` — browse the folder._
- **Notebooks** (2): [comparing-kubernetes-workload-types](../Kubernetes/notebooks/comparing-kubernetes-workload-types.ipynb), [2026-09-07-comparing-kubernetes-workload-types](../Kubernetes/notebooks/2026-09-07-comparing-kubernetes-workload-types.ipynb)
- **Templates** (70): [security-falco-kyverno](../k8s/templates/workload-clusters/cluster-resource-sets/security-falco-kyverno.yaml), [monitoring-prometheus](../k8s/templates/workload-clusters/cluster-resource-sets/monitoring-prometheus.yaml), [logging-loki](../k8s/templates/workload-clusters/cluster-resource-sets/logging-loki.yaml)
  - _…and 67 more under `Kubernetes/` — browse the folder._

## OpenTelemetry  ·  12 files

- **primer:** [0000-primer-opentelemetry](../otel/notes/0000-primer-opentelemetry.md)
- **Notes** (2): [2026-09-30-quickstart-trip-ups](../otel/notes/2026-09-30-quickstart-trip-ups.md), [0000-primer-opentelemetry](../otel/notes/0000-primer-opentelemetry.md)
- **Docs** (2): [context-propagation-w3c-vs-b3](../otel/docs/context-propagation-w3c-vs-b3.md), [2026-09-25-opentelemetry-readme-coverage](../otel/docs/2026-09-25-opentelemetry-readme-coverage.md)
- **Snippets** (2): [2026-09-30-instrumented-http-server](../otel/snippets/2026-09-30-instrumented-http-server.go), [2026-09-26-first-trace-span](../otel/snippets/2026-09-26-first-trace-span.py)
- **Scripts** (3): [custom-span-processor-resource-detector](../otel/scripts/custom-span-processor-resource-detector.py), [2026-09-26-install-collector-and-run-otlp-pipeline](../otel/scripts/2026-09-26-install-collector-and-run-otlp-pipeline.sh), [demo-app](../OpenTelemetry/scripts/demo-app.py)
- **Configs** (3): [collector-otlp-real-pipeline](../otel/configs/collector-otlp-real-pipeline.yaml), [2026-09-30-collector-otlp-export](../otel/configs/2026-09-30-collector-otlp-export.yaml), [collector-debug](../OpenTelemetry/configs/collector-debug.yaml)

## OpenTofu  ·  19 files

- **primer:** [0000-primer-opentofu](../OpenTofu/notes/0000-primer-opentofu.md)
- **Notes** (2): [2026-08-21-opentofu-quickstart-trip-ups](../OpenTofu/notes/2026-08-21-opentofu-quickstart-trip-ups.md), [0000-primer-opentofu](../OpenTofu/notes/0000-primer-opentofu.md)
- **Docs** (4): [remote-state-s3-backend-workspace-isolation](../OpenTofu/docs/remote-state-s3-backend-workspace-isolation.md), [opentofu-provider-development-custom-provider](../OpenTofu/docs/opentofu-provider-development-custom-provider.md), [backup](../OpenTofu/docs/backup.json)
  - _…and 1 more under `OpenTofu/` — browse the folder._
- **Scripts** (3): [tofu-plan-apply-with-policy-checks](../OpenTofu/scripts/tofu-plan-apply-with-policy-checks.sh), [s3-dynamodb-remote-state-bootstrap](../OpenTofu/scripts/s3-dynamodb-remote-state-bootstrap.sh), [2026-07-18-install-opentofu-and-verify](../OpenTofu/scripts/2026-07-18-install-opentofu-and-verify.sh)
- **Configs** (2): [2026-08-25-minimal-local-backend](../OpenTofu/configs/2026-08-25-minimal-local-backend.hcl), [2026-07-18-minimal-local-config](../OpenTofu/configs/2026-07-18-minimal-local-config.tf)
- **Notebooks** (2): [comparing-opentofu-and-terraform-state-management](../OpenTofu/notebooks/comparing-opentofu-and-terraform-state-management.ipynb), [comparing-opentofu-and-terraform-aws-provisioning](../OpenTofu/notebooks/comparing-opentofu-and-terraform-aws-provisioning.ipynb)
- **Templates** (6): [versions](../OpenTofu/templates/aws-reusable-module/versions.tf), [variables](../OpenTofu/templates/aws-reusable-module/variables.tf), [outputs](../OpenTofu/templates/aws-reusable-module/outputs.tf)
  - _…and 3 more under `OpenTofu/` — browse the folder._

## Prometheus  ·  40 files

- **primer:** [0000-primer-prometheus](../Prometheus/notes/0000-primer-prometheus.md)
- **Notes** (2): [2026-09-05-prometheus-getting-started-trip-ups](../Prometheus/notes/2026-09-05-prometheus-getting-started-trip-ups.md), [0000-primer-prometheus](../Prometheus/notes/0000-primer-prometheus.md)
- **Docs** (4): [integrating-prometheus-with-related-tools](../pro/docs/integrating-prometheus-with-related-tools.md), [prometheus-recording-rules-and-alert-reference](../Prometheus/docs/prometheus-recording-rules-and-alert-reference.md), [prometheus-kubernetes-integration](../Prometheus/docs/prometheus-kubernetes-integration.md)
  - _…and 1 more under `Prometheus/` — browse the folder._
- **Snippets** (1): [2026-09-05-promql-target-health-check](../Prometheus/snippets/2026-09-05-promql-target-health-check.sh)
- **Scripts** (6): [2026-10-29-prometheus-alerting-rule-validation](../pro/scripts/2026-10-29-prometheus-alerting-rule-validation.sh), [custom-metrics-service](../Prometheus/scripts/custom-metrics-service.py), [custom-app-metrics-collector](../Prometheus/scripts/custom-app-metrics-collector.go)
  - _…and 3 more under `Prometheus/` — browse the folder._
- **Configs** (5): [recording-vs-alerting-rules](../Prometheus/configs/recording-vs-alerting-rules.yaml), [prometheus-scrape-config-and-remote-write-tuning](../Prometheus/configs/prometheus-scrape-config-and-remote-write-tuning.yaml), [production-prometheus](../Prometheus/configs/production-prometheus.yml)
  - _…and 2 more under `Prometheus/` — browse the folder._
- **Manifests** (3): [prometheus-grafana-stack-deployment](../pro/manifests/prometheus-grafana-stack-deployment.yaml), [production-prometheus-ha](../pro/manifests/production-prometheus-ha.yaml), [production-prometheus-ha](../Prometheus/manifests/production-prometheus-ha.yaml)
- **Notebooks** (1): [querying-prometheus-with-promql-step-through](../Prometheus/notebooks/querying-prometheus-with-promql-step-through.ipynb)
- **Templates** (18): [validate-rules](../Prometheus/templates/prometheus-project-scaffold/scripts/validate-rules.sh), [validate-config](../Prometheus/templates/prometheus-project-scaffold/scripts/validate-config.sh), [recording](../Prometheus/templates/prometheus-project-scaffold/rules/recording.yml)
  - _…and 15 more under `Prometheus/` — browse the folder._

## Pulumi  ·  25 files

- **primer:** [0000-primer-plm](../plm/notes/0000-primer-plm.md)
- **Notes** (2): [2026-09-30-pulumi-quickstart-trip-ups](../plm/notes/2026-09-30-pulumi-quickstart-trip-ups.md), [0000-primer-plm](../plm/notes/0000-primer-plm.md)
- **Docs** (2): [multi-stack-project-structure](../plm/docs/multi-stack-project-structure.md), [2026-09-20-plm-readme-layout-and-coverage](../plm/docs/2026-09-20-plm-readme-layout-and-coverage.md)
- **Snippets** (1): [2026-09-19-minimal-bucket-with-pulumi-python](../plm/snippets/2026-09-19-minimal-bucket-with-pulumi-python.py)
- **Scripts** (4): [provision-s3-bucket-with-pulumi-ts](../plm/scripts/provision-s3-bucket-with-pulumi-ts.ts), [network-component-vpc-subnets](../plm/scripts/network-component-vpc-subnets.py), [2026-09-30-create-s3-bucket-with-pulumi](../plm/scripts/2026-09-30-create-s3-bucket-with-pulumi.py)
  - _…and 1 more under `Pulumi/` — browse the folder._
- **Configs** (3): [pulumi-yaml-and-stack-config-reference](../plm/configs/pulumi-yaml-and-stack-config-reference.yaml), [minimal-project-and-stack-config](../plm/configs/minimal-project-and-stack-config.yaml), [2026-09-30-minimal-pulumi-project-and-stack-config](../plm/configs/2026-09-30-minimal-pulumi-project-and-stack-config.yaml)
- **Templates** (13): [tsconfig](../plm/templates/pulumi-typescript-project-scaffold/tsconfig.json), [package](../plm/templates/pulumi-typescript-project-scaffold/package.json), [index](../plm/templates/pulumi-typescript-project-scaffold/index.ts)
  - _…and 10 more under `Pulumi/` — browse the folder._

## Terraform  ·  74 files

- **primer:** [0000-primer-terraform](../Terraform/notes/0000-primer-terraform.md)
- **Notes** (6): [2026-09-03-install-terraform-and-first-local-file](../Terraform/notes/2026-09-03-install-terraform-and-first-local-file.md), [2026-08-12-terraform-state-management-tutorial](../Terraform/notes/2026-08-12-terraform-state-management-tutorial.md), [2026-06-24-following-provider-tutorial](../Terraform/notes/2026-06-24-following-provider-tutorial.md)
  - _…and 3 more under `Terraform/` — browse the folder._
- **Docs** (8): [terraform-vs-opentofu-migration-guide](../tf/docs/terraform-vs-opentofu-migration-guide.md), [wiring-terraform-outputs-into-dependent-modules](../Terraform/docs/wiring-terraform-outputs-into-dependent-modules.md), [terraform-testing-strategies-tflint-terratest](../Terraform/docs/terraform-testing-strategies-tflint-terratest.md)
  - _…and 5 more under `Terraform/` — browse the folder._
- **Snippets** (3): [reusable-module-for-each-validation](../Terraform/snippets/reusable-module-for-each-validation.hcl), [2026-09-04-terraform-cli-exploration](../Terraform/snippets/2026-09-04-terraform-cli-exploration.sh), [2026-08-17-scaffold-s3-bucket-module-remote-state](../Terraform/snippets/2026-08-17-scaffold-s3-bucket-module-remote-state.sh)
- **Scripts** (4): [validate-provider-schema](../Terraform/scripts/validate-provider-schema.go), [install-and-init](../Terraform/scripts/install-and-init.sh), [generate-ansible-inventory-from-terraform-state](../Terraform/scripts/generate-ansible-inventory-from-terraform-state.py)
  - _…and 1 more under `Terraform/` — browse the folder._
- **Configs** (10): [terraform-module-version-pinning-and-migration-plan](../Terraform/configs/terraform-module-version-pinning-and-migration-plan.hcl), [variables](../Terraform/configs/reusable-s3-module/variables.tf), [outputs](../Terraform/configs/reusable-s3-module/outputs.tf)
  - _…and 7 more under `Terraform/` — browse the folder._
- **Manifests** (2): [simple-ec2-app](../Terraform/manifests/simple-ec2-app.tf), [reusable-vpc-module](../Terraform/manifests/reusable-vpc-module.hcl)
- **Notebooks** (2): [comparing-terraform-vs-opentofu](../Terraform/notebooks/comparing-terraform-vs-opentofu.ipynb), [2026-07-02-comparing-for-each-vs-count](../Terraform/notebooks/2026-07-02-comparing-for-each-vs-count.ipynb)
- **Templates** (39): [versions](../tf/templates/multi-environment-terraform-project-scaffold/versions.tf), [variables](../tf/templates/multi-environment-terraform-project-scaffold/variables.tf), [destroy](../tf/templates/multi-environment-terraform-project-scaffold/scripts/destroy.sh)
  - _…and 36 more under `Terraform/` — browse the folder._

## Trivy  ·  17 files

- **primer:** [0000-primer-trivy](../Trivy/notes/0000-primer-trivy.md)
- **Notes** (5): [2026-09-02-trivy-quickstart-follow-along](../Trivy/notes/2026-09-02-trivy-quickstart-follow-along.md), [2026-08-29-trivy-quickstart-trip-ups](../Trivy/notes/2026-08-29-trivy-quickstart-trip-ups.md), [2026-08-14-trivy-quickstart-trip-ups](../Trivy/notes/2026-08-14-trivy-quickstart-trip-ups.md)
  - _…and 2 more under `Trivy/` — browse the folder._
- **Docs** (2): [trivy-sbom-generation-and-vulnerability-reporting](../Trivy/docs/trivy-sbom-generation-and-vulnerability-reporting.md), [choosing-scan-modes-and-pipeline-wiring](../Trivy/docs/choosing-scan-modes-and-pipeline-wiring.md)
- **Snippets** (2): [2026-08-16-scan-image-fail-critical-cves](../Trivy/snippets/2026-08-16-scan-image-fail-critical-cves.py), [2026-07-12-trivy-python-wrapper](../Trivy/snippets/2026-07-12-trivy-python-wrapper.py)
- **Scripts** (5): [trivy-policy-as-code-opa-rego](../Trivy/scripts/trivy-policy-as-code-opa-rego.sh), [trivy-fs-repo-scan-workflow](../Trivy/scripts/trivy-fs-repo-scan-workflow.sh), [scan-images-from-file-consolidated-sarif](../Trivy/scripts/scan-images-from-file-consolidated-sarif.sh)
  - _…and 2 more under `Trivy/` — browse the folder._
- **Configs** (3): [trivy-operator-admission-control](../Trivy/configs/trivy-operator-admission-control.yaml), [2026-08-27-trivy-config-with-scan-policies](../Trivy/configs/2026-08-27-trivy-config-with-scan-policies.yaml), [2026-08-12-trivy-config](../Trivy/configs/2026-08-12-trivy-config.yaml)

## HashiCorp Vault  ·  12 files

- **primer:** [0000-primer-vlt](../vlt/notes/0000-primer-vlt.md)
- **Notes** (3): [2026-10-07-vault-quickstart-trip-ups](../vlt/notes/2026-10-07-vault-quickstart-trip-ups.md), [2026-09-19-explore-vault-cli-secrets-policies](../vlt/notes/2026-09-19-explore-vault-cli-secrets-policies.md), [0000-primer-vlt](../vlt/notes/0000-primer-vlt.md)
- **Docs** (2): [vault-agent-secret-injection](../vlt/docs/vault-agent-secret-injection.md), [2026-09-19-vlt-readme-layout-and-coverage](../vlt/docs/2026-09-19-vlt-readme-layout-and-coverage.md)
- **Scripts** (4): [dynamic-database-credentials](../vlt/scripts/dynamic-database-credentials.py), [2026-10-07-write-read-list-kv-v2-secret](../vlt/scripts/2026-10-07-write-read-list-kv-v2-secret.py), [2026-09-30-install-vault-and-first-secrets-engine](../vlt/scripts/2026-09-30-install-vault-and-first-secrets-engine.sh)
  - _…and 1 more under `HashiCorp Vault/` — browse the folder._
- **Configs** (3): [vault-approle](../vlt/configs/vault-approle.hcl), [2026-10-07-minimal-read-only-policy-bound-to-group](../vlt/configs/2026-10-07-minimal-read-only-policy-bound-to-group.hcl), [app-read-only-policy](../Vault/configs/app-read-only-policy.hcl)
