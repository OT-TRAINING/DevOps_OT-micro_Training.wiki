# Solution || Day 3

Directory Structure:

```bash
user@opstree:~/opstree/terraform$ tree
.
├── albExternal.tf
├── albInternal.tf
├── ASG-Backend.tf
├── ASG-Frontend.tf
├── IGW.tf
├── instanceprofile.tf
├── launchtemplate-FrontEnd.tf
├── launchTemplateSalary.tf
├── launchtemplate.tf
├── nat.tf
├── output.tf
├── providers.tf
├── provider.tf
├── routeTablePrivate.tf
├── routeTablePublic.tf
├── security-group.tf
├── subnet.tf
├── vars.tf
└── vpc.tf

0 directories, 19 files


0 directories, 5 filesprovider.tf
```

Step 1 : Setup directory accorgind to the above mentioned directory structure.

```bash
mkdir terraform
touch terraform/backend.tf terraform/main.tf terraform/output.tf terraform/provider.tf terraform/vars.tf
```

- output.tf : In this file we are mentioning the output which act as the return value for the terraform module.

- provider.tf : It contains the providers section that is the most important part of terraform code as terraform relies on plugins called "providers" to interact with cloud providers, SaaS providers, and other APIs.

- vars.tf : In this file we will mention the parameters that will be used as arguments by multiple resources and modules. Allowing us to customize code without modifying our source code.

- Rest all the files contain the main infrastructure code that is to setup on cloud resources with the help of resource and module terrform plugins.

Step 2: Create VPC

2.1: Create output.tf

```hcl
output "vpc_id" {
  value = aws_vpc.VPC.id
}

output "vpc_cidr" {
  value = aws_vpc.VPC.cidr_block
}

output "launch_template_id" {
  value = aws_launch_template.default_launch_template.id
}
```

2.2: Create provider.tf

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "3.50.0"
    }
  }
}

provider "aws" {
  region     = "us-west-1"
  access_key = "*******************"
  secret_key = "*******************"
}
```

2.3: Create vpc.tf

```hcl
resource "aws_vpc" "VPC" {
  cidr_block           = var.cidr
  instance_tenancy     = var.instance_tenancy
  enable_dns_support   = var.dns_support
  enable_dns_hostnames = var.dns_hostnames
  tags                 = var.tag
}
```

2.4: Create vars.tf

```hcl
variable "cidr" {
  type        = string
  description = "The CIDR block for the VPC"
  default     = "10.0.0.0/16"
}
variable "instance_tenancy" {
  type        = string
  description = "A tenancy option for instances launched into the VPC"
  default     = "default"
}
variable "tag" {
  type        = map(string)
  description = "A map of tags to assign to the resource"
  default = {
    "Name" = "VPC"
  }
}
variable "dns_support" {
  type        = bool
  description = "A boolean flag to enable/disable DNS support in the VPC"
  default     = true
}
variable "dns_hostnames" {
  type        = bool
  description = "A boolean flag to enable/disable DNS hostnames in the VPC"
  default     = false
}
```

2.5: Execute terrform code

```bash
terraform init #This command performs initialization steps to prepare the current working directory for use with Terraform. 
terraform fmt #(Optional)The terraform fmt command is used to rewrite Terraform configuration files to a canonical format and style.
terraform validate #(Optional)Validate command validates the configuration files in a directory, referring only to the configuration and not accessing any remote services.
terraform plan #Plan command creates an execution plan
terraform apply #Apply command is used to execute terraform code
```
