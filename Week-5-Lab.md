# Module 4: Docker with Terraform
 
> Within this module, we will take a working LAMP stack built with Docker Compose and make it into Terraform. Then, we will scale from one container to ten by changing a variable! Docker Compose is faster for simple local development. Terraform is better when you need reproducible infrastructure, version control, state tracking, and the ability to scale with precision. In a shared classroom environment, Terraform's `student_name` prefix and port allocation prevent the collisions that Compose cannot.
 
---
 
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
 
A LAMP stack (Linux, Apache, MySQL, PHP) is the classic web application stack. Docker Compose lets you define all three services in a single YAML file. The file below defines both services (`db` and `web`), a named volume (`db_data`), a bridge network (`lamp-network`), and mounts `init.sql` into MySQL's init directory. This is the configuration that will be converted to Terraform in this module:
 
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
 
Before creating my Terraform files, I first ran the LAMP stack with Docker Compose:
 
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
> destroys when done!
 
---
 
## From Docker Compose to Terraform
 
### Creating the Terraform Project
 
Now that I have a working version of the LAMP stack via Docker Compose, I am going to translate it to Terraform! I created a new project directory, `lamp-stack-terraform/`, and copied over the `db/` and `php/` folders from the LAMP stack zip, leaving out the `docker-compose.yml` file.
 
<!-- NEW SCREENSHOT (optional): ls -R of the new directory showing db/ and php/, no docker-compose.yml -->
 
#### The Docker Terraform Provider
 
The `kreuzwerker/docker` provider manages Docker resources through the Docker API. It supports containers, images, networks, volumes, and registries. When I write HCL to declare my Docker infrastructure, Terraform will create it!
 
I am starting with my `main.tf` file and the provider block:
 
<!-- EXISTING SCREENSHOT: main.tf provider block -->
 
#### Adding Resources to main.tf
 
Now, I am going to add the necessary resources below the provider block. Every resource name uses the `var.student_name` prefix. Below is each Docker Compose snippet, followed by my Terraform implementation:
 
###### Adding the Network
 
```yaml
networks:
  lamp-network:
```
 
<!-- EXISTING SCREENSHOT: docker_network resource -->
 
###### Adding the Volume
 
```yaml
volumes:
  db_data:
```
 
<!-- EXISTING SCREENSHOT: docker_volume resource -->
 
###### Adding the MySQL Image
 
```yaml
db:
  image: mysql:8.0
```
 
<!-- EXISTING SCREENSHOT: docker_image mysql resource -->
 
###### Adding the MySQL Container
 
```yaml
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
```
 
<!-- EXISTING SCREENSHOT: docker_container db resource -->
 
###### Adding the PHP Image (build)
 
```yaml
web:
  build:
    context: ./php
    dockerfile: Dockerfile
```
 
<!-- EXISTING SCREENSHOT: docker_image web resource with build block -->
 
###### Adding the Web Container
 
The web container maps ports, mounts the source code, and connects to the db through environment variables:
 
<!-- EXISTING SCREENSHOT: docker_container web resource -->
 
---
 
## Variables and Student Isolation
 
Terraform reads all `.tf` files in the current directory and merges them into one configuration. Splitting variables into `variables.tf` keeps the main resource definitions clean. Two students share each server, so every resource name and port uses my `student_name` prefix to avoid collisions with my lab partner.
 
Now, I am going to create a new file, `variables.tf`. This defines every variable my configuration references:
 
