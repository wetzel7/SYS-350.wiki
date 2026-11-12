# Week 11 Lab: Terraform CI/CD with Dockur Windows VMs

**Course:** SYS-350 Enrichment &nbsp;|&nbsp; **Author:** Logan Savage (`lsavage`) &nbsp;|&nbsp; **Lab seat:** Student A (host ports 3000–3012)
**Pipeline repository:** `wetzel7/SYS-350-cicd-enterprise`, branch `cicd-enterprise` (created private; made public during the lab, see *Issue encountered* in section 6)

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

I copied `main.tf` and `terraform.tfvars` from `~/sys350/enterprise-build` into a new lab directory, `~/sys350/cicd-enterprise-build`. Then I removed the libvirt and TLS providers and reworked the configuration for dockur. Each Windows container maps `/dev/kvm` and `/dev/net/tun`, adds the `CAP_NET_ADMIN` capability, mounts a `docker_volume` at `/storage`, and publishes 3389/tcp, 3389/udp, and 8006/tcp. Every name carries the `lsavage-` prefix, and every external port stays inside the Student A range.

**GitHub CLI and SSH authentication**
> 📸 DROP `01-gh-auth-ssh.png` HERE

**`main.tf`: the `docker_container.windows` resource**
> 📸 DROP `02-main-tf-dockur.png` HERE

**`main.tf`: the storage volume and Windows container blocks in full**
> 📸 DROP `02b-windows-container-block.png` HERE

**`terraform.tfvars`: student name, VMs, and services**
> 📸 DROP `03-terraform-tfvars.png` HERE

**`terraform init` and `terraform validate` pass locally**
> 📸 DROP `04-init-validate-local.png` HERE

## 2. Repository, branch, and first workflow

I initialized the repository with `git init -b main`, created a private GitHub repository with `gh repo create --private --source=. --push`, and opened the `cicd-enterprise` branch. `.gitignore` lets `terraform.tfvars` back in, because the runner needs those values at plan time. It still excludes state files and pipeline output (`tfplan`, `plan.json`, `boot-evidence/`, `svc-evidence/`).

**Remote over SSH, on the lab branch**
> 📸 DROP `05-repo-remote-branch.png` HERE

**First run: the `check` job passes**
Run URL: https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43087262238
> 📸 DROP `06-first-green-check.png` HERE

## 3. The ladder of red runs

**Beat 1: formatting.** I removed the spacing around `=` on one line of `docker_network.segment`. `terraform fmt -check` named `main.tf` and exited with code 3. Running `terraform fmt` fixed it ([fix run](https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43088813288)).
Run URL: https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43088033542
> 📸 DROP `07a-beat1-run-list.png` HERE

> 📸 DROP `07-beat1-fmt-red.png` HERE

**Beat 2: validation.** I changed `var.student_name` to `var.student_nam`. Formatting still passed, but `terraform validate` reported *Reference to undeclared input variable*. Restoring the name fixed it ([fix run](https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43089331937)).
Run URL: https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43088893362
> 📸 DROP `08a-beat2-run-list.png` HERE

> 📸 DROP `08-beat2-validate-red.png` HERE

> 📸 DROP `08b-beat2-log-failed.png` HERE

**Beat 3: nothing happens.** I pushed an empty commit to `main`. No run was created, because the `push` trigger filters on `branches: [cicd-enterprise]`.
> 📸 DROP `09-beat3-no-run-main.png` HERE

> 📸 DROP `09a-beat3-actions-latest.png` HERE

## 4. Self-hosted runner

I minted a registration token with `gh api`, then registered the runner with `config.sh --labels local` and installed it as a systemd service with `svc.sh`. The `deploy` job's `runs-on: [self-hosted, local]` is a label match, so only this runner can pick it up. The repository started private, because a self-hosted runner on a public repository could let pull requests from forks run code on the lab host. Section 6 explains why it later became public and how fork pull requests were locked down.

