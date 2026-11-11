# Week 11 Lab: Terraform CI/CD with Dockur Windows VMs

**Course:** SYS-350 Enrichment &nbsp;|&nbsp; **Author:** Logan Savage (`lsavage`) &nbsp;|&nbsp; **Lab seat:** Student A (host ports 3000–3012)
**Pipeline repository:** `wetzel7/SYS-350-cicd-enterprise` (private), branch `cicd-enterprise`

## Overview

This lab moves the Enterprise Build stack into a GitHub Actions pipeline. The Windows 11 and Windows Server 2025 virtual machines now run as dockur containers (`dockurr/windows`) on the lab host, and the gitea and Apache services run beside them. Every push to `cicd-enterprise` runs six stages: lint, init and validate, plan, policy tests, a gated apply, and smoke tests.

The work is split across three jobs:

| Job | Runner | What it does |
|---|---|---|
| `check` | GitHub-hosted (`ubuntu-latest`) | `terraform fmt -check`, `init`, `validate`, `plan`, and the policy tests against `service-images.yaml` |
| `services-test` | GitHub-hosted (`ubuntu-latest`) | Applies gitea and Apache from `ci/github-services.tfvars`, smoke-tests them, and destroys them |
| `deploy` | Self-hosted (`[self-hosted, local]`) | Waits for approval on the `enterprise-build` environment, then runs apply and smoke tests on the lab host |

The Windows containers need `/dev/kvm`. GitHub-hosted runners do not provide it, so the deploy job has to run on a self-hosted runner on the lab host.

### Resource map

| Resource | Name | Host ports |
|---|---|---|
| Networks | `lsavage-devops-net`, `lsavage-internal-net`, `lsavage-web-net` | — |
| gitea | `lsavage-gitea` | 3000 → 3000 |
| Apache | `lsavage-apache` | 3001 → 80 |
| Windows 11 | `lsavage-win11` | RDP 3002, viewer 3003 |
| Windows Server 2025 | `lsavage-win2025` | RDP 3004, viewer 3005 |
| Storage volumes | `lsavage-win11-storage`, `lsavage-win2025-storage` | — |

---

## 1. Dockur Terraform stack

I copied `main.tf` and `terraform.tfvars` from `~/enterprise-build` into a new lab directory, `~/cicd-enterprise-build`. Then I removed the libvirt and TLS providers and reworked the configuration for dockur. Each Windows container maps `/dev/kvm` and `/dev/net/tun`, adds the `CAP_NET_ADMIN` capability, mounts a `docker_volume` at `/storage`, and publishes 3389/tcp, 3389/udp, and 8006/tcp. Every name carries the `lsavage-` prefix, and every external port stays inside the Student A range.

**GitHub CLI and SSH authentication**
> 📸 DROP `01-gh-auth-ssh.png` HERE

**`main.tf`: the `docker_container.windows` resource**
> 📸 DROP `02-main-tf-dockur.png` HERE

**`terraform.tfvars`: student name, VMs, and services**
> 📸 DROP `03-terraform-tfvars.png` HERE

**`terraform init` and `terraform validate` pass locally**
> 📸 DROP `04-init-validate-local.png` HERE

## 2. Repository, branch, and first workflow

I initialized the repository with `git init -b main`, created a private GitHub repository with `gh repo create --private --source=. --push`, and opened the `cicd-enterprise` branch. `.gitignore` lets `terraform.tfvars` back in, because the runner needs those values at plan time. It still excludes state files and pipeline output (`tfplan`, `plan.json`, `boot-evidence/`, `svc-evidence/`).

**Remote over SSH, on the lab branch**
> 📸 DROP `05-repo-remote-branch.png` HERE

**First run: the `check` job passes**
> 📸 DROP `06-first-green-check.png` HERE

## 3. The ladder of red runs

**Beat 1: formatting.** I removed the spacing around `=` on one line of `docker_network.segment`. `terraform fmt -check` named `main.tf` and exited with code 3. Running `terraform fmt` fixed it.
Run URL: _TBD_
> 📸 DROP `07-beat1-fmt-red.png` HERE

**Beat 2: validation.** I changed `var.student_name` to `var.student_nam`. Formatting still passed, but `terraform validate` reported *Reference to undeclared input variable*.
Run URL: _TBD_
> 📸 DROP `08-beat2-validate-red.png` HERE

**Beat 3: nothing happens.** I pushed an empty commit to `main`. No run was created, because the `push` trigger filters on `branches: [cicd-enterprise]`.
> 📸 DROP `09-beat3-no-run-main.png` HERE

## 4. Self-hosted runner

