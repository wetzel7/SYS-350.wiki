# SYS-350 Module 9 Enrichment: Terraform CI/CD on GitHub Actions

In this lab I pushed a Terraform project to GitHub and had GitHub Actions run fmt, validate, plan, apply, verify, and destroy against the [floci](https://floci.io) AWS emulator. floci runs inside the runner VM, so no AWS account is needed and nothing runs on the lab server.

**Lab branch:** [`cicd-floci`](https://github.com/wetzel7/SYS-350/tree/cicd-floci)
**Services covered:** S3 (static website), DynamoDB, Lambda, IAM
**Project folder:** [`cicd-floci/`](https://github.com/wetzel7/SYS-350/tree/cicd-floci/cicd-floci), next to my earlier labs. GitHub only reads workflows from `.github/workflows/` at the repo root, so the workflow uses `defaults.run.working-directory` to run each step inside that folder.

## Repo layout

| Path | Lesson | Purpose |
|------|--------|---------|
| `cicd-floci/main.tf` | 2 | Provider pointed at floci, plus the S3 site, DynamoDB table, IAM role, and Lambda |
| `cicd-floci/site/index.html`, `site/error.html` | 2 | Static site files uploaded to S3 (`<h1>Hello from S3</h1>`) |
| `cicd-floci/lambda/lambda_function.py` | 2 | Python 3.12 handler (`lambda.zip` is built by CI, never committed) |
| `cicd-floci/.gitignore` | 2 | Keeps `.terraform/`, `terraform.tfstate*`, `lambda.zip`, `*.tfvars` out of git |
| `cicd-floci/.terraform.lock.hcl` | 2 | Pins the exact AWS provider version so every CI run resolves the same one |
| `.github/workflows/cicd.yml` (repo root) | 3-6 | The pipeline, one `terraform` job on `ubuntu-latest` |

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

<img width="770" height="500" alt="image" src="https://github.com/user-attachments/assets/0a7343d9-383a-4b46-9bea-1ec34631935b" />

<img width="486" height="113" alt="image" src="https://github.com/user-attachments/assets/afa88f7f-735c-4112-9a1f-b34709b7e67b" />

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

<img width="556" height="905" alt="image" src="https://github.com/user-attachments/assets/742b0754-25f9-4e52-80e8-32530d67da7b" />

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

Run #1 ("Add CI workflow: fmt, init, validate") passed all five steps.

My first push of the workflow was rejected with `refusing to allow a Personal Access Token to create or update workflow ... without 'workflow' scope`. My classic token only had the `repo` scope. I added the `workflow` scope to the same token and the push went through.

<img width="794" height="563" alt="image" src="https://github.com/user-attachments/assets/9cfe9686-bb48-480e-a267-14904aa6ad13" />

### Branch filters: the run that never starts

```bash
git checkout master             # this repo's default branch
git commit --allow-empty -m "Does this trigger anything?"
git push origin master           # no run appears

git checkout cicd-floci
git commit --allow-empty -m "Now on the lab branch"
git push origin cicd-floci      # run appears
```

The empty commit on `master` (`82a75f6`) didn't start a run, and the commit has no status check. That's because `push.branches` filters on the branch being pushed to, and only `cicd-floci` is listed. The same empty commit on `cicd-floci` (`21d3f44`) started run #2, which passed in 19s. For pull requests, `pull_request.branches` filters on the PR's target branch instead, so a PR into `cicd-floci` runs and a PR into `master` doesn't.

<img width="774" height="632" alt="image" src="https://github.com/user-attachments/assets/6b105b4f-f750-4b10-b58d-f3639649bdf7" />

<img width="870" height="380" alt="image" src="https://github.com/user-attachments/assets/30318794-1683-466e-8a40-2e4fad1b0842" />

<img width="778" height="711" alt="image" src="https://github.com/user-attachments/assets/ced4bcc4-4f7e-42ff-b094-2417efeedd12" />

<img width="789" height="814" alt="image" src="https://github.com/user-attachments/assets/58f2c33c-155a-458d-a0a6-c06efa333dad" />

### Beat 1: Formatting (runs #3 and #4)

I broke the formatting on purpose by changing line 48 from `  bucket = "${var.student_name}-course-website"` to `bucket="${var.student_name}-course-website"` (no spaces around `=`, no indent).

```bash
sed -i 's|^  bucket = "\${var.student_name}-course-website"|bucket="${var.student_name}-course-website"|' cicd-floci/main.tf
git commit -am "Beat 1: break formatting on the bucket line"
git push origin cicd-floci
```

<img width="1107" height="555" alt="image" src="https://github.com/user-attachments/assets/380fb0a8-bc0a-434a-af63-343ae356a097" />

Run #3 failed at Check formatting, and Initialize and Validate were skipped. The log lists the file that isn't formatted:

```text
Run terraform fmt -check -recursive
main.tf
Error: Terraform exited with code 3.
Error: Process completed with exit code 1.
```

<img width="780" height="691" alt="image" src="https://github.com/user-attachments/assets/db4320a8-a1d5-422c-b971-7958af2ce953" />

Running `terraform -chdir=cicd-floci fmt` fixed `main.tf`, and run #4 passed.

<img width="699" height="364" alt="image" src="https://github.com/user-attachments/assets/2097c687-8980-4251-a518-53e081dadb0b" />

<img width="785" height="641" alt="image" src="https://github.com/user-attachments/assets/86b5c907-4c9c-4284-aa93-3e6c62c1dc8f" />

### Beat 2: Undeclared variable (runs #5 and #6)

Next I changed `var.student_name` to `var.student_nam` in the bucket name. Formatting was still fine, so Check formatting and Initialize passed, and Validate configuration failed:

```text
Run terraform validate -no-color
Error: Reference to undeclared input variable

  on main.tf line 48, in resource "aws_s3_bucket" "website":
  48:   bucket = "${var.student_nam}-course-website"

An input variable with the name "student_nam" has not been declared. Did you
mean "student_name"?
Error: Terraform exited with code 1.
```

<img width="780" height="550" alt="image" src="https://github.com/user-attachments/assets/769d7edd-6a24-47fc-a54c-4e0b4c5cdb71" />

<img width="451" height="328" alt="image" src="https://github.com/user-attachments/assets/e09798d4-f753-4d01-b61e-e1db329c2931" />

I changed it back to `var.student_name` and run #6 passed.

<img width="913" height="324" alt="image" src="https://github.com/user-attachments/assets/cc8605be-d8ea-4806-8f85-6a4358ba1f59" />

<img width="454" height="521" alt="image" src="https://github.com/user-attachments/assets/83be2c58-959b-4493-9abc-7bc42383ddc3" />

In both cases I expanded the failed step and read down to the first `Error:` line. The fmt error only gave the file name. The validate error gave the file, line number, and resource, and suggested the correct variable name.

## Lesson 4: floci in the pipeline and a saved plan

floci is started with a `docker run` step instead of a `services:` container. Lambda needs `/var/run/docker.sock` mounted, and service containers can't mount volumes.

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

Run #7 ("Add Start floci and saved Plan steps") passed in 36s. The step pulled `floci/floci:latest`, the health check loop printed `floci is healthy`, and Plan saved its output to `tfplan`:

```text
Plan: 8 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + function_name = "student-items-api"
  + site_url      = (known after apply)
  + table_name    = "student-course-items"

Saved the plan to: tfplan
```

<img width="594" height="167" alt="image" src="https://github.com/user-attachments/assets/75cb487d-7f5b-4874-b304-1e0b6b71ede8" />

<img width="800" height="761" alt="image" src="https://github.com/user-attachments/assets/204c9179-8548-4bce-82ec-d6be9640ad3e" />

<img width="800" height="761" alt="image" src="https://github.com/user-attachments/assets/6329a444-5287-4244-9e0e-5a814223f790" />

### Beat 3: Missing skip flag (runs #8 and #9)

```bash
sed -i '/skip_requesting_account_id/d' cicd-floci/main.tf
git commit -am "Beat 3: remove skip_requesting_account_id"
git push origin cicd-floci
```

The config was still valid, so format, init, validate, and Start floci all passed. Plan failed in run #8. Without that flag the provider tries to look up the AWS account ID for the `test` keys, and that request goes to real AWS instead of floci:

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

The STS `GetCallerIdentity` call returning `403 InvalidClientTokenId` means the real AWS Security Token Service rejected the fake keys. The error points at the `provider "aws"` block instead of a resource, and the docs link in the full log mentions `skip_requesting_account_id` by name. I restored the line with `git checkout HEAD~1 -- cicd-floci/main.tf` and run #9 passed.

<img width="923" height="437" alt="image" src="https://github.com/user-attachments/assets/d0d8f00a-ccb2-40a6-bb8f-0b6e59dfd426" />

<img width="800" height="761" alt="image" src="https://github.com/user-attachments/assets/ae38c6e4-370d-4b95-8409-ef3af1a9be13" />

<img width="600" height="210" alt="image" src="https://github.com/user-attachments/assets/e4e02459-6d47-4c39-a191-0d3f5c2302d4" />

## Lesson 5: Apply, verify, destroy (runs #10 to #14)

This lesson added Apply, Build Lambda package, and two Verify steps, and later Destroy. The deploy steps all have `if: github.event_name == 'push'`, and Apply uses the saved `tfplan` instead of planning again.

### Beat 4: Step ordering (run #10)

The first version had Build Lambda package after Apply. Plan still passed, since the Lambda's `filename` is only a string at plan time and there's no `source_hash` that would make the provider open the file. Apply created 7 of the 8 resources and then failed on the Lambda:

```text
aws_s3_bucket_versioning.website: Creation complete after 2s [id=student-course-website]

Error: reading ZIP file (./lambda.zip): open ./lambda.zip: no such file or directory

  with aws_lambda_function.api,
  on main.tf line 108, in resource "aws_lambda_function" "api":
 108: resource "aws_lambda_function" "api" {
```

The steps after Apply were skipped. I moved Build Lambda package up to right after Validate, before Start floci and Plan. Apply needs `lambda.zip`, so the step that creates it has to run first.

<img width="914" height="934" alt="image" src="https://github.com/user-attachments/assets/2f808627-d3c7-4846-95af-86fced3a3b30" />

### Beat 5: Missing env block (runs #11 to #13)

With the build moved, run #11 reached `Apply complete! Resources: 8 added`, but Verify S3 website failed with exit code 1. There was no `env:` block yet, so `${TF_VAR_student_name}` was empty and curl requested `http://localhost:4566/-course-website/index.html`. That's a 404, so curl returned nothing and grep failed.

<img width="913" height="568" alt="image" src="https://github.com/user-attachments/assets/b640e0e6-5bb6-433c-b803-8ab0531a0c6f" />

I hardcoded the bucket name for run #12, and Verify S3 passed. Then Verify DynamoDB and Lambda failed. The Terraform provider has its credentials in `main.tf`, but the AWS CLI reads them from the environment, and it complained about the region first:

```text
aws: [ERROR]: An error occurred (NoRegion): You must specify a region.
```

<img width="884" height="913" alt="image" src="https://github.com/user-attachments/assets/f434f2e6-8fc0-46eb-a576-63146a6dd008" />

For run #13 I set only `AWS_DEFAULT_REGION`, which got the CLI to the credentials error:

```text
aws: [ERROR]: An error occurred (NoCredentials): Unable to locate credentials.
```

<img width="860" height="592" alt="image" src="https://github.com/user-attachments/assets/1082fed8-e6d9-4897-a62c-a68758c71c73" />

For run #14 I put `${TF_VAR_student_name}` back in the URL and added a job-level `env:` block under `runs-on:`. Every `run:` step starts a new shell, so exporting a variable in one step wouldn't carry over to the next. Setting it at the job level gives all the steps the same four variables:

```yaml
jobs:
  terraform:
    runs-on: ubuntu-latest
    env:
      AWS_ACCESS_KEY_ID: test
      AWS_SECRET_ACCESS_KEY: test
      AWS_DEFAULT_REGION: us-east-1
      TF_VAR_student_name: student
    defaults:
      run:
        working-directory: cicd-floci
```

<img width="800" height="761" alt="image" src="https://github.com/user-attachments/assets/dfe22da4-f427-4b73-a00d-b684d5e1b4d7" />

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

### Full passing run (#14)

Run #14 ("Beat 5 fix: job-level env block, add Destroy") passed every step in 1m 7s. Apply added 8 resources, Verify S3 found `<h1>Hello from S3</h1>`, the CLI listed the table and the function, and Destroy removed everything:

```text
aws_lambda_function.api: Destruction complete after 0s
aws_iam_role.lambda: Destruction complete after 0s
aws_s3_bucket.website: Destruction complete after 0s

Destroy complete! Resources: 8 destroyed.
```

Destroy runs in reverse dependency order, so the Lambda was removed before its IAM role and the S3 objects before their bucket.

<img width="910" height="612" alt="image" src="https://github.com/user-attachments/assets/8fd6bdff-9e54-4690-8ecb-660a99a24abf" />

<img width="800" height="761" alt="image" src="https://github.com/user-attachments/assets/55ccb584-e429-4a45-885b-225969cd3e3a" />

<img width="800" height="761" alt="image" src="https://github.com/user-attachments/assets/5bfc5faa-e9fa-4c44-84b4-54fb79624dea" />

## Lesson 6: Pull requests and gating (runs #15 and #16)

```bash
git checkout cicd-floci
git checkout -b update-greeting
sed -i 's|<p>Deployed by Terraform from a GitHub Actions run.</p>|<p>Updated through a pull request, then deployed by the merge run.</p>|' cicd-floci/site/index.html
git commit -am "Reword the index page paragraph"
git push -u origin update-greeting
```

I only changed the paragraph and left `<h1>Hello from S3</h1>` alone, since Verify S3 checks for it. Then I opened [PR #1](https://github.com/wetzel7/SYS-350/pull/1) from `update-greeting` into `cicd-floci`. GitHub picks `master` as the base by default, and a PR into `master` wouldn't start a run because `pull_request.branches` filters on the target branch.

**PR run (#15):** everything through Plan passed, and Apply, both Verify steps, and Destroy were skipped. The event was `pull_request`, so `github.event_name == 'push'` was false for those steps. The change got planned against floci but wasn't deployed.

<img width="800" height="761" alt="image" src="https://github.com/user-attachments/assets/e5a0f378-6a67-40dc-8d21-30abefa12129" />

<img width="800" height="761" alt="image" src="https://github.com/user-attachments/assets/a56f0679-b27c-482e-a11f-58c6b0b739d5" />

**Merge run (#16):** merging the PR created commit `0f4d1a8` on `cicd-floci`, which counts as a push, so all the steps ran. It passed in 1m 2s, and Verify S3 still found the heading on the edited page.

<img width="800" height="761" alt="image" src="https://github.com/user-attachments/assets/7d0ede2a-95e1-41ca-95e1-969e582d714d" />

<img width="800" height="761" alt="image" src="https://github.com/user-attachments/assets/d679852c-ee48-4e05-92b3-dc228eb340e1" />

The workflow uses `pull_request` and not `pull_request_target`, which would run the PR author's code with write access and secrets.

## Lesson 7: Why destroy, and what changes with real infrastructure

- **Destroy every run:** the runner VM and floci are thrown away when the job ends, but running Destroy shows the config can clean up after itself.
- **State:** `terraform.tfstate` only exists on the runner's disk here and is lost after the job. A real pipeline would use a remote backend like S3 with a lock table, or HCP Terraform.
- **Credentials:** putting `test`/`test` in the YAML is only OK because floci doesn't check them. Real keys would go in GitHub secrets or come from OIDC.
- **Gated apply:** plan on the PR and apply after the merge, like in Lesson 6, with branch protection on the deploy branch.

## Deliverables

| # | Deliverable | Where |
|---|-------------|-------|
| 1 | Repo URL on branch `cicd-floci` | https://github.com/wetzel7/SYS-350/tree/cicd-floci |
| 2 | Red run with the failed step expanded | Beats 1-5 above (e.g. run #8 STS error, run #10 `lambda.zip`) |
| 3 | Final green run, all steps through Destroy | Run #14 (Lesson 5) and merge run #16 (Lesson 6) |
| 4 | Reflection | below |

### Reflection

The failure that taught me the most was Beat 5. Verify S3 failed with just exit code 1, and then the AWS CLI failed twice (first `NoRegion`, then `Unable to locate credentials`), even though Terraform had just applied fine with the same dummy keys. That's when I realized the provider and the CLI get their credentials in different ways, and because each `run:` step is a new shell, the variables have to be set once in a job-level `env:` block instead of exported in one step. I also got in the habit of reading a red log down to the first `Error:` line, which is how I traced the Beat 3 STS error back to the missing `skip_requesting_account_id` flag.

## Source code

Full Terraform: https://github.com/wetzel7/SYS-350/tree/cicd-floci/cicd-floci
Workflow: https://github.com/wetzel7/SYS-350/blob/cicd-floci/.github/workflows/cicd.yml
