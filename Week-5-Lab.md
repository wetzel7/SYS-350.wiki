# Module 4: Docker with Terraform
 

## Dockerizing the LAMP Stack
 
#### Project Structure
 
Below is the configuration layout for my LAMP stack, with an explanation of what each component does:
 
```
lamp-stack/
├── docker-compose.yml   # Defines services, networks, volumes
├── db/
│   └── init.sql         # Runs on MySQL first start (creates table, inserts rows)
└── php/
    ├── Dockerfile       # Builds the PHP/Apache image
    └── src/
        └── index.php    # Application code (connects to MySQL, queries DB time)
```
 
`docker-compose.yml` is found at the root. Docker Compose uses relative paths starting from the `docker-compose.yml` location.
 
#### Supporting Files
 
Before running Docker Compose, I created the supporting files the stack depends on.
 
`db/init.sql` runs automatically on MySQL's first start and seeds the database:
 
```sql
CREATE TABLE IF NOT EXISTS test (id INT PRIMARY KEY AUTO_INCREMENT, message VARCHAR(255));
INSERT INTO test (message) VALUES ('Hello from MySQL!');
```
 
`php/Dockerfile` builds the PHP/Apache image with the `mysqli` extension:
 
```dockerfile
FROM php:8.0-apache
RUN docker-php-ext-install mysqli
COPY src/ /var/www/html/
```
 
`php/src/index.php` connects to MySQL using environment variables and prints the connection status and DB time:
 
```php
<?php
$host = getenv('DB_HOST');
$user = getenv('DB_USER');
$pass = getenv('DB_PASSWORD');
$db   = getenv('DB_NAME');
 
$conn = new mysqli($host, $user, $pass, $db);
if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}
echo "Connected to MySQL successfully!";
$result = $conn->query("SELECT NOW() as time");
$row = $result->fetch_assoc();
echo "<br>DB Time: " . $row['time'];
?>
```
 
#### The LAMP Stack docker-compose.yml
 
The file below defines both services (`db` and `web`), a named volume (`db_data`), a bridge network (`lamp-network`), and mounts `init.sql` into MySQL's init directory. This is the configuration that will be converted to Terraform.
 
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
      - "8081:80"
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
 
<img width="495" height="187" alt="image" src="https://github.com/user-attachments/assets/518162b7-0cd5-40f9-b326-ca02d46714ee" />
#### Running the Stack
 
Running with Docker Compose:
 
```bash
docker compose up -d
```
 
<img width="917" height="802" alt="image" src="https://github.com/user-attachments/assets/8ed7f1c3-75d2-4465-979f-7271429fcae9" />
<img width="939" height="282" alt="image" src="https://github.com/user-attachments/assets/04803b69-5184-44bf-b4b4-143e250f1e19" />

> builds and starts containers
 
```bash
docker compose ps
```
 
<img width="947" height="157" alt="image" src="https://github.com/user-attachments/assets/7ba3a2bb-eccb-4746-908e-b4d0621179ac" />

> checks container status
 
```bash
docker compose logs -f
```
 
<img width="927" height="506" alt="image" src="https://github.com/user-attachments/assets/136acc96-7558-4137-8a97-57b4a9c6222e" />

> view logs
 
```bash
curl http://localhost:8081
```
 
<img width="895" height="46" alt="image" src="https://github.com/user-attachments/assets/4b33a53c-a85d-4fb9-a30d-872fa87eaf2e" />

> tests the application
 
```bash
docker compose down
```
 
<img width="933" height="141" alt="image" src="https://github.com/user-attachments/assets/9d472974-d252-497a-84ec-0493526c84f4" />

> destroys when done
 
---
 
## From Docker Compose to Terraform
 
### Creating the Terraform Project
 
<img width="259" height="140" alt="image" src="https://github.com/user-attachments/assets/2c10c35e-ed65-4560-9b1e-d2310ac5dac9" />
 
#### The Docker Terraform Provider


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

<img width="378" height="238" alt="image" src="https://github.com/user-attachments/assets/cbdb2319-1c62-4cc5-a53d-76e63d6979d0" />
 
#### Adding Resources to main.tf

