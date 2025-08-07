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





=======
# ELEVATE-TASK-DAY-3
>>>>>>> 5f96497ac26ba2040b6cadd17b6424ee9001a814