I minted a registration token with `gh api`, then registered the runner with `config.sh --labels local` and installed it as a systemd service with `svc.sh`. The `deploy` job's `runs-on: [self-hosted, local]` is a label match, so only this runner can pick it up. The repository is private, because a self-hosted runner on a public repository would let pull requests from forks run code on the lab host.

**Runner registration with the `local` label**
> 📸 DROP `10-runner-config-labels.png` HERE

**`svc.sh status`: the service is running**
> 📸 DROP `11-runner-svc-status.png` HERE

**Settings → Actions → Runners: the runner is Idle**
> 📸 DROP `12-runner-idle-settings.png` HERE

## 5. Plan and policy tests

The `check` job now writes a saved plan, converts it to `plan.json`, uploads it as an artifact, and runs `policies/check.sh` against `service-images.yaml`. The script runs five checks:

1. The Windows containers map the virtualization devices and the capability.
2. `VERSION` matches the manifest profile.
3. `RAM_SIZE` and `CPU_CORES` meet the manifest minimums.
4. The guest ports are published.
5. The services publish their ports and stay off `/dev/kvm`.

> 📸 DROP `13-policy-files.png` HERE

### Broken-config run (Beat 5)

I committed three semantic faults in one commit, labeled "broken config":
- I deleted the `/dev/kvm` devices block.
- I set the `win2025` profile to `VERSION` 10.
- I lowered `lsavage-win11` to `memory_mb = 2048`.

Format, Validate, and Plan all passed. Policy tests failed with named `VIOLATION` lines.
Run URL: _TBD_
> 📸 DROP `14-beat5-policy-violations.png` HERE

**Plan output: only `lsavage-` resources**
> 📸 DROP `15-plan-artifact.png` HERE

## 6. Gated apply and smoke tests

`deploy` declares `needs: [check, services-test]` and `if: github.event_name == 'push'`, and it targets the `enterprise-build` environment, where I am the required reviewer. Its checkout step uses `clean: false`, so `terraform.tfstate` survives in the runner workspace between runs. `tests/smoke.sh` combines a 60-second stability check with probes: an HTTP check for gitea and Apache, and an RDP handshake for the Windows guests.

**Environment `enterprise-build` with a required reviewer**
> 📸 DROP `16-environment-reviewer.png` HERE

**`tests/smoke.sh` and `ci/github-services.tfvars`**
> 📸 DROP `17-smoke-ci-files.png` HERE

**Deploy waiting at the approval gate**
> 📸 DROP `18-deploy-waiting-approval.png` HERE

**(Optional) Beat 6: policy bypassed, smoke tests catch the failure**
> 📸 DROP `19-beat6-smoke-red-optional.png` HERE

## 7. Final green run

The fix commit restored the devices block, set `win2025` back to `VERSION` 2025, and removed the RAM override.
Run URL: _TBD_

**Run summary: all jobs green, approval recorded**
> 📸 DROP `20-final-green-graph.png` HERE

**Policy tests: all policy checks passed**
> 📸 DROP `21-final-policy-pass.png` HERE

**Apply and smoke tests: all four containers pass**
> 📸 DROP `22-final-apply-smoke.png` HERE

**`docker ps` on the lab host**
> 📸 DROP `23-docker-ps.png` HERE

**`terraform state list` in the runner workspace**
> 📸 DROP `24-state-list.png` HERE

### Queued forever (Beat 4)

With the runner service stopped, `deploy` stayed at *Waiting for a runner to pick up this job…*, while `check` and `services-test` still finished on GitHub-hosted runners.
> 📸 DROP `25-beat4-queued.png` HERE

## 8. Pull request gating

A pull request from `tidy-readme` into `cicd-enterprise` ran `check` and `services-test`. `deploy` was skipped, because `github.event_name` was `pull_request`.
> 📸 DROP `26-pr-deploy-skipped.png` HERE

## 9. Sabotage lab

**Red run:** _TBD_
> 📸 DROP `27-sabotage-red.png` HERE

**Fixed run:** _TBD_
> 📸 DROP `28-sabotage-fixed-green.png` HERE

### Sabotage reflection

_TBD: three to five sentences naming the fault, the stage I predicted, the stage that actually caught it, and whether the prediction was right._

## 10. Deliverables

| # | Deliverable | Link |
|---|---|---|
| 1 | Repository, branch `cicd-enterprise` | _TBD_ |
| 2 | Broken-config run (policy violations) | _TBD_ |
| 3 | Red run from the ladder or sabotage | _TBD_ |
| 4 | Final green run with approval | _TBD_ |
| 5 | Sabotage reflection | [Section 9](#sabotage-reflection) |

> 📸 DROP `29-gh-run-list.png` HERE