```hcl

# Adding the Network
# networks:
#   lamp-network:

resource "docker_network" "lamp_network" {
  name   = "${var.student_name}-lamp-network" # prefixed to avoid collision with lab partner
  driver = "bridge"                           # isolated virtual network for the stack
}

# Adding the Volume
# volumes:
#   db_data:

resource "docker_volume" "db_data" {
  name = "${var.student_name}-db-data" # named volume persists MySQL data across restarts
}

# Adding the MySQL Image
# db:
#   image: mysql:8.0

resource "docker_image" "mysql" {
  name = "mysql:8.0" # pulls the official MySQL 8.0 image from Docker Hub
}

# Adding the MySQL Container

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

# Adding the PHP Image (build)
# web:
#   build:
#     context: ./php
#     dockerfile: Dockerfile

resource "docker_image" "web" {
  name = "${var.student_name}-lamp-web:latest"
  build {
    context    = abspath("${path.module}/php")
    dockerfile = "Dockerfile"
  }
}

# Adding the Web Container
# The web container maps ports, mounts the source code, and connects to the db through environment variables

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
 
<img width="611" height="708" alt="image" src="https://github.com/user-attachments/assets/63fe255c-88af-413c-8e0d-0e8f76a0f3e3" />

<img width="516" height="708" alt="image" src="https://github.com/user-attachments/assets/94341f54-69d4-48cf-96f9-4c963a7840c4" />


---
 
## Variables and Student Isolation
 
Terraform reads all `.tf` files in the current directory and merges them into one configuration. Splitting variables into `variables.tf` keeps the main resource definitions clean. Two students share each server, so every resource name and port uses my `student_name` prefix to avoid collisions.
 
Now create a `variables.tf` file to house these variables for terraform to read.
 
```hcl
# variables.tf - All variable definitions for the LAMP stack
 
# variables.tf - All variable definitions for the LAMP stack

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
  default     = 8081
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

variable "web_count" {
  description = "Number of web containers to deploy"
  type        = number
  default     = 1
}
```
 
<img width="713" height="945" alt="image" src="https://github.com/user-attachments/assets/853c5054-26ed-4ee3-9a9e-167a45daac5a" />


#### Validation Check
 
To confirm the `student_name` regex works, run a plan with an invalid name:
 
```bash
terraform plan -var="student_name=Bad_Name1"
```
 
<img width="914" height="573" alt="image" src="https://github.com/user-attachments/assets/669cbf16-c7f8-4073-ad17-1e131768ad6f" />
 
#### Create terraform.tfvars
 
Next, I created `terraform.tfvars` with my personal settings. Terraform loads it automatically. It does not get committed to Git because it holds sensitive information.
 
```hcl
# terraform.tfvars - lsavage
student_name = "lsavage"
web_port     = 8081
web_count    = 1
```
 
<img width="632" height="120" alt="image" src="https://github.com/user-attachments/assets/f4fc88cd-32fd-4326-80ba-57cbf6787cad" />

---
 
## Scaling to 10 Containers
 
#### Why Scale with Terraform?
 
Docker Compose can scale with `docker compose up --scale web=10`, but all instances share the same name and port, which causes conflicts. Terraform gives you individual control over each container with unique names, unique ports, and independent lifecycle management.
 
#### Count Parameter
 
The `count` parameter in Terraform creates multiple instances of a resource, each getting a unique index from `0` to `count - 1`. The `web_count` variable controls how many web containers are created, and both the container name and host port scale with `count.index`.
 
Below shows the changes made to `main.tf` for scaling:
 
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

<img width="288" height="86" alt="image" src="https://github.com/user-attachments/assets/acb771d3-8226-4a31-9df8-24eb2082abee" />

 
With `web_count = 10`, this produces:
 

| count.index | Container Name | Host Port |
|---|---|---|
| 0 | lsavage-web-0 | 8081 |
| 1 | lsavage-web-1 | 8082 |
| ... | ... | ... |
| 9 | lsavage-web-9 | 8090 |
 
#### Create outputs.tf
 
```hcl
# outputs.tf - Displays URLs and container names after deployment

output "web_urls" {
  description = "URLs for all web containers"
  value       = [for i in range(var.web_count) : "http://localhost:${var.web_port + i}"]
}

output "web_container_names" {
  description = "Names of all web containers"
  value       = [for c in docker_container.web : c.name]
}

output "db_container_name" {
  description = "Name of the database container"
  value       = docker_container.db.name
}

output "network_name" {
  description = "Name of the Docker network"
  value       = docker_network.lamp_network.name
}

