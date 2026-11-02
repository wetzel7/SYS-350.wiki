# SYS-350 Module 9 Enrichment: Terraform CI/CD on GitHub Actions

Push Terraform to GitHub and let **GitHub Actions** run `fmt → validate → plan → apply → verify → destroy` against the [floci](https://floci.io) AWS emulator running **inside the runner VM**. No AWS account and nothing running on the lab server.

**Lab branch:** [`cicd-floci`](https://github.com/wetzel7/SYS-350/tree/cicd-floci)
**Services covered:** S3 (static website), DynamoDB, Lambda, IAM
**Project folder:** the Terraform project lives in [`cicd-floci/`](https://github.com/wetzel7/SYS-350/tree/cicd-floci/cicd-floci), next to my earlier labs. The workflow has to sit at the repo root (`.github/workflows/`), so it runs every step from that folder with `defaults.run.working-directory`.

## Repo layout

| Path | Lesson | Purpose |
|------|--------|---------|
| `cicd-floci/main.tf` | 2 | Provider pointed at floci + S3 site, DynamoDB table, IAM role, Lambda |
| `cicd-floci/site/index.html`, `site/error.html` | 2 | Static site files uploaded to S3 (`<h1>Hello from S3</h1>`) |
| `cicd-floci/lambda/lambda_function.py` | 2 | Python 3.12 handler (`lambda.zip` is built by CI, never committed) |
| `cicd-floci/.gitignore` | 2 | Keeps `.terraform/`, `terraform.tfstate*`, `lambda.zip`, `*.tfvars` out of git |
| `cicd-floci/.terraform.lock.hcl` | 2 | Pins the exact AWS provider version so every CI run resolves the same one |
| `.github/workflows/cicd.yml` (repo root) | 3-6 | The pipeline: one `terraform` job on `ubuntu-latest` |

## Lesson 2: Repo, lab branch, and Terraform project

```bash
git checkout -b cicd-floci
mkdir cicd-floci && cd cicd-floci
# create main.tf, site/, lambda/, .gitignore
terraform fmt -check && terraform init   # creates .terraform.lock.hcl
git add .
git commit -m "Terraform project: S3 site, DynamoDB, Lambda"
git push -u origin cicd-floci
```

```gitignore
.terraform/
terraform.tfstate*
lambda.zip
*.tfvars
```

<!-- SCREENSHOT 1a: repo file list on cicd-floci -->

<!-- SCREENSHOT 1c: commit history on cicd-floci -->

### Provider config against floci

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"

  endpoints {
    s3       = "http://localhost:4566"
    dynamodb = "http://localhost:4566"
    lambda   = "http://localhost:4566"
    iam      = "http://localhost:4566"
  }

  access_key = "test"
  secret_key = "test"

  skip_credentials_validation = true
  skip_metadata_api_check     = true
  skip_requesting_account_id  = true

  s3_use_path_style = true
}

variable "student_name" {
  type        = string
  description = "Short lowercase name used to prefix every resource"
  default     = "student"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}
```

Every resource is prefixed with `${var.student_name}-`:
- `-course-website` bucket with versioning and website hosting (`index.html` / `error.html`); two `aws_s3_object` uploads with `source_hash = filemd5(...)` and `content_type = "text/html"`
- `-course-items` DynamoDB table, `PAY_PER_REQUEST`, hash key `id` (type S)
- `-lambda-role` IAM role trusting `lambda.amazonaws.com` (`sts:AssumeRole`)
- `-items-api` Lambda: `python3.12`, `filename = lambda.zip`, `role = aws_iam_role.lambda.arn`

<!-- SCREENSHOT 1b: main.tf provider block + variable on GitHub -->

## Lesson 3: First workflow (fmt, init, validate)

```yaml
name: Terraform CI/CD

on:
  push:
    branches: [cicd-floci]
  pull_request:
    branches: [cicd-floci]

jobs:
  terraform:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: cicd-floci
    steps:
      - name: Check out repository
        uses: actions/checkout@v7

      - name: Set up Terraform
        uses: hashicorp/setup-terraform@v4

      - name: Check formatting
        run: terraform fmt -check -recursive

      - name: Initialize
        run: terraform init -input=false

      - name: Validate configuration
        run: terraform validate -no-color
```

Run #1 ("Add CI workflow: fmt, init, validate") went green on the first push: checkout, setup-terraform, fmt, init, and validate all passed.

> **Gotcha:** the first push was rejected with `refusing to allow a Personal Access Token to create or update workflow ... without 'workflow' scope`. My classic PAT only had `repo`. Adding the `workflow` scope to the token fixed it, with no new token needed.

<!-- SCREENSHOT 3a: Actions tab with only run #1 (also shows the first green run) -->

### Branch filters: the run that never starts

```bash
git checkout master             # this repo's default branch
git commit --allow-empty -m "Does this trigger anything?"
git push origin master           # no run appears

git checkout cicd-floci
git commit --allow-empty -m "Now on the lab branch"
git push origin cicd-floci      # run appears
```

`push.branches` reads the branch that was **pushed to**, so commit `82a75f6` on `master` started nothing: no red, no green, no run, and no status check on the commit. The empty commit on `cicd-floci` (`21d3f44`) started run #2 right away and went green in 19s. `pull_request.branches` reads the PR's **target** branch, so a PR into `cicd-floci` runs but a PR into `main` doesn't.

<!-- SCREENSHOT 3d: master commit "Does this trigger anything?" with no status check -->

<!-- SCREENSHOT 3b: terminal push of "Now on the lab branch" to cicd-floci -->

<!-- SCREENSHOT 3c: Actions tab, run #2 "Now on the lab branch" appeared -->

<!-- SCREENSHOT 3e: cicd-floci commits with green checks -->

### Beat 1: Formatting (runs #3 → #4)

Broke `fmt` on purpose by changing line 48 from `  bucket = "${var.student_name}-course-website"` to `bucket="${var.student_name}-course-website"`, with no spaces around `=` and no indent.

```bash
sed -i 's|^  bucket = "\${var.student_name}-course-website"|bucket="${var.student_name}-course-website"|' cicd-floci/main.tf
git commit -am "Beat 1: break formatting on the bucket line"
git push origin cicd-floci
```

<!-- SCREENSHOT 4a: terminal, break + push -->

Run #3 went red at **Check formatting**, and Initialize and Validate were skipped. The log names the file that failed:

```text
Run terraform fmt -check -recursive
main.tf
Error: Terraform exited with code 3.
Error: Process completed with exit code 1.
```

<!-- SCREENSHOT 4b: run #3 red, Check formatting expanded -->

Fix: `terraform -chdir=cicd-floci fmt` rewrote `main.tf`, and run #4 went green.

<!-- SCREENSHOT 4c: terminal, terraform fmt fix + push -->

<!-- SCREENSHOT 4d: Actions, run #3 red then run #4 green -->

### Beat 2: Undeclared variable (runs #5 → #6)

Changed `var.student_name` to `var.student_nam` in the bucket name. Formatting was still clean, so **Check formatting** and **Initialize** passed and **Validate configuration** failed:

```text
Run terraform validate -no-color
Error: Reference to undeclared input variable

  on main.tf line 48, in resource "aws_s3_bucket" "website":
  48:   bucket = "${var.student_nam}-course-website"

An input variable with the name "student_nam" has not been declared. Did you
mean "student_name"?
Error: Terraform exited with code 1.
```

<!-- SCREENSHOT 4e: Actions, run #5 red -->

<!-- SCREENSHOT 4f: run #5 Validate configuration expanded, main.tf line 48 -->

Fix: restored `var.student_name` with `sed`, and run #6 went green.

<!-- SCREENSHOT 4g: terminal, Beat 2 fix + push -->

<!-- SCREENSHOT 4h: Actions, run #6 green -->

**Reading habit:** expand the failed step, find the command that ran, find the first `Error:` line, and read down from there. Beat 1 named the file. Beat 2 named the file, the line, the resource, and even suggested the fix.

## Lesson 4: floci in the pipeline + saved plan

floci runs as a `docker run` step instead of a `services:` container, because Lambda needs `/var/run/docker.sock` mounted and service containers can't mount volumes.

```yaml
      - name: Start floci
        run: |
          docker run -d --name floci -p 4566:4566 \
            -v /var/run/docker.sock:/var/run/docker.sock \
            -e FLOCI_SERVICES_UI_ENABLED=false \
            floci/floci:latest
          echo "Waiting for floci..."
          for i in $(seq 1 30); do
            if curl -sf http://localhost:4566/_floci/health > /dev/null; then
              echo "floci is healthy"
              exit 0
            fi
            sleep 2
          done
          echo "floci did not become healthy in time" >&2
          exit 1

      - name: Plan
        run: terraform plan -no-color -input=false -out=tfplan
```

Run #7 ("Add Start floci and saved Plan steps") went green in 36s. floci pulled `floci/floci:latest`, and the health loop printed `floci is healthy` on its first probe. Plan wrote the saved plan file:

```text
Plan: 8 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + function_name = "student-items-api"
  + site_url      = (known after apply)
  + table_name    = "student-course-items"

Saved the plan to: tfplan
```

<!-- SCREENSHOT 5a: Actions, run #7 green -->

<!-- SCREENSHOT 5a2: run #7 Start floci expanded, "floci is healthy" -->

<!-- SCREENSHOT 5b: run #7 Plan expanded, "Saved the plan to: tfplan" -->

### Beat 3: Missing skip flag (runs #8 → #9)

```bash
sed -i '/skip_requesting_account_id/d' cicd-floci/main.tf
git commit -am "Beat 3: remove skip_requesting_account_id"
git push origin cicd-floci
```

Format, init, validate, and Start floci all passed, because the config is still valid HCL. **Plan** failed in run #8. Without the flag, the provider tries to look up the AWS account ID behind the dummy `test` keys, and that lookup leaves floci and goes to real AWS:

```text
Planning failed. Terraform encountered an error while generating this plan.

Error: Retrieving AWS account details: AWS account ID not previously found and failed retrieving via all available methods.
Errors: 3 errors occurred:
  * retrieving account information via iam:GetUser: ... NoSuchEntity: The Access Key with id test cannot be found.
  * retrieving caller identity from STS: operation error STS: GetCallerIdentity, https response error StatusCode: 403, ... api error InvalidClientTokenId: The security token included in the request is invalid.
  * retrieving account information via iam:ListRoles: empty response

  with provider["registry.terraform.io/hashicorp/aws"],
  on main.tf line 12, in provider "aws":
```

**Reading it:** `STS: GetCallerIdentity` with `403 InvalidClientTokenId` means real AWS's Security Token Service rejected the fake keys. The error points at the `provider "aws"` block, not a resource, and the linked docs name `skip_requesting_account_id`, which is the missing flag. Restoring the line with `git checkout HEAD~1 -- cicd-floci/main.tf` made run #9 green.

<!-- SCREENSHOT 5c: Actions, run #8 red -->

<!-- SCREENSHOT 5d: run #8 Plan expanded, STS GetCallerIdentity error -->

<!-- SCREENSHOT 5e: Actions, run #9 green after restore -->

## Lesson 5: Apply, verify, destroy

### Beat 4: Step ordering

The first draft had **Build Lambda package** after **Apply**. Plan passed because `filename` is just a string at plan time. Apply failed:

```text
no such file or directory: lambda.zip
```

Moved **Build Lambda package** above **Plan** → Plan and Apply both green.

<!-- SCREENSHOT 6a: Beat 4 red, Apply step expanded -->

<!-- SCREENSHOT 6b: Apply green after moving the build step -->

### Beat 5: Missing env block

With no `env:` block, `TF_VAR_student_name` was empty, so Verify S3 curled `http://localhost:4566/-course-website/index.html` → 404. With the URL hardcoded, Verify DynamoDB and Lambda then failed with `Unable to locate credentials`. Fixed both by adding a **job-level** `env:` block next to `runs-on`:

```yaml
jobs:
  terraform:
    runs-on: ubuntu-latest
    env:
      AWS_ACCESS_KEY_ID: test
      AWS_SECRET_ACCESS_KEY: test
      AWS_DEFAULT_REGION: us-east-1
      TF_VAR_student_name: student
```

<!-- SCREENSHOT 6c: Beat 5 red, Verify S3 step expanded -->

<!-- SCREENSHOT 6d: Verify S3 / Verify DynamoDB and Lambda green -->

### Final apply-side steps

```yaml
      - name: Apply
        if: github.event_name == 'push'
        run: terraform apply -input=false -auto-approve tfplan

      - name: Verify S3 website
        if: github.event_name == 'push'
        run: |
          curl -sf "http://localhost:4566/${TF_VAR_student_name}-course-website/index.html" | grep "Hello from S3"

      - name: Verify DynamoDB and Lambda
        if: github.event_name == 'push'
        run: |
          aws dynamodb list-tables --endpoint-url http://localhost:4566
          aws lambda list-functions --endpoint-url http://localhost:4566

      - name: Destroy
        if: github.event_name == 'push'
        run: terraform destroy -input=false -auto-approve
```

<!-- SCREENSHOT 6e: full green run, every step through Destroy -->

## Lesson 6: Pull requests and gating

```bash
git checkout cicd-floci
git checkout -b update-greeting
# edit the <p> under the h1 in site/index.html (keep "Hello from S3")
git add site/index.html
git commit -m "Reword the index page paragraph"
git push -u origin update-greeting
```

Opened a PR with base `cicd-floci` and compare `update-greeting`. The PR run checked and planned the change, and **Apply, Verify, and Destroy were skipped** because `github.event_name` was `pull_request`. Merging is a push to `cicd-floci`, so the merge run executed every step green.

<!-- SCREENSHOT 7a: PR page, base cicd-floci <- update-greeting -->

<!-- SCREENSHOT 7b: PR run with Apply/Verify/Destroy skipped -->

<!-- SCREENSHOT 7c: post-merge push run, all green -->

## Lesson 7: Deliverables

- **Repo:** https://github.com/wetzel7/SYS-350/tree/cicd-floci
- **Red run:** see Beats 1-5 above
- **Final green run:** see Lesson 5 / Lesson 6 merge run

**Reflection:** _TODO_

## Source code

Full Terraform: https://github.com/wetzel7/SYS-350/tree/cicd-floci/cicd-floci
Workflow: https://github.com/wetzel7/SYS-350/blob/cicd-floci/.github/workflows/cicd.yml