**Runner registration with the `local` label**
> 📸 DROP `10-runner-config-labels.png` HERE

**`svc.sh status`: the service is running**
> 📸 DROP `11-runner-svc-status.png` HERE

**Settings → Actions → Runners: `cncs212` available with the `local` label**
> 📸 DROP `12-runner-idle-settings.png` HERE

**Service active and runner online (`busy=false`) through the API; runner version 2.338.2 meets the 2.327.1 minimum for node24 actions**
> 📸 DROP `12a-runner-online-api.png` HERE

## 5. Plan and policy tests

The `check` job now writes a saved plan, converts it to `plan.json`, uploads it as an artifact, and runs `policies/check.sh` against `service-images.yaml`. The script runs five checks:

1. The Windows containers map the virtualization devices and the capability.
2. `VERSION` matches the manifest profile.
3. `RAM_SIZE` and `CPU_CORES` meet the manifest minimums.
4. The guest ports are published.
5. The services publish their ports and stay off `/dev/kvm`.

On the first run with the policy stage, all five checks passed against the manifest.
Run URL: https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43092350764
> 📸 DROP `13a-policy-run.png` HERE

> 📸 DROP `13-policy-files.png` HERE

### Broken-config run (Beat 5)

I committed three semantic faults in one commit, labeled "broken config":
- I deleted the `/dev/kvm` devices block.
- I set the `win2025` profile to `VERSION` 10.
- I lowered `lsavage-win11` to `memory_mb = 2048`.

Format, Validate, and Plan all passed, because each fault is valid HCL. Policy tests failed with four named violations: both Windows containers were missing `/dev/kvm` (the devices block is shared by every VM in the `for_each`), `lsavage-win2025` planned `VERSION=10` against a manifest version of 2025, and `lsavage-win11` planned `RAM_SIZE=2G` against the 4G floor. The run ended with *4 policy violation(s). Failing.*
Run URL: https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43093237350
> 📸 DROP `14-beat5-policy-violations.png` HERE

**Plan output: 9 resources to add (3 networks, 2 services, 2 storage volumes, 2 Windows containers), every name prefixed `lsavage-`**
> 📸 DROP `15-plan-artifact.png` HERE

## 6. Gated apply and smoke tests

`deploy` declares `needs: [check, services-test]` and `if: github.event_name == 'push'`, and it targets the `enterprise-build` environment, where I am the required reviewer. Its checkout step uses `clean: false`, so `terraform.tfstate` survives in the runner workspace between runs. `tests/smoke.sh` combines a 60-second stability check with probes: an HTTP check for gitea and Apache, and an RDP handshake for the Windows guests.

### Issue encountered: required reviewers on a private repository

The first attempt to create the `enterprise-build` environment returned **HTTP 422: Failed to create the environment protection rule. Please ensure the billing plan supports the required reviewers protection rule.** GitHub only offers required-reviewer protection rules on public repositories for Free, Pro, and Team accounts; private repositories need GitHub Enterprise. Because the lab requires the approval gate, I made the repository public and set **Settings → Actions → General → fork pull request workflows** to *Require approval for all external contributors*, so no fork pull request can run on the self-hosted runner without my approval. The `deploy` job still runs only on `push`, which only I can do. The repository holds no secrets, and it returns to private after grading.

**Environment `enterprise-build` with a required reviewer**
> 📸 DROP `16-environment-reviewer.png` HERE

**Visibility, fork-PR approval policy, and the protection rule confirmed through the API**
> 📸 DROP `16a-environment-api.png` HERE

**`tests/smoke.sh` and `ci/github-services.tfvars`**
> 📸 DROP `17-smoke-ci-files.png` HERE

