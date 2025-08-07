<<<<<<< HEAD
#Infrastructure as code with Terraform

#Objective
Provision a local Docker container running **Nginx** using Terraform.

#Tools Used
Terraform
Docker
Operating system used : Ubuntu

#Prerequisites

- Docker installed and running in ubuntu 
- Terraform installed 

#Main.tf to configure nginx
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0.2"
    }
  }
}

provider "docker" {
  host = "unix:///var/run/docker.sock"
}

resource "docker_image" "nginx" {
  name         = "nginx:latest"
  keep_locally = false
}

resource "docker_container" "nginx" {
  name  = "nginx-server"
  image = docker_image.nginx.image_id
  ports {
    internal = 80
    external = 8080
  }
}

#commands used
terraform init
terraform plan 
terraform apply

verify that docker is installed and running

#Then checked the docker image using below command
docker ps

#Destroy infrastructure
terraform destroy

Output :

Docker container named nginx-server is created
Port 8080 on host maps to port 80 in container

Accessible at: http://localhost:8080

attached screenshots

<img width="1366" height="768" alt="docker-list" src="https://github.com/user-attachments/assets/628e42dd-af97-4425-8800-b514b67ad559" />


<img width="1366" height="768" alt="terraform-init -apply" src="https://github.com/user-attachments/assets/4cbdf11e-0bef-4f85-97de-29f3a88aebe0" />

<img width="1366" height="768" alt="terraform-state-list" src="https://github.com/user-attachments/assets/ec44155e-3fb5-42c0-8a90-fcdb99665d46" />


<img width="1366" height="768" alt="terraform-destroy" src="https://github.com/user-attachments/assets/9d84e054-7b0b-43a4-b311-be76a3024f46" />

<img width="1362" height="684" alt="Screenshot (45)" src="https://github.com/user-attachments/assets/41a6e816-7300-4225-8a16-24f2a8938c2d" />


=======
# ELEVATE-TASK-DAY-3
>>>>>>> 5f96497ac26ba2040b6cadd17b6424ee9001a814
