# SYS-350 Module 8 Enrichment: Local AWS with floci

Run real AWS services **locally** with the [floci](https://floci.io) emulator and manage them with the standard `hashicorp/aws` Terraform provider. No AWS account required.

**Services covered:** S3, DynamoDB, Lambda, IAM, EC2, RDS

## Repo layout

| Path | Lesson | Purpose |
|------|--------|---------|
| `docker-compose.yml` | 2 | Runs floci on ports 4566 and 7001 with the Docker socket mounted |
| `main.tf` | 3-8 | One cumulative Terraform config (provider + all resources) |
| `site/index.html`, `site/error.html` | 4 | Static site files uploaded to S3 |
| `lambda/lambda_function.py`, `lambda.zip` | 5 | Python 3.12 handler and deployment package |
| `lab-key.pub` | 6 | Public half of the throwaway SSH key |

## Lesson 2: Install floci

```yaml
services:
  floci:
    image: floci/floci:latest
    ports:
      - "4566:4566"
      - "7001:7001"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - FLOCI_SERVICES_UI_ENABLED=false
```

```bash
docker compose up -d
curl http://localhost:4566/_floci/health | python3 -m json.tool
```

<img width="665" height="965" alt="image" src="https://github.com/user-attachments/assets/e19a581b-36fc-4b70-ae6a-624789fc19d8" />

## Lesson 3: Terraform provider config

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
    ec2      = "http://localhost:4566"
    rds      = "http://localhost:4566"
  }

  access_key = "test"
  secret_key = "test"

  skip_credentials_validation = true
  skip_metadata_api_check     = true
  skip_requesting_account_id  = true

  s3_use_path_style = true
}
```

`s3_use_path_style = true` is required so S3 URLs resolve locally.

<img width="480" height="302" alt="image" src="https://github.com/user-attachments/assets/0c280581-5f3b-4695-9c71-4d4f566173be" />


## Lesson 4: S3 static website

Terraform creates a versioned bucket with website hosting and uploads `site/index.html` and `site/error.html` using `source`, `source_hash = filemd5(...)` and `content_type = "text/html"`.

```bash
terraform init
terraform apply -auto-approve
terraform state list | grep aws_s3_object
curl http://localhost:4566/my-course-website/index.html
```

<img width="456" height="161" alt="image" src="https://github.com/user-attachments/assets/1a659622-0319-4120-971f-3efb497164ec" />

## Lesson 5: DynamoDB + Lambda + IAM

- `CourseItems` table, `PAY_PER_REQUEST`, hash key `id` (type S)
- `lambda-role` IAM role with an `sts:AssumeRole` trust policy for `lambda.amazonaws.com`
- `items-api` Lambda: `python3.12`, handler `lambda_function.lambda_handler`, `filename = lambda.zip`, `role = aws_iam_role.lambda.arn`

```bash
export AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test AWS_DEFAULT_REGION=us-east-1
aws dynamodb list-tables --endpoint-url http://localhost:4566
```

<img width="639" height="208" alt="image" src="https://github.com/user-attachments/assets/16f959eb-7235-4053-81cf-ac4c69e3f990" />

## Lesson 6: EC2 instance

- `data.aws_ami` (most_recent, owners `amazon`, name filter `al2023-ami-2023*-kernel-*-x86_64`)
- `web-sg` security group: ingress TCP 80 from 0.0.0.0/0, egress all
- `aws_key_pair` from `lab-key.pub`, attached via `key_name`
- `aws_instance.web`: `t3.micro`, tagged `Name = test-web`

```bash
ssh-keygen -t ed25519 -f lab-key -N ""
terraform apply -auto-approve
docker ps | grep ec2-i-
ssh -i lab-key -o StrictHostKeyChecking=accept-new -o UserKnownHostsFile=/dev/null -p 2200 root@localhost
cat /etc/os-release | head -2
```

<img width="904" height="698" alt="image" src="https://github.com/user-attachments/assets/6c1eeb3e-bfe8-4741-ad03-514174bd83ca" />

## Lesson 7: RDS PostgreSQL

`aws_db_instance.postgres`: identifier `student-postgres`, engine `postgres` 16.3, `db.t3.micro`, 20 GB, db `appdb`, `skip_final_snapshot = true`, plus a `db_endpoint` output.

```bash
aws rds describe-db-instances --endpoint-url http://localhost:4566
terraform output db_endpoint
docker run --rm -it --network host postgres:16-alpine psql "host=127.0.0.1 port=7001 user=admin dbname=appdb password=YOUR_DB_PASSWORD"
```

```sql
CREATE TABLE students (id SERIAL PRIMARY KEY, name VARCHAR(50));
INSERT INTO students (name) VALUES ('Alice'), ('Bob');
SELECT * FROM students;
```

<img width="761" height="189" alt="image" src="https://github.com/user-attachments/assets/03b7b1bd-ef29-43c9-96b2-56812d4d9d1e" />

<img width="895" height="724" alt="image" src="https://github.com/user-attachments/assets/ae49d18b-bced-46f1-9457-8615be6ca5db" />


## Lesson 8: PHP + Apache on EC2

`aws_instance.php` uses `user_data` to install `httpd php php-mysqlnd` with `dnf`, write `/var/www/html/index.php`, start `/usr/sbin/php-fpm` and `/usr/sbin/httpd` by absolute path (no `systemctl` in the container), move Apache to port 8080, and write `/tmp/php-ready`.

```bash
docker exec CONTAINER_ID cat /tmp/php-ready
docker exec CONTAINER_ID curl -s http://localhost:8080/
```

<img width="670" height="65" alt="image" src="https://github.com/user-attachments/assets/8bfc26a7-8d41-4da5-a52b-5731c76e56d6" />

## Cleanup

```bash
terraform state list
terraform destroy -auto-approve
docker ps -a | grep ec2-i-
```

<img width="757" height="233" alt="image" src="https://github.com/user-attachments/assets/9d2c15ef-9c06-4555-9ba9-88d94e3aa7c1" />

<img width="748" height="648" alt="image" src="https://github.com/user-attachments/assets/2ff84404-6dfe-442c-ad3b-2c21a169718e" />

## Source code

Full Terraform and files: https://github.com/wetzel7/SYS-350/tree/master/aws