**`needs:` blocks deploy while the faults remain.** With the broken config still in place, `check` failed on policy, `services-test` applied, smoke-tested, and destroyed `ci-gitea` and `ci-apache` on a GitHub-hosted runner, and `deploy` was skipped. (Run #8 never started because of a GitHub Actions outage, so an empty commit retriggered the pipeline as run #9.)
Run URL: https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43103329697
> 📸 DROP `17a-gate-blocks-deploy.png` HERE

**Deploy waiting at the approval gate**
> 📸 DROP `18-deploy-waiting-approval.png` HERE

**Approved: deploy running on the self-hosted runner**
> 📸 DROP `18a-approved-deploying.png` HERE

Optional Beat 6 (bypassing policy so smoke tests catch the fault) was skipped. Neither guest had a finished install yet, so the comparison it is designed to show would not have applied.

## 7. Final green run

The fix commit restored the devices block, set `win2025` back to `VERSION` 2025, and removed the RAM override. `check` and `services-test` passed, and `deploy` paused at the `enterprise-build` gate until I approved it.
Run URL: https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43103945533

**Run summary: all jobs green, approval recorded**
> 📸 DROP `20-final-green-graph.png` HERE

**Policy tests: all policy checks passed**
> 📸 DROP `21-final-policy-pass.png` HERE

**Apply on the self-hosted runner: 9 resources added, outputs list both Windows profiles**
> 📸 DROP `22-final-apply-smoke.png` HERE

**Smoke tests: all four containers pass.** gitea and Apache answered HTTP twice. Both Windows guests held a stable 60-second window and logged no boot error, so the health gate scored them as healthy first-boot installs while Windows finished installing.
> 📸 DROP `22a-final-smoke.png` HERE

**`docker ps` on the lab host**
> 📸 DROP `23-docker-ps.png` HERE

**`terraform state list` in the runner workspace (`~/actions-runner/_work/SYS-350-cicd-enterprise/SYS-350-cicd-enterprise`), where `clean: false` keeps the state between runs**
> 📸 DROP `24-state-list.png` HERE

### Queued forever (Beat 4)

I stopped the runner service with `sudo ./svc.sh stop` and pushed a trivial commit. `check` and `services-test` still finished on GitHub-hosted runners. After I approved the gate, `deploy` evaluated its `if:` as true, requested the labels `self-hosted, local`, and stayed at *Waiting for a runner to pick up this job…*, because no runner carrying both labels was online. Starting the service again let `cncs212` pick up the job, and the run finished green with no infrastructure changes.
Run URL: https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43110353589

**Runner service stopped**
> 📸 DROP `25a-runner-stopped.png` HERE

**Deploy job: labels requested, waiting for a runner**
> 📸 DROP `25-beat4-queued.png` HERE

**Runner service started again**
> 📸 DROP `25c-runner-restarted.png` HERE

**The same run, finished green**
> 📸 DROP `25d-beat4-green.png` HERE

## 8. Pull request gating

I committed a `README.md` to `cicd-enterprise` (a push, so it went through the gate and deployed with no changes), then branched `tidy-readme`, edited one line, and opened [pull request #1](https://github.com/wetzel7/SYS-350-cicd-enterprise/pull/1) with `gh pr create --base cicd-enterprise`. The pull request run executed `check` and `services-test`, and `deploy` was **skipped**: `github.event_name` was `pull_request`, so `if: github.event_name == 'push'` evaluated to false. Only a push to `cicd-enterprise` can reach the approval gate and the lab host.
PR run URL: https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43113051954

**PR run on `tidy-readme` next to the README push run on `cicd-enterprise`**
> 📸 DROP `26a-pr-run-list.png` HERE

**PR run: deploy skipped by the `if:` condition**
> 📸 DROP `26-pr-deploy-skipped.png` HERE

Merging the pull request (`gh pr merge 1 --merge`, merge commit `1a73b5a`) pushed to `cicd-enterprise`, so that run reached the approval gate and deployed with a no-change plan: https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43116132177

**README push run on `cicd-enterprise`: all three jobs green**
> 📸 DROP `26b-readme-push-green.png` HERE

## 9. Sabotage lab

**Fault:** I deleted the `capabilities { add = ["CAP_NET_ADMIN"] }` block from `docker_container.windows` in `main.tf`.

**Red run:** https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43127027021. `check` failed at Policy tests with `missing: NET_ADMIN` on both Windows containers (2 violations), `services-test` passed, and `deploy` was skipped.
> 📸 DROP `27a-sabotage-graph.png` HERE

> 📸 DROP `27-sabotage-red.png` HERE

> 📸 DROP `27b-sabotage-log-failed.png` HERE

**Fixed run:** https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43127890892. Restoring the block turned `check` green again. The deploy was approved and ran with no infrastructure changes, because the containers on the host had never lost the capability.
> 📸 DROP `28-sabotage-fixed-green.png` HERE

### Sabotage reflection

For the sabotage lab I deleted the `capabilities` block that grants `CAP_NET_ADMIN` to the `docker_container.windows` resource in `main.tf`. Before pushing, I predicted that the policy stage would catch it, because the block is optional in the Docker provider: `terraform fmt`, `terraform validate`, and `terraform plan` would all accept a container with no extra capabilities. The prediction was correct: format, validate, and plan passed, and check 1 of `policies/check.sh` failed with `missing: NET_ADMIN` on both `lsavage-win11` and `lsavage-win2025`, since one `for_each` resource builds both VMs. Because `deploy` declares `needs: [check, services-test]`, it was skipped, and the fault never reached the lab host or the running Windows guests. This showed me that the policy layer catches configuration that is valid Terraform but wrong for the workload, which is exactly what syntax checks cannot see.

## 10. Deliverables

| # | Deliverable | Link |
|---|---|---|
| 1 | Repository, branch `cicd-enterprise` | https://github.com/wetzel7/SYS-350-cicd-enterprise/tree/cicd-enterprise |
| 2 | Broken-config run (policy violations) | https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43093237350 |
| 3 | Red run from the ladder or sabotage | https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43127027021 (sabotage, policy); also Beat 2 (validate): https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43088893362 |
| 4 | Final green run with approval | https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43103945533 |
| 5 | Sabotage reflection | [Section 9](#sabotage-reflection) |

### Run index

| # | Commit | Result | Notes |
|---|---|---|---|
| [1](https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43087262238) | CI: fmt, init, validate | ✅ | First check job |
| [2](https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43088033542) | Beat 1: break formatting | ❌ | fmt |
| [3](https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43088813288) | Beat 1 fix | ✅ |  |
| [4](https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43088893362) | Beat 2: var.student_nam | ❌ | validate |
| [5](https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43089331937) | Beat 2 fix | ✅ |  |
| [6](https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43092350764) | CI: plan, plan artifact, policy tests | ✅ | All policy checks passed |
| [7](https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43093237350) | broken config (Beat 5) | ❌ | policy, 4 violations |
| [8](https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43097483285) | CI: services-test lane and gated deploy job | — | Never started (GitHub Actions outage) |
| [9](https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43103329697) | Retrigger after Actions outage | ❌ | policy; deploy skipped by `needs:` |
| [10](https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43103945533) | Fix broken config (final green run) | ✅ | Approved; apply + smoke passed |
| [11](https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43110353589) | Beat 4: runner service stopped | ✅ | Waited for a runner, then passed |
| [12](https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43112999088) | Add README | ✅ | No-change deploy |
| [13](https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43113051954) | PR #1 (tidy-readme) | ✅ | pull_request; deploy skipped |
| [14](https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43116132177) | Merge pull request #1 | ✅ | No-change deploy |
| [15](https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43127027021) | Sabotage: drop CAP_NET_ADMIN | ❌ | policy, 2 violations |
| [16](https://github.com/wetzel7/SYS-350-cicd-enterprise/actions/runs/43127890892) | Sabotage fix | ✅ | Approved; no-change deploy |

> 📸 DROP `29-gh-run-list.png` HERE
