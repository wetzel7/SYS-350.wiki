# SYS-350 Module 4: Docker with Terraform

## Setup: Prerequisites Verification

Before starting, confirm Docker and Terraform are installed and the Docker daemon is running.

```bash
docker version
systemctl is-active docker
terraform version
docker ps -a
```

<img width="964" height="810" alt="image" src="https://github.com/user-attachments/assets/6377fb9e-1ab6-4f61-aaf6-81d8fa02ea67" />

> Running container is my server partner's work
---

## Docker Compose LAMP Stack

### Project Files

Copy the lab zip to the server and unzip it:

```bash
scp lamp-stack.zip cncs-sysadmin@<server-ip>:
ssh cncs-sysadmin@<server-ip>
unzip lamp-stack.zip
cd lamp-stack/
ls -R
```

<!-- SCREENSHOT: ls -R showing docker-compose.yml, db/init.sql, php/Dockerfile, php/src/index.php -->

### docker-compose.yml

The compose file defines two services (`db` and `web`), a named volume (`db_data`), a bridge network (`lamp-network`), and mounts `init.sql` into the MySQL init directory.

```yaml
services:
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: myapp
      MYSQL_USER: appuser
      MYSQL_PASSWORD: apppassword
    volumes:
      - db_data:/var/lib/mysql
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - lamp-network

  web:
    build:
      context: ./php
      dockerfile: Dockerfile
    ports:
      - "8080:80"
    volumes:
      - ./php/src:/var/www/html
    depends_on:
      - db
    environment:
      DB_HOST: db
      DB_USER: appuser
      DB_PASSWORD: apppassword
      DB_NAME: myapp
    networks:
      - lamp-network

volumes:
  db_data:

networks:
  lamp-network:
```

<!-- SCREENSHOT: cat docker-compose.yml -->

### Run the Stack

```bash
docker compose up -d
docker compose ps
```

<!-- SCREENSHOT: docker compose up -d and docker compose ps showing both containers running -->

### Test with curl

```bash
curl http://localhost:8080
```

<!-- SCREENSHOT: curl output showing "Connected to MySQL successfully!" and DB time -->

### Tear Down

```bash
docker compose down
```

<!-- SCREENSHOT: docker compose down -->

---

## Terraform Provider and Resources (main.tf)

### Project Directory

Create the Terraform project inside the course repo and copy the Docker support files (no `docker-compose.yml`):

```bash
mkdir -p ~/sys350-infra/lamp-stack-terraform
cp -r ~/lamp-stack/db ~/lamp-stack/php ~/sys350-infra/lamp-stack-terraform/
cd ~/sys350-infra/lamp-stack-terraform
ls -R
```

<!-- SCREENSHOT: ls -R showing db/ and php/ copied, no docker-compose.yml -->

### Provider Setup

Create `main.tf` with the `terraform` block (`kreuzwerker/docker`, version `~> 3.0`) and the `docker` provider pointing at the local Docker socket:

```hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {
  host = "unix:///var/run/docker.sock"
}
```

<!-- SCREENSHOT: main.tf provider block -->

### Network, Volume, and Images

Add the singular resources. Every name uses the `var.student_name` prefix.

```hcl
resource "docker_network" "lamp_network" {
  name   = "${var.student_name}-lamp-network"
  driver = "bridge"
}

resource "docker_volume" "db_data" {
  name = "${var.student_name}-db-data"
}

resource "docker_image" "mysql" {
  name = "mysql:8.0"
}

resource "docker_image" "web" {
  name = "${var.student_name}-lamp-web:latest"
  build {
    context    = abspath("${path.module}/php")
    dockerfile = "Dockerfile"
  }
}
```

<!-- SCREENSHOT: main.tf network, volume, mysql image, web image (build) -->

### Database Container