```hcl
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
 
#### Validation Check
 
To confirm the `student_name` regex works, I ran a plan with an invalid name:
 
```bash
terraform plan -var="student_name=Bad_Name1"
```
 
<!-- NEW SCREENSHOT: validation error "Student name must be 2-10 lowercase letters." -->
 
#### Create terraform.tfvars
 
Next, I created `terraform.tfvars` with my personal settings. Terraform loads it automatically. It does not get committed to Git because it holds student-specific settings.
 
```hcl
# terraform.tfvars - lsavage
student_name = "lsavage"
web_port     = 8081
web_count    = 1
```
 
---
 
## Scaling to 10 Containers
 
#### Why Scale with Terraform?
 
Docker Compose can scale with `docker compose up --scale web=10`, but all instances share the same name and port, which causes conflicts. Terraform gives you individual control over each container: unique names, unique ports, and independent lifecycle management.
 
#### Count Parameter
 
The `count` parameter in Terraform creates multiple instances of a resource, each getting a unique index from `0` to `count - 1`. The `web_count` variable controls how many web containers are created, and both the container name and host port scale with `count.index`.
 
The HCL below shows the changes made to `main.tf` for scaling support:
 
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
 
With `web_count = 10`, this produces:
 
| count.index | Container Name | Host Port |
|---|---|---|
| 0 | lsavage-web-0 | 8081 |
| 1 | lsavage-web-1 | 8082 |
| ... | ... | ... |
| 9 | lsavage-web-9 | 8090 |
 
#### Create outputs.tf
 
The last file I need is `outputs.tf`. This file lets Terraform tell me all the URLs and container names after deployment:
 
<!-- EXISTING SCREENSHOT: outputs.tf -->
 
#### Format and Validate
 
```bash
terraform fmt
terraform validate
```
 
<!-- NEW SCREENSHOT: terraform validate "Success! The configuration is valid." -->
 
---
 
## Deploy and Verify
 
Now, it's time to test it all! My final directory looks like this:
 
<!-- EXISTING SCREENSHOT: final directory listing -->
 
#### Step One: Initialize
 
From the project directory, I initialized via `terraform init`:
 
<!-- EXISTING SCREENSHOT: terraform init -->
 
#### Step Two: Plan with One Container
 
```bash
terraform plan
```
 
<!-- EXISTING SCREENSHOT: terraform plan (1 web container) -->
 
#### Step Three: Apply with One Container
 
```bash
sudo terraform apply
```
 
<!-- EXISTING SCREENSHOT: terraform apply -->
 
> Verify containers are running
 
```bash
docker ps --filter "name=lsavage"
```
 
<!-- EXISTING SCREENSHOT: docker ps showing lsavage-db and lsavage-web-0 -->
 
> Test the application
 
```bash
curl http://localhost:8081
```
 
<!-- EXISTING SCREENSHOT: curl "Connected to MySQL successfully!" -->
 
#### Step Four: Scale to 10
 
To scale, I changed `web_count` in `terraform.tfvars` from `1` to `10` and re-applied. Terraform created 9 additional web containers automatically!
 
```hcl
web_count    = 10
```
 
```bash
terraform plan
sudo terraform apply
```
 
<!-- EXISTING SCREENSHOT: scale to 10 apply -->
<!-- NEW SCREENSHOT: plan showing 9 to add (optional if the apply screenshot shows it) -->
 
> Verify all 10 containers
 
```bash
docker ps --filter "name=lsavage-web"
```
 
<!-- NEW SCREENSHOT: docker ps showing lsavage-web-0 through lsavage-web-9 -->
 
> Test each container
 
```bash
for port in $(seq 8081 8090); do
  curl -s http://localhost:$port | head -1
done
```
 
<!-- NEW SCREENSHOT: curl loop, "Connected to MySQL" from all 10 ports -->
 
#### Step Five: Scale Back Down to One
 
I changed `web_count` back to `1` in `terraform.tfvars`. On the next apply, Terraform destroyed the 9 extra containers:
 
```bash
terraform plan
sudo terraform apply
docker ps --filter "name=lsavage"
```
 
<!-- NEW SCREENSHOT: plan/apply showing 9 containers destroyed -->
<!-- NEW SCREENSHOT: docker ps back to db and web-0 -->
 
#### Step Six: Tear Down
 
Now that I am done, it's time to tear down! `terraform destroy` removes all containers, the network, the volume, and the images:
 
```bash
sudo terraform destroy
```
 
<!-- NEW SCREENSHOT: destroy complete -->
 
> Verify cleanup
 
```bash
docker ps -a --filter "name=lsavage"
docker network ls --filter "name=lsavage"
docker volume ls --filter "name=lsavage"
```
 
<!-- NEW SCREENSHOT: empty output for all three -->
 
---
 
## GitHub Push
 
#### .gitignore
 
Before committing, I created a `.gitignore` in `lamp-stack-terraform/` so that my personal settings, state files, and provider downloads are never pushed:
 
```
terraform.tfvars
.terraform/
.terraform.lock.hcl
terraform.tfstate
terraform.tfstate.backup
terraform.tfstate.*.backup
crash.log
```
 
<!-- NEW SCREENSHOT: cat .gitignore -->
 
#### Commit and Push
 
```bash
cd ~/SYS-350
git add lamp-stack-terraform/
git status
git commit -m "Add Terraform config for scalable Docker LAMP stack"
git push
```
 
<!-- NEW SCREENSHOT: git status (no tfvars, .terraform/, or state files staged) + commit -->
<!-- NEW SCREENSHOT: git push -->
 
#### Confirm Tracked Files
 
```bash
git ls-files lamp-stack-terraform/
```
 
<!-- NEW SCREENSHOT: git ls-files showing main.tf, variables.tf, outputs.tf, .gitignore, db/, php/ -->
 
#### GitHub Repository View
 
<!-- NEW SCREENSHOT: GitHub view of lamp-stack-terraform/ folder -->
<!-- NEW SCREENSHOT: commit showing the commit message -->
 
---
 
## Reflection Questions
 
1. What did you like the most about this exercise?
2. What did you like the least about this exercise?
---