output "volume_name" {
  description = "Name of the persistent database volume"
  value       = docker_volume.db_data.name
}
```

 
<img width="818" height="506" alt="image" src="https://github.com/user-attachments/assets/56b47ad1-6e2d-41db-aab1-54ef51a3e06f" />
 
#### Format and Validate
 
```bash
terraform fmt
terraform validate
```
 
<img width="605" height="95" alt="image" src="https://github.com/user-attachments/assets/6ac5e43e-9924-4ac7-9e6e-bb2465fc382e" />

---
 
## Deploy and Verify
 
The final directory looks like this:
 
<img width="497" height="291" alt="image" src="https://github.com/user-attachments/assets/54ae2efc-4949-4184-ab4f-48694a44d405" />
 
#### Step One: Initialize
 
```bash
terraform init
```
 
<img width="775" height="335" alt="image" src="https://github.com/user-attachments/assets/a6072d14-64ef-4e74-9cc8-94ae0fd630e4" />
 
#### Step Two: Plan with One Container
 
```bash
terraform plan
```
 
<img width="552" height="277" alt="image" src="https://github.com/user-attachments/assets/755a9011-7045-417c-995a-2258bb98d979" />
 
#### Step Three: Apply with One Container
 
```bash
terraform apply
```
 
<img width="604" height="272" alt="image" src="https://github.com/user-attachments/assets/7e3d119f-fe8e-43e3-aa6e-d8ff0bf460e6" />
 
> Verify containers are running
 
```bash
docker ps --filter "name=lsavage"
```
 
<img width="945" height="163" alt="image" src="https://github.com/user-attachments/assets/e85b8492-5162-4467-aca1-70fe4ab9153d" />
 
> Test the application
 
```bash
curl http://localhost:8081
```
 
<img width="942" height="66" alt="image" src="https://github.com/user-attachments/assets/be7806e1-998f-4bc3-8017-2218161eec85" />
 
#### Step Four: Scale to 10
 
To scale, change `web_count` in `terraform.tfvars` from `1` to `10` and run terraform apply. Terraform creates 9 additional web containers automatically.
 
```hcl
web_count    = 10
```
 
```bash
terraform plan
terraform apply
```
 
<img width="391" height="496" alt="image" src="https://github.com/user-attachments/assets/60b036eb-06bd-414e-a674-ebb5fddc1467" />
 
> Verify all 10 containers
 
```bash
docker ps --filter "name=lsavage-web"
```
 
<img width="947" height="455" alt="image" src="https://github.com/user-attachments/assets/aef08942-c743-4144-b3bd-1c5822e91125" />
 
##### Test each container:
 
```bash
for port in $(seq 8081 8090); do
  curl -s http://localhost:$port | head -1
done
```
 
<img width="932" height="196" alt="image" src="https://github.com/user-attachments/assets/ded617ec-b8b5-4285-adf0-a55a2b494509" />
 
#### Step Five: Scale Back Down to One
 
Change web count down to 1 again and apply, terraform will destroy all 9 other containers
 
```bash
terraform plan
sudo terraform apply
docker ps --filter "name=lsavage"
```
 
<img width="468" height="494" alt="image" src="https://github.com/user-attachments/assets/bfdd181c-f93c-43d9-9ad1-564b48b2c716" />

<img width="938" height="166" alt="image" src="https://github.com/user-attachments/assets/e9823b4e-25d8-4515-b42f-1caf98d4d01d" />
 
#### Step Six: Tear Down
 
Terraform destroy to tear everything down
 
```bash
sudo terraform destroy
```
 
<img width="443" height="57" alt="image" src="https://github.com/user-attachments/assets/412a314d-8778-4fc2-9756-6e34dc3643f9" />
 
> Verify cleanup
 
```bash
docker ps -a --filter "name=lsavage"
docker network ls --filter "name=lsavage"
docker volume ls --filter "name=lsavage"
```
 
<img width="768" height="156" alt="image" src="https://github.com/user-attachments/assets/fc5ce12e-7902-40ec-8990-01f1611ba20c" />
 
---
 
## GitHub Push
 
#### .gitignore
 
Before committing, create a `.gitignore` in `lamp-stack-terraform/` sensitive files are not pushed:

```
terraform.tfvars
.terraform/
.terraform.lock.hcl
terraform.tfstate
terraform.tfstate.backup
terraform.tfstate.*.backup
crash.log
```
 
<img width="584" height="176" alt="image" src="https://github.com/user-attachments/assets/0354264e-110f-4464-8c5c-ed2ad02915c3" />
 
#### Commit and Push
 
```bash
cd ~/SYS-350
git add lamp-stack-terraform/
git status
git commit -m "Add Terraform config for scalable Docker LAMP stack"
git push
```
 
<img width="687" height="335" alt="image" src="https://github.com/user-attachments/assets/4fc7e9c7-2061-48de-9925-de211dbd374d" />

<img width="636" height="234" alt="image" src="https://github.com/user-attachments/assets/b37cd49b-d281-4014-a3f6-4652b9ded54c" />
 
#### Confirm Tracked Files
 
```bash
git ls-files lamp-stack-terraform/
```
 
<img width="601" height="171" alt="image" src="https://github.com/user-attachments/assets/d1d7fe93-ebc5-4089-a183-09fed35ca9b0" />
 
#### GitHub Repository View
 
<img width="676" height="217" alt="image" src="https://github.com/user-attachments/assets/bd4da5e1-9b07-48c2-9871-f316f9411d28" />

<img width="924" height="197" alt="image" src="https://github.com/user-attachments/assets/c34a6735-df07-49e9-9828-164dc97642a1" />
 
---
 
## Reflection Questions
 
1. What did you like the most about this exercise?

I enjoyed seeing the actual scaling in practice, seeing that and doing it manually makes me wonder how many of the things we use daily are just automated versions of this process for something more than an empty sql database.

2. What did you like the least about this exercise?

I can't think of anything specific, I think maybe the one thing would be the repeating of past exercises for practice, however it was still good to have that. 
---
