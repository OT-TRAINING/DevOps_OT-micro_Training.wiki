# Solution || Day 3

Directory Structure:

```bash
user@opstree:~/opstree/terraform$ tree
.
├── albExternal.tf
├── albInternal.tf
├── alb-targetgroup.tf
├── ASG-Backend.tf
├── ASG-Frontend.tf
├── bashionHost.tf
├── bashion-security-group.tf
├── IGW.tf
├── launchtemplate-FrontEnd.tf
├── launchTemplateSalary.tf
├── nat.tf
├── output.tf
├── provider.tf
├── routeTablePrivate.tf
├── routeTablePublic.tf
├── security-group.tf
├── subnet.tf
├── vars.tf
└── vpc.tf

```

Step 1 : Create a terraform directory

```bash
mkdir terraform
cd terraform
```

- output.tf : In this file we are mentioning the output which act as the return value for the terraform module.

- provider.tf : It contains the providers section that is the most important part of terraform code as terraform relies on plugins called "providers" to interact with cloud providers, SaaS providers, and other APIs.

- vars.tf : In this file we will mention the parameters that will be used as arguments by multiple resources and modules. Allowing us to customize code without modifying our source code.

- Rest all the files contain the main infrastructure code that is to setup on cloud resources with the help of resource and module terrform plugins.

Step 2 : Create VPC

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

Step 3 : Create IGW

[ Note: As we have already created provider.tf, output.tf and vars.tf, we will just use them from now on ]

3.1: Create IGW.tf

```hcl
resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.VPC.id
}
```

3.2: Execute terrform code

```bash
terraform init
terraform plan
terraform apply
```

Step 4: Create subnets

4.1: Create subnet.tf

```hcl
#Private subnet in AZ1
resource "aws_subnet" "subnet1" {
  vpc_id                  = aws_vpc.VPC.id
  cidr_block              = var.subnet1_cidr
  availability_zone       = var.az_zone1
  map_public_ip_on_launch = var.map_public_ip_on_launch
  tags                    = var.subnet_tag
}

#Public subnet in AZ1
resource "aws_subnet" "subnet2" {
  vpc_id                  = aws_vpc.VPC.id
  cidr_block              = var.subnet2_cidr
  availability_zone       = var.az_zone1
  map_public_ip_on_launch = var.map_ip_on_launch
  tags                    = var.subnet_tag
}

#Private subnet in AZ2
resource "aws_subnet" "subnet1-AZ2" {
  vpc_id                  = aws_vpc.VPC.id
  cidr_block              = var.subnet1_cidr-AZ2
  availability_zone       = var.az_zone2
  map_public_ip_on_launch = var.map_public_ip_on_launch
  tags                    = var.subnet_tag
}

#Public subnet in AZ2
resource "aws_subnet" "subnet2-AZ2" {
  vpc_id                  = aws_vpc.VPC.id
  cidr_block              = var.subnet2_cidr-AZ2
  availability_zone       = var.az_zone2
  map_public_ip_on_launch = var.map_ip_on_launch
  tags                    = var.subnet_tag
}
```

4.2: Append following variables in var.tf

```hcl
variable "subnet1_cidr" {
  type        = string
  description = "The CIDR block for the subnet"
  default     = "10.0.1.0/24"
}
variable "subnet2_cidr" {
  type        = string
  description = "The CIDR block for the subnet"
  default     = "10.0.2.0/24"
}
variable "subnet1_cidr-AZ2" {
  type        = string
  description = "The CIDR block for the subnet"
  default     = "10.0.3.0/24"
}
variable "subnet2_cidr-AZ2" {
  type        = string
  description = "The CIDR block for the subnet"
  default     = "10.0.4.0/24"
}
variable "az_zone1" {
  type        = string
  description = "The availability zone for the subnet"
  default     = "us-west-1a"
}
variable "az_zone2" {
  type        = string
  description = "The availability zone for the subnet"
  default     = "us-west-1b"
}
variable "map_public_ip_on_launch" {
  type        = bool
  description = "It indicates that instances launched into the subnet should be assigned a public IP address. Setting it to 'true' will create public subnet"
  default     = false
}
variable "map_ip_on_launch" {
  type        = bool
  description = "It indicates that instances launched into the subnet should be assigned a public IP address. Setting it to 'true' will create public subnet"
  default     = true
}
variable "subnet_tag" {
  type        = map(string)
  description = "A map of tags to assign to the resource"
  default = {
    "Name" = "subnet"
  }
}
```