```hcl
resource "docker_container" "db" {
  name  = "${var.student_name}-db"
  image = docker_image.mysql.image_id

  env = [
    "MYSQL_ROOT_PASSWORD=${var.mysql_root_password}",
    "MYSQL_DATABASE=${var.mysql_database}",
    "MYSQL_USER=${var.mysql_user}",
    "MYSQL_PASSWORD=${var.mysql_password}",
  ]

  volumes {
    volume_name    = docker_volume.db_data.name
    container_path = "/var/lib/mysql"
  }

  volumes {
    host_path      = abspath("${path.module}/db/init.sql")
    container_path = "/docker-entrypoint-initdb.d/init.sql"
  }

  networks_advanced {
    name = docker_network.lamp_network.name
  }
}
```

<!-- SCREENSHOT: main.tf db container -->

### terraform init

```bash
terraform init
```

<!-- SCREENSHOT: terraform init success (kreuzwerker/docker installed) -->

---

## Variables and Student Isolation (variables.tf)

Create `variables.tf`. No credentials or names are hardcoded in `main.tf`; everything comes from these variables.

```hcl
variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}

variable "web_port" {
  description = "Host port for the web server"
  type        = number
  default     = 8080
}

variable "mysql_root_password" {
  description = "MySQL root password"
  type        = string
  default     = "rootpassword"
  sensitive   = true
}

variable "mysql_database" {
  description = "MySQL database name"
  type        = string
  default     = "myapp"
}

variable "mysql_user" {
  description = "MySQL application user"
  type        = string
  default     = "appuser"
}

variable "mysql_password" {
  description = "MySQL application password"
  type        = string
  default     = "apppassword"
  sensitive   = true
}
```

<!-- SCREENSHOT: variables.tf (all 6 variables) -->

### Validation Check (student_name regex)

Confirm the regex rejects an invalid name:

```bash
terraform plan -var="student_name=Bad_Name1"
```

<!-- SCREENSHOT: validation error "Student name must be 2-10 lowercase letters." -->

### terraform.tfvars

Create `terraform.tfvars` (auto-loaded by Terraform) with your personal settings. Use a port that doesn't collide with your lab partner's (e.g., 8080 vs 8081).

```hcl
student_name = "<yourname>"
web_port     = 8080
web_count    = 1
```

<!-- SCREENSHOT: cat terraform.tfvars -->

---

## Scaling with count

### web_count Variable

Add to `variables.tf`:

```hcl
variable "web_count" {
  description = "Number of web containers to deploy"
  type        = number
  default     = 1
}
```

<!-- SCREENSHOT: web_count variable in variables.tf -->

### Scalable Web Container

Add the web container to `main.tf`. `count = var.web_count` replicates it; the name and external port both scale with `count.index`.

```hcl
resource "docker_container" "web" {
  count = var.web_count
  name  = "${var.student_name}-web-${count.index}"
  image = docker_image.web.image_id

  ports {
    internal = 80
    external = var.web_port + count.index
  }

  volumes {
    host_path      = abspath("${path.module}/php/src")
    container_path = "/var/www/html"
  }

  env = [
    "DB_HOST=${var.student_name}-db",
    "DB_USER=${var.mysql_user}",
    "DB_PASSWORD=${var.mysql_password}",
    "DB_NAME=${var.mysql_database}",
  ]

  networks_advanced {
    name = docker_network.lamp_network.name
  }

  depends_on = [docker_container.db]
}
```

<!-- SCREENSHOT: main.tf web container with count, count.index name, var.web_port + count.index -->

### outputs.tf

Create `outputs.tf` so Terraform prints every URL and container name after deployment:

```hcl
output "web_urls" {
  description = "URLs for all web containers"
  value = [
    for i in range(var.web_count) :
    "http://localhost:${var.web_port + i}"
  ]
}

output "container_names" {
  description = "Names of all web containers"
  value       = docker_container.web[*].name
}
```

<!-- SCREENSHOT: outputs.tf -->

### Format and Validate

```bash
terraform fmt
terraform validate
```

