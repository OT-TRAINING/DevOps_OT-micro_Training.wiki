# Solution || Day 4

**Directory Structure:**

<div align="left">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/directory-structure.png" width="250"></kbd>
</div>
</br>

[Terraform documentation for AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)

## Step 1 : Create a terraform directory

```bash
mkdir terraform
cd terraform
```

- **output.tf** : In this file we are mentioning the output which act as the return value for the terraform module.

- **provider.tf** : It contains the providers section that is the most important part of terraform code as terraform relies on plugins called "providers" to interact with cloud providers, SaaS providers, and other APIs.

- **vars.tf** : In this file we will mention the parameters that will be used as arguments by multiple resources and modules. Allowing us to customize code without modifying our source code.

- Rest all **.tf** files contain the main infrastructure code that is to setup on cloud resources with the help of resource and module terrform plugins.

## Step 2: Create 2 subnets and 2 private subnets distributed in different availability zone.

**2.1: Create output.tf**

```hcl
output "subnet1_id" {
  value = aws_subnet.subnet1.id
}

output "subnet1_cidr" {
  value = aws_subnet.subnet1.cidr_block
}

output "subnet2_id" {
  value = aws_subnet.subnet2.id
}

output "subnet2_cidr" {
  value = aws_subnet.subnet2.cidr_block
}

output "subnet1_AZ2_id" {
  value = aws_subnet.subnet1-AZ2.id
}

output "subnet1_AZ2_cidr" {
  value = aws_subnet.subnet1-AZ2.cidr_block
}

output "subnet2_AZ2_id" {
  value = aws_subnet.subnet2-AZ2.id
}

output "subnet2_AZ2_cidr" {
  value = aws_subnet.subnet2-AZ2.cidr_block
}


```

**2.2: Create provider.tf**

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

**2.3: Create subnet.tf**

```hcl
#Private subnet in AZ1
resource "aws_subnet" "subnet1" {
  vpc_id                  = var.vpc_id
  cidr_block              = var.subnet1_cidr
  availability_zone       = var.az_zone1
  map_public_ip_on_launch = var.map_public_ip_on_launch
  tags                    = var.subnet_tag
}

#Public subnet in AZ1
resource "aws_subnet" "subnet2" {
  vpc_id                  = var.vpc_id
  cidr_block              = var.subnet2_cidr
  availability_zone       = var.az_zone1
  map_public_ip_on_launch = var.map_ip_on_launch
  tags                    = var.subnet_tag
}

#Private subnet in AZ2
resource "aws_subnet" "subnet1-AZ2" {
  vpc_id                  = var.vpc_id
  cidr_block              = var.subnet1_cidr-AZ2
  availability_zone       = var.az_zone2
  map_public_ip_on_launch = var.map_public_ip_on_launch
  tags                    = var.subnet_tag
}

#Public subnet in AZ2
resource "aws_subnet" "subnet2-AZ2" {
  vpc_id                  = var.vpc_id
  cidr_block              = var.subnet2_cidr-AZ2
  availability_zone       = var.az_zone2
  map_public_ip_on_launch = var.map_ip_on_launch
  tags                    = var.subnet_tag
}
```

**2.4: Append following variables in var.tf**

```hcl
variable "vpc_id" {
  type = string
  description = "VPC id"
  default = "vpc-0425bfa17c766591a"
}
variable "igw_id" {
  type = string
  description = "IGW id"
  default = "igw-0b554584b668048dc"
}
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

**2.5: Execute terrform code**

```bash
terraform init #This command performs initialization steps to prepare the current working directory for use with Terraform. 
```

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day4step2.1.png" width="750"></kbd>
</div>

```bash
terraform fmt #(Optional)The terraform fmt command is used to rewrite Terraform configuration files to a canonical format and style.
```

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day4step2.2.png" width="750"></kbd>
</div>

```bash
terraform validate #(Optional)Validate command validates the configuration files in a directory, referring only to the configuration and not accessing any remote services.
```

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day4step2.3.png" width="750"></kbd>
</div>


```bash
terraform plan #Plan command creates an execution plan
```

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day4step2.4.png" width="750"></kbd>
</div>

```bash
terraform apply #Apply command is used to execute terraform code
```

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day4step2.5.png" width="750"></kbd>
</div>

## Step 3 : Create public route table

[ Note: As we have already created provider.tf, output.tf and vars.tf, we will just use them from now on ]

**3.1: Create routeTablePublic.tf**

```hcl
resource "aws_route_table" "route_table" {
  vpc_id = var.vpc_id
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
  gateway_id             = var.igw_id
}
```

**3.2: Append following variable in var.tf**

```hcl
variable "tags" {
  type        = map(string)
  description = "Tags given to the Route Table"
  default = {
    "Name" = "Route-Table-public"
  }
}
```

**3.3: Execute terrform code**

```bash
terraform plan
terraform apply
```

## Step 4 : Create NAT gateway

**4.1: Create nat.tf**

```hcl
resource "aws_eip" "eip" {
  vpc = true
}

resource "aws_nat_gateway" "ngw" {
  subnet_id     = aws_subnet.subnet2.id
  allocation_id = aws_eip.eip.id
}
```

**4.2: Execute terrform code**

```bash
terraform plan
terraform apply
```

## Step 5 : Create private route table

**5.1: Create routeTablePrivate.tf**

```hcl
resource "aws_route_table" "route_table-pvt" {
  vpc_id = var.vpc_id
  tags   = var.tag-private
}

resource "aws_route_table_association" "rt-association-pvt" {
  route_table_id = aws_route_table.route_table-pvt.id
  subnet_id      = aws_subnet.subnet1.id
}

resource "aws_route_table_association" "rt-Association-pvt1" {
  route_table_id = aws_route_table.route_table-pvt.id
  subnet_id      = aws_subnet.subnet1-AZ2.id
}

resource "aws_route" "route" {
  route_table_id         = aws_route_table.route_table-pvt.id
  destination_cidr_block = "0.0.0.0/0"
  nat_gateway_id         = aws_nat_gateway.ngw.id
}
```

**5.2: Append following variable in var.tf**

```hcl
variable "tag-private" {
  type        = map(string)
  description = "Tags given to the Route Table"
  default = {
    "Name" = "Route-Table-private"
  }
}
```

**5.3: Execute terrform code**

```bash
terraform plan
terraform apply
```

## Step 6 : Create security groups

**6.1: Create security-group.tf**

```hcl
resource "aws_security_group" "alb1-sg" {
  name   = "alb1-sg"
  vpc_id = var.vpc_id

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
  vpc_id = var.vpc_id

  ingress {
    description     = "Opening port 80 for a single ip"
    from_port       = 80
    to_port         = 80
    protocol        = "tcp"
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
  vpc_id = var.vpc_id

  ingress {
    description     = "Opening port 80 for a single ip"
    from_port       = 80
    to_port         = 80
    protocol        = "tcp"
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
  vpc_id = var.vpc_id

  ingress {
    description     = "Opening port 80 for a single ip"
    from_port       = 80
    to_port         = 80
    protocol        = "tcp"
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

**6.2: Append following variable in var.tf**

```hcl
variable "whitelisted-ip" {
  type        = list(string)
  description = "IP address allowed to access ALB at port 80"
  default     = ["0.0.0.0/0"]
}
```

**6.3: Execute terrform code**

```bash
terraform plan
terraform apply
```

## Step 7: Create public application load balancer

**7.1 Create albExternal.tf**

```hcl
resource "aws_lb" "ALB" {
  name               = var.ALB
  internal           = var.external
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb1-sg.id]
  subnets            = [aws_subnet.subnet2.id, aws_subnet.subnet2-AZ2.id]

  enable_deletion_protection = false

  tags = {
    Environment = "External"
  }
}
```

**7.2: Append following variables in var.tf**

```hcl
variable "ALB" {
  type        = string
  description = "Name of external ALB"
  default     = "aws-ALB"
}
variable "external" {
  type        = bool
  description = "Specify whether ALB is internal or not"
  default     = false
}

```

**7.3: Execute terrform code**

```bash
terraform plan
terraform apply
```

## Step 8: Create private application load balancer

**8.1: Create albInternal.tf**

```hcl
resource "aws_lb" "alb" {
  name               = var.alb
  internal           = var.internal
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb2-sg.id]
  subnets            = [aws_subnet.subnet1.id, aws_subnet.subnet1-AZ2.id]

  enable_deletion_protection = false

  tags = {
    Environment = "Internal"
  }
}
```

**8.2: Append following variables in var.tf**

```hcl
variable "alb" {
  type        = string
  description = "Name of the application load balancer"
  default     = "aws-alb"
}
variable "internal" {
  type        = bool
  description = "Specify whether ALB is internal or not"
  default     = true
}
```

**8.3: Execute terrform code**

```bash
terraform plan
terraform apply
```

## Step 9: Create frontend launch template

**9.1 create launchtemplate-FrontEnd.tf**

```hcl
resource "aws_launch_template" "default_launch_template" {
  name = var.launch-template

  image_id               = var.image_id
  instance_type          = var.instance_type
  key_name               = var.key_name
  vpc_security_group_ids = [aws_security_group.asg1-sg.id]
  tags = {
    Name = "EC2_instance_FrontEnd"
  }
}
```

**9.2: Append following variables in var.tf**

```hcl
variable "launch-template" {
  type        = string
  description = "Name of launch template"
  default     = "ec2-template"
}
variable "image_id" {
  type        = string
  description = "Image Id"
  default     = "ami-0d382e80be7ffdae5"
}
variable "instance_type" {
  type        = string
  description = "type of instance"
  default     = "t2.micro"
}
variable "key_name" {
  type        = string
  description = "key name"
  default     = "test"
}
```

**9.3: Execute terrform code**

```bash
terraform plan
terraform apply
```

## Step 10 : Create salary launch template

**10.1: Create launchTemplateSalary.tf**

```hcl
resource "aws_launch_template" "salary_launch_template" {
  name                   = var.salary-launch-template
  image_id               = var.image_id_salary
  instance_type          = var.instance_type_salary
  key_name               = var.key_name_Salary
  vpc_security_group_ids = [aws_security_group.asg2-sg.id]
  tags = {
    Name = "EC2_instance_Salary"
  }
}

```

**10.2: Append following variables in var.tf**

```hcl
variable "salary-launch-template" {
  type        = string
  description = "Name of launch template(salary)"
  default     = "ec2-template-salary"
}
variable "key_name_Salary" {
  type        = string
  description = "key name"
  default     = "test" #This key pair must exist in AWS
}
variable "instance_type_salary" {
  type        = string
  description = "type of instance"
  default     = "t2.micro"
}
variable "image_id_salary" {
  type        = string
  description = "Image Id"
  default     = "ami-0d382e80be7ffdae5"
}
```

**10.3: Execute terrform code**

```bash
terraform plan
terraform apply
```

## Step 11 : Create target group to be associated to pulic and private load balancer.

**11.1: Create alb-targetgroup.tf**

```hcl
resource "aws_lb_target_group" "alb-targetGroup" {
  vpc_id           = var.vpc_id
  port             = 80
  protocol_version = "HTTP1"
  protocol         = "HTTP"
  target_type      = "instance"
  health_check {
    unhealthy_threshold = 2
    healthy_threshold   = 2
    timeout             = 3
    interval            = 30
    path                = "/"
    protocol            = "HTTP"
  }
  tags = {
    Name = "tf_target_group"
  }
}

resource "aws_lb_listener" "listener" {
  load_balancer_arn = aws_lb.ALB.arn
  port              = "80"
  protocol          = "HTTP"
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.alb-targetGroup.arn
  }
}

resource "aws_lb_target_group" "alb-targetGroup-internal" {
  vpc_id           = var.vpc_id
  port             = 80
  protocol_version = "HTTP1"
  protocol         = "HTTP"
  target_type      = "instance"
  health_check {
    unhealthy_threshold = 2
    healthy_threshold   = 2
    timeout             = 3
    interval            = 30
    path                = "/"
    protocol            = "HTTP"
  }
  tags = {
    Name = "tf_target_group-internal"
  }
}

resource "aws_lb_listener" "listener-internal" {
  load_balancer_arn = aws_lb.alb.arn
  port              = "80"
  protocol          = "HTTP"
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.alb-targetGroup-internal.arn
  }
}
```

**11.2: Execute terrform code**

```bash
terraform plan
terraform apply
```

## Step 12: Create frontend auto scaling group

**12.1: Create ASG-Frontend.tf**

```hcl
resource "aws_autoscaling_group" "FrontEnd-ASG" {
  name                      = "terraform-test-frontend"
  max_size                  = 2
  min_size                  = 1
  health_check_grace_period = 60 # default 5 mins
  health_check_type         = "ELB"
  desired_capacity          = 1
  force_delete              = true
  launch_template {
    id      = aws_launch_template.default_launch_template.id
    version = "$Latest"
  }
  vpc_zone_identifier = [aws_subnet.subnet1.id, aws_subnet.subnet1-AZ2.id]

  capacity_rebalance        = false
  default_cooldown          = 120
  target_group_arns         = [aws_lb_target_group.alb-targetGroup.arn]
  termination_policies      = ["default"]
  wait_for_capacity_timeout = 0
}
```

**12.2: Execute terrform code**

```bash
terraform plan
terraform apply
```

## Step 13: Create salary auto scaling group

**13.1 Create ASG-Salary.tf**

```hcl
resource "aws_autoscaling_group" "Backend-ASG-LaunchTem" {
  name                      = "terraform-test-backend"
  max_size                  = 2
  min_size                  = 1
  health_check_grace_period = 60
  health_check_type         = "ELB"
  desired_capacity          = 1
  force_delete              = true
  launch_template {
    id      = aws_launch_template.salary_launch_template.id
    version = "$Latest"
  }
  vpc_zone_identifier = [aws_subnet.subnet1.id, aws_subnet.subnet1-AZ2.id]
  capacity_rebalance        = false
  default_cooldown          = 120
  target_group_arns         = [aws_lb_target_group.alb-targetGroup-internal.arn]
  termination_policies      = ["default"]
  wait_for_capacity_timeout = 0
}
```

**13.2: Execute terrform code**

```bash
terraform plan
terraform apply
```

## Step 14 : Create bastion security group

**14.1: Create bastion-security-group.tf**

```hcl
resource "aws_security_group" "bastion_sg" {
  name   = var.bastion_sg
  vpc_id = var.vpc_id
  ingress {
    description = "Opening port 22 for bastion host"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"] #Allowed for all IP ranges
  }
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
  tags = {
    Name = "bastion_sg"
  }
}
```

**14.2: Append following variable in var.tf**

```hcl
variable "bastion_sg" {
  type = string
  description = "Name of Security Group for bastion host"
  default = "Bastion_Security_Group"
}
```

**14.3: Execute terrform code**

```bash
terraform plan
terraform apply
```

## Step 15 : Create bastion host

**15.1 Create bastionHost.tf**

```hcl
resource "aws_instance" "bastion" {
  ami                         = var.ami
  instance_type               = var.instance_type
  associate_public_ip_address = var.associate_public_ip
  subnet_id                   = aws_subnet.subnet2.id
  key_name                    = var.key_name
  vpc_security_group_ids      = [aws_security_group.bastion_sg.id]
  tags = {
    Name = "Bastion_Host"
  }
}
```

**15.2: Append following variable in var.tf**

```hcl
variable "ami" {
  type        = string
  description = "Bashion AMI"
  default     = "ami-0d382e80be7ffdae5"
}
variable "associate_public_ip" {
  type = bool
  description = "Specifies whether to associate public IP or not"
  default = true
}
```

**15.3: Execute terrform code**

```bash
terraform plan
terraform apply
```

### You can also look at the AWS console for the confirmation of resources on AWS

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day4validate1.png" width="750"></kbd>
</div>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day4validate2.png" width="750"></kbd>
</div>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day4validate3.png" width="750"></kbd>
</div>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day4validate4.png" width="750"></kbd>
</div>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day4validate5.png" width="750"></kbd>
</div>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day4validate6.png" width="750"></kbd>
</div>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day4validate7.png" width="750"></kbd>
</div>


## Step 16 : Clean up(Optional)

16.1: Clean up can be perform with the folowing command

```bash
terraform destroy
```

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day4step18.1.png" width="750"></kbd>
</div>