4.3: Execute terrform code

```bash
terraform init
terraform plan
terraform apply
```

Step 5 : Create public route table

5.1: Create routeTablePublic.tf

```hcl
resource "aws_route_table" "route_table" {
  vpc_id = aws_vpc.VPC.id
  tags   = var.tags
}

resource "aws_route_table_association" "rt-association" {
  route_table_id = aws_route_table.route_table.id
  subnet_id      = aws_subnet.subnet2-AZ2.id
}

resource "aws_route_table_association" "rt-Association" {
  route_table_id = aws_route_table.route_table.id
  subnet_id      = aws_subnet.subnet2.id
}

resource "aws_route" "routing-igw" {
  route_table_id         = aws_route_table.route_table.id
  destination_cidr_block = "0.0.0.0/0"
  gateway_id             = aws_internet_gateway.igw.id
}
```

5.2: Append following variable in var.tf

```hcl
variable "tags" {
  type        = map(string)
  description = "Tags given to the Route Table"
  default = {
    "Name" = "Route-Table-public"
  }
}
```

5.3: Execute terrform code

```bash
terraform init
terraform plan
terraform apply
```

Step 6 : Create NAT gateway

6.1: Create nat.tf

```hcl
resource "aws_eip" "eip" {
  vpc = true
}

resource "aws_nat_gateway" "ngw" {
  subnet_id     = aws_subnet.subnet2.id
  allocation_id = aws_eip.eip.id
}
```

6.2: Execute terrform code

```bash
terraform init
terraform plan
terraform apply
```

Step 7 : Create Private Route Table

7.1: Create routeTablePrivate.tf

```hcl
resource "aws_route_table" "route_table-pvt" {
  vpc_id = aws_vpc.VPC.id
  tags   = var.tag-private
}

resource "aws_route_table_association" "rt-association-pvt" {
  route_table_id = aws_route_table.route_table-pvt.id
  subnet_id      = aws_subnet.subnet1.id
}

resource "aws_route_table_association" "rt-Association-pvt1" {
  route_table_id = aws_route_table.route_table.id
  subnet_id      = aws_subnet.subnet1-AZ2.id
}

resource "aws_route" "route" {
  route_table_id         = aws_route_table.route_table-pvt.id
  destination_cidr_block = "0.0.0.0/0"
  nat_gateway_id         = aws_nat_gateway.ngw.id
}
```

7.2: Append following variable in var.tf

```hcl
variable "tag-private" {
  type        = map(string)
  description = "Tags given to the Route Table"
  default = {
    "Name" = "Route-Table-private"
  }
}
```

7.3: Execute terrform code

```bash
terraform init
terraform plan
terraform apply
```

Step 8 : Create Security Groups

8.1: Create security-group.tf

```hcl
resource "aws_security_group" "alb1-sg" {
  name   = "alb1-sg"
  vpc_id = aws_vpc.VPC.id

  ingress {
    description = "Opening port 80 for a single ip"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = var.whitelisted-ip
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "alb1-sg"
  }
}

resource "aws_security_group" "asg1-sg" {
  name   = "asg1-sg"
  vpc_id = aws_vpc.VPC.id

  ingress {
    description = "Opening port 80 for a single ip"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    security_groups = [aws_security_group.alb1-sg.id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "asg1-sg"
  }
}


resource "aws_security_group" "alb2-sg" {
  name   = "alb2-sg"
  vpc_id = aws_vpc.VPC.id

  ingress {
    description = "Opening port 80 for a single ip"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    security_groups = [aws_security_group.asg1-sg.id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "alb2-sg"
  }
}


resource "aws_security_group" "asg2-sg" {
  name   = "asg2-sg"
  vpc_id = aws_vpc.VPC.id

  ingress {
    description = "Opening port 80 for a single ip"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    security_groups = [aws_security_group.alb2-sg.id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "asg2-sg"
  }
}
```

8.2: Append following variables in var.tf

```hcl
variable "whitelisted-ip" {
  type        = list(string)
  description = "IP address allowed to access ALB at port 80"
  default     = ["0.0.0.0/0"]
}
```

8.3: Execute terrform code

```bash
terraform init
terraform plan
terraform apply
```