<!-- SCREENSHOT: terraform fmt / terraform validate "Success! The configuration is valid." -->

### Project Layout

```bash
ls -la
ls -R db php
```

<!-- SCREENSHOT: project layout (main.tf, variables.tf, outputs.tf, terraform.tfvars, .gitignore, db/, php/) -->

---

## Deployment and Verification

### terraform plan (1 container)

```bash
terraform plan
```

<!-- SCREENSHOT: plan output: network, volume, 2 images, db container, 1 web container -->

### terraform apply (1 container)

```bash
terraform apply
```

<!-- SCREENSHOT: apply complete with web_urls / container_names outputs -->

### Verify Containers and curl

```bash
docker ps --filter "name=<yourname>"
curl http://localhost:8080
```

<!-- SCREENSHOT: docker ps showing <yourname>-db and <yourname>-web-0; curl "Connected to MySQL successfully!" -->

### Scale to 10

Edit `terraform.tfvars` and set `web_count = 10`, then:

```bash
terraform plan
terraform apply
```

<!-- SCREENSHOT: terraform.tfvars with web_count = 10 -->
<!-- SCREENSHOT: plan showing 9 containers to add -->
<!-- SCREENSHOT: apply complete with 10 web_urls in outputs -->

### Verify All 10 Containers

```bash
docker ps --filter "name=<yourname>-web"
for port in $(seq 8080 8089); do
  curl -s http://localhost:$port | head -1
done
```

<!-- SCREENSHOT: docker ps showing <yourname>-web-0 through <yourname>-web-9 -->
<!-- SCREENSHOT: curl loop output, "Connected to MySQL" from all 10 ports -->

### Scale Back Down to 1

Edit `terraform.tfvars` and set `web_count = 1`, then:

```bash
terraform plan
terraform apply
docker ps --filter "name=<yourname>"
```

<!-- SCREENSHOT: plan showing 9 containers to destroy -->
<!-- SCREENSHOT: apply complete + docker ps back to db and web-0 -->

### Verify State Tracks All Resources

```bash
terraform state list
terraform output
```

<!-- SCREENSHOT: terraform state list / terraform output -->

### terraform destroy

```bash
terraform destroy
```

<!-- SCREENSHOT: destroy complete -->

### Verify Cleanup

```bash
docker ps -a --filter "name=<yourname>"
docker network ls --filter "name=<yourname>"
docker volume ls --filter "name=<yourname>"
```

<!-- SCREENSHOT: empty docker ps / network ls / volume ls -->

---

## GitHub Push

### .gitignore

Create `.gitignore` inside `lamp-stack-terraform/`. Unlike Lab 03, `terraform.tfvars` **is** ignored for this lab since it holds student-specific settings.

```
terraform.tfvars
.terraform/
.terraform.lock.hcl
terraform.tfstate
terraform.tfstate.backup
terraform.tfstate.*.backup
crash.log
```

<!-- SCREENSHOT: cat .gitignore -->

### Commit

```bash
cd ~/sys350-infra
terraform fmt -recursive
git add lamp-stack-terraform/
git status
git commit -m "Add Terraform config for scalable Docker LAMP stack"
```

<!-- SCREENSHOT: git status (no terraform.tfvars, .terraform/, or state files staged) + commit -->

### Push to GitHub

```bash
git push
```

<!-- SCREENSHOT: git push output -->

### Confirm Tracked Files

```bash
git ls-files lamp-stack-terraform/
```

<!-- SCREENSHOT: git ls-files showing main.tf, variables.tf, outputs.tf, .gitignore, db/, php/ (no tfvars/state) -->

### GitHub Repository View

<!-- SCREENSHOT: GitHub view of lamp-stack-terraform/ folder -->
<!-- SCREENSHOT: GitHub commit history showing the commit message -->

---

## Reflection Questions

1. What did you like the most about this exercise?


2. What did you like the least about this exercise?


---