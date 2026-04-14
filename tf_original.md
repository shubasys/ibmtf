# Getting Started with Terraform

## Introduction

Terraform is the most popular language for defining and provisioning infrastructure as code (IaC). It lets you describe your infrastructure in human-readable configuration files and manage its full lifecycle (create, update, and teardown) in a consistent, repeatable way.

### Learning objectives

By the end of this tutorial, you will be able to:

* Install and configure Terraform on your local machine
* Write a basic Terraform configuration to provision a Docker container
* Use the Terraform commands: `init`, `apply`, and `destroy`

## Prerequisites

To follow this tutorial you will need:

* The Terraform CLI (1.2.0+) installed.
* **Docker** installed — Docker Desktop is recommended for Windows and macOS users. Linux users can install the Docker Engine directly.
  Download from [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)
  
## Installation

To install Terraform, visit [Terraform.io](https://www.terraform.io/downloads.html) and download the binary for your platform.

With Terraform installed, let's dive in and create some infrastructure.

## Create your configuration

Create a new directory on your local machine and place your Terraform configuration in it.

```shell
$ mkdir terraform-demo
$ cd terraform-demo
```

Next, create a file for your Terraform configuration.

```shell
$ touch main.tf
```

Paste the following lines into the file.

```hcl
terraform {
  required_providers {
    docker = {
      source = "kreuzwerker/docker"
    }
  }
}
provider "docker" {
    host = "unix:///var/run/docker.sock"
    # On Windows, use: "npipe:////./pipe/docker_engine"
}
resource "docker_container" "nginx" {
  # do not use the lates (deprecated) attribute 
  # image = docker_image.nginx.latest
  image = docker_image.nginx.image_id
  name  = "training"
  ports {
    internal = 80
    external = 80
  }
}
resource "docker_image" "nginx" {
  name = "nginx:latest"
}
```

## Initialize Terraform

Initialize Terraform with the `init` command. This installs the Docker provider.

```shell
$ terraform init
```
<!-- 
The output is similar to:
PS C:\Users\shuba\Desktop\resume\terraform-demo> .\terraform init
Initializing the backend...
Initializing provider plugins...

Terraform has been successfully initialized!

You may now begin working with Terraform. Try running "terraform plan" to see
any changes that are required for your infrastructure. All Terraform commands
should now work.

If you ever set or change modules or backend configuration for Terraform,
rerun this command to reinitialize your working directory. If you forget, other
commands will detect it and remind you to do so if necessary.
-->

## Apply your configuration

Check for errors. If initialization succeeds, provision the resource with the `apply` command.

```shell
$ terraform apply
```

This command takes a few minutes to run and displays a message confirming that the resource was created.

<!-- The output is similar to:
PS C:\Users\shuba\Desktop\resume\terraform-demo> .\terraform apply

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the
following symbols:
  + create

Terraform will perform the following actions:

  # docker_container.nginx will be created
  + resource "docker_container" "nginx" {
      + attach                                      = false
      + bridge                                      = (known after apply)
      + command                                     = (known after apply)
      + container_logs                              = (known after apply)
      + container_read_refresh_timeout_milliseconds = 15000
      + entrypoint                                  = (known after apply)
      + env                                         = (known after apply)
      + exit_code                                   = (known after apply)
      + hostname                                    = (known after apply)
      + id                                          = (known after apply)
      + image                                       = (known after apply)
      + init                                        = (known after apply)
      + ipc_mode                                    = (known after apply)
      + log_driver                                  = (known after apply)
      + logs                                        = false
      + memory_reservation                          = 0
      + must_run                                    = true
      + name                                        = "training"
      + network_data                                = (known after apply)
      + network_mode                                = "bridge"
      + platform                                    = (known after apply)
      + read_only                                   = false
      + remove_volumes                              = true
      + restart                                     = "no"
      + rm                                          = false
      + runtime                                     = (known after apply)
      + security_opts                               = (known after apply)
      + shm_size                                    = (known after apply)
      + start                                       = true
      + stdin_open                                  = false
      + stop_signal                                 = (known after apply)
      + stop_timeout                                = (known after apply)
      + tty                                         = false
      + wait                                        = false
      + wait_timeout                                = 60

      + healthcheck (known after apply)

      + labels (known after apply)

      + ports {
          + external = 80
          + internal = 80
          + ip       = "0.0.0.0"
          + protocol = "tcp"
        }
    }

  # docker_image.nginx will be created
  + resource "docker_image" "nginx" {
      + id          = (known after apply)
      + image_id    = (known after apply)
      + name        = "nginx:latest"
      + repo_digest = (known after apply)
    }

Plan: 2 to add, 0 to change, 0 to destroy.

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.


  Enter a value: yes

docker_image.nginx: Creating...
docker_image.nginx: Creation complete after 9s [id=sha256:7f0adca1fc6c29c8dc49a2e90037a10ba20dc266baaed0988e9fb4d0d8b85ba0nginx:latest]
docker_container.nginx: Creating...
docker_container.nginx: Creation complete after 1s [id=291914768ba55d5aa580742ea34fb19e094f59696c874d882f399904f7fb8773]

Apply complete! Resources: 2 added, 0 changed, 0 destroyed.
-->

## Destroy your infrastructure

Finally, destroy the infrastructure.

```shell
$ terraform destroy
```
At the bottom of the output, confirm the prompt by typing `yes` and hitting ENTER. Terraform destroys all resources it provisioned.

<!-- The output is similar to:
PS C:\Users\shuba\Desktop\resume\terraform-demo> .\terraform destroy
docker_image.nginx: Refreshing state... [id=sha256:7f0adca1fc6c29c8dc49a2e90037a10ba20dc266baaed0988e9fb4d0d8b85ba0nginx:latest]
docker_container.nginx: Refreshing state... [id=291914768ba55d5aa580742ea34fb19e094f59696c874d882f399904f7fb8773]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the
following symbols:
  - destroy

Terraform will perform the following actions:

  # docker_container.nginx will be destroyed
  - resource "docker_container" "nginx" {
      - attach                                      = false -> null
      - command                                     = [
          - "nginx",
          - "-g",
          - "daemon off;",
        ] -> null
      - container_read_refresh_timeout_milliseconds = 15000 -> null
      - cpu_shares                                  = 0 -> null
      - dns                                         = [] -> null
      - dns_opts                                    = [] -> null
      - dns_search                                  = [] -> null
      - entrypoint                                  = [
          - "/docker-entrypoint.sh",
        ] -> null
      - env                                         = [] -> null
      - group_add                                   = [] -> null
      - hostname                                    = "291914768ba5" -> null
      - id                                          = "291914768ba55d5aa580742ea34fb19e094f59696c874d882f399904f7fb8773" -> null
      - image                                       = "sha256:7f0adca1fc6c29c8dc49a2e90037a10ba20dc266baaed0988e9fb4d0d8b85ba0" -> null
      - init                                        = false -> null
      - ipc_mode                                    = "private" -> null
      - log_driver                                  = "json-file" -> null
      - log_opts                                    = {} -> null
      - logs                                        = false -> null
      - max_retry_count                             = 0 -> null
      - memory                                      = 0 -> null
      - memory_reservation                          = 0 -> null
      - memory_swap                                 = 0 -> null
      - must_run                                    = true -> null
      - name                                        = "training" -> null
      - network_data                                = [
          - {
              - gateway                   = "172.17.0.1"
              - global_ipv6_prefix_length = 0
              - ip_address                = "172.17.0.2"
              - ip_prefix_length          = 16
              - mac_address               = "a6:8d:3e:58:3d:14"
              - network_name              = "bridge"
                # (2 unchanged attributes hidden)
            },
        ] -> null
      - network_mode                                = "bridge" -> null
      - platform                                    = "linux" -> null
      - privileged                                  = false -> null
      - publish_all_ports                           = false -> null
      - read_only                                   = false -> null
      - remove_volumes                              = true -> null
      - restart                                     = "no" -> null
      - rm                                          = false -> null
      - runtime                                     = "runc" -> null
      - security_opts                               = [] -> null
      - shm_size                                    = 64 -> null
      - start                                       = true -> null
      - stdin_open                                  = false -> null
      - stop_signal                                 = "SIGQUIT" -> null
      - stop_timeout                                = 1 -> null
      - storage_opts                                = {} -> null
      - sysctls                                     = {} -> null
      - tmpfs                                       = {} -> null
      - tty                                         = false -> null
      - wait                                        = false -> null
      - wait_timeout                                = 60 -> null
        # (7 unchanged attributes hidden)

      - ports {
          - external = 80 -> null
          - internal = 80 -> null
          - ip       = "0.0.0.0" -> null
          - protocol = "tcp" -> null
        }
    }

  # docker_image.nginx will be destroyed
  - resource "docker_image" "nginx" {
      - id          = "sha256:7f0adca1fc6c29c8dc49a2e90037a10ba20dc266baaed0988e9fb4d0d8b85ba0nginx:latest" -> null
      - image_id    = "sha256:7f0adca1fc6c29c8dc49a2e90037a10ba20dc266baaed0988e9fb4d0d8b85ba0" -> null
      - name        = "nginx:latest" -> null
      - repo_digest = "nginx@sha256:7f0adca1fc6c29c8dc49a2e90037a10ba20dc266baaed0988e9fb4d0d8b85ba0" -> null
    }

Plan: 0 to add, 0 to change, 2 to destroy.

Do you really want to destroy all resources?
  Terraform will destroy all your managed infrastructure, as shown above.
  There is no undo. Only 'yes' will be accepted to confirm.

  Enter a value: yes

docker_container.nginx: Destroying... [id=291914768ba55d5aa580742ea34fb19e094f59696c874d882f399904f7fb8773]
docker_container.nginx: Destruction complete after 1s
docker_image.nginx: Destroying... [id=sha256:7f0adca1fc6c29c8dc49a2e90037a10ba20dc266baaed0988e9fb4d0d8b85ba0nginx:latest]
docker_image.nginx: Destruction complete after 0s

Destroy complete! Resources: 2 destroyed.
-->

## Next steps

Now that you have successfully provisioned and destroyed your first infrastructure with Terraform, see [Terraform Tutorials](https://developer.hashicorp.com/terraform/tutorials) to learn more.


You can use Terraform to create and manage infrastructure with a cloud provider. Get started with one of the following providers:

- [Amazon Web Services (AWS)](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/aws-create)
- [Microsoft Azure](https://developer.hashicorp.com/terraform/tutorials/azure-get-started/azure-build)
- [Google Cloud Platform (GCP)](https://developer.hashicorp.com/terraform/tutorials/gcp-get-started/google-cloud-platform-build)
- [Oracle Cloud Infrastructure (OCI)](https://developer.hashicorp.com/terraform/tutorials/oci-get-started/oci-build)
