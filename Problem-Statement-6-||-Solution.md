# Solution || Day 6

As we have already made modules to setup network architecture and ec2 instance. We will be using the ec2 module to setup salary instance.

## Step 1: Setup salary instance using terraform

1.1: Create terraform directory

```bash
mkdir terraform
cd terraform
touch ec2-instance/main.tf ec2-instance/vars.tf main.tf provider.tf backend.tf vars.tf
```

1.2: Create main.tf

```hcl
module "aws-module-instance" {
  source              = "./modules/ec2-instance"
  ami                 = var.ami
  instance_type       = var.instance_type
  associate_public_ip = true
  key_name            = var.key_name
  ec2_sg              = var.ec2_sg
  vpc-id              = var.vpc_id
  instance_profile    = var.instance_profile
  subnet2id           = var.subnet-id
}
```

1.3: Create vars.tf

```hcl
variable "ami" {
  type        = string
  description = "ec2 AMI"
  default     = "ami-0233c2d874b811deb"
}
variable "ec2_sg" {
  type        = string
  description = "Name of Security Group for ec2 host"
  default     = "EC2_Security_Group"
}
variable "instance_type" {
  type        = string
  description = "Name of instance type for ec2 host"
  default     = "t2.micro"
}
variable "key_name" {
  type        = string
  description = "Name of key name for ec2 host"
  default     = "test"
}
variable "vpc_id" {
  type        = string
  description = "Name of vpc id for security group"
  default     = "vpc-0425bfa17c766591a"
}
variable "instance_profile" {
  type        = string
  description = "Name of instance profile for ec2 host"
  default     = "OT-cloudwatch-xray-custom-policy"
}
variable "subnet_id" {
  type        = string
  description = "Name of subnet id for security group"
  default     = "subnet-0d9761020990e683e"
}
```

1.4: Create provider.tf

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
  region  = "us-east-2"
  profile = "default"
}
```

1.5: Create backend.tf

```hcl
terraform {
  backend "s3" {
    bucket       = "glcloud-terraform-state-bucket"
    key          = "modules/terraform.tfstate"
    region       = "us-east-1"
  }
}

```

1.6: Create ec2-instance/main.tf

```hcl
resource "aws_instance" "instance" {
  ami                         = var.ami
  instance_type               = var.instance_type
  associate_public_ip_address = var.associate_public_ip
  subnet_id                   = var.subnet2id
  iam_instance_profile        = var.instance_profile
  key_name                    = var.key_name
  vpc_security_group_ids      = [aws_security_group.ec2_sg.id]
  tags = {
    Name = "ec2_Host"
  }
}

#security group
resource "aws_security_group" "ec2_sg" {
  name   = var.ec2_sg
  vpc_id = var.vpc-id
  ingress {
    description = "Opening port 22 for host"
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
    Name = "ec2_sg"
  }
}
```

1.7: Create ec2-instance/vars.tf

```hcl
variable "ami" {
  type        = string
  description = "EC2 AMI"
  default     = "ami-0d382e80be7ffdae5"
}
variable "instance_type" {
  type        = string
  description = "type of instance"
  default     = "t2.micro"
}
variable "associate_public_ip" {
  type        = bool
  description = "Specifies whether to associate public IP or not"
  default     = true
}
variable "key_name" {
  type        = string
  description = "key name"
  default     = "test"
}
variable "ec2_sg" {
  type        = string
  description = "Name of Security Group for EC2 host"
  default     = "EC2_Security_Group"
}
variable "vpc-id" {
  type    = string
  default = null
}
variable "subnet2id" {
  type    = string
  default = null
}
variable "instance_profile" {
  type    = string
  default = null
}
```

1.8: Execute terraform code

```bash
terraform init
terraform plan
terraform apply
```

## Step 2: Create a Cloudwatch alarm for CPU with threshold of >60%

2.1: Go to AWS **Cloudwatch > Alarms > All alarms > Create alarm**

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.1.png" width="750"></kbd>
</div>
</br>

2.2: Select metrics > AWS Namespaces > EC2 > Per-Instance Metrics

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.2.png" width="750"></kbd>
</div>
</br>

2.3: Filter using instance id and select the metrics you want to monitor.

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.3.png" width="750"></kbd>
</div>
</br>

2.4: Configure cloudwatch alarm

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.4.1.png" width="750"></kbd>
</div>
</br>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.4.2.png" width="750"></kbd>
</div>
</br>

2.5: Configure SNS email notification

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.5.1.png" width="750"></kbd>
</div>
</br>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.5.2.png" width="750"></kbd>
</div>
</br>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.5.3.png" width="750"></kbd>
</div>
</br>

2.6: Go to mail and subscribe to the SNS notification

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.6.1.png" width="750"></kbd>
</div>
</br>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.6.2.png" width="750"></kbd>
</div>
</br>

2.7: Validate if the cloudwatch alarm sends an sns notification when alarm turns "in alarm" and when it turns "OK"

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.7.1.png" width="750"></kbd>
</div>
</br>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.7.2.png" width="750"></kbd>
</div>
</br>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.7.3.png" width="750"></kbd>
</div>
</br>

## Step 3: Setup another instance using terraform

3.1: Now as we have already creadted a module we will use the same in order to create new instance. Append the following in main.tf

```hcl
module "aws-module-instance-2" {
  source              = "./modules/ec2-instance"
  ami                 = var.ami
  instance_type       = var.instance_type
  associate_public_ip = true
  key_name            = var.key_name
  ec2_sg              = var.ec2_sg
  vpc-id              = var.vpc_id
  instance_profile    = var.instance_profile
  subnet2id           = var.subnet-id
}
```

3.2: Append the following in vars.tf

```hcl
variable "ami" {
  type        = string
  description = "ec2 AMI"
  default     = "ami-0233c2d874b811deb"
}
variable "ec2_sg" {
  type        = string
  description = "Name of Security Group for ec2 host"
  default     = "EC2_Security_Group-2"
}
variable "instance_type" {
  type        = string
  description = "Name of instance type for ec2 host"
  default     = "t2.micro"
}
variable "key_name" {
  type        = string
  description = "Name of key name for ec2 host"
  default     = "test"
}
variable "vpc_id" {
  type        = string
  description = "Name of vpc id for security group"
  default     = "vpc-0425bfa17c766591a"
}
variable "instance_profile" {
  type        = string
  description = "Name of instance profile for ec2 host"
  default     = "OT-cloudwatch-xray-custom-policy"
}
variable "subnet_id" {
  type        = string
  description = "Name of subnet id for security group"
  default     = "subnet-0d9761020990e683e"
}
```

3.3: Execute terraform code

```bash
terraform init
terraform plan
terraform apply
```

## Step 4: Setup X-Ray integrated application

## Step 5: Custom metrics to monitor memory utilization

5.1: Setup cloudwatch metrics agent

```bash
sudo yum install amazon-cloudwatch-agent
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -s
```

5.2: Validate metrics on cloudwatch, go to **Cloudwatch > Metrics > All metrics > CWAgent > "ImageId, InstanceId, InstanceType"**

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step5.2.1.png" width="750"></kbd>
</div>
</br>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step5.2.2.png" width="750"></kbd>
</div>
</br>

5.3: Follow  **Step 2** to setup an alarm to check if the memory utilization reaches above 75%.

## Step 6: Aggregate the logs generated in EC2 linux machine syslog file on Cloudwatch logs

6.1: Setup Cloudwatch log agent

```bash
sudo yum update -y
sudo yum install -y awslogs
```

6.2: Update /etc/awslogs/awslogs.conf, by adding following line under the "[general]" section.

```bash
file = /var/log/message # Or any other log file path that you want to be monitored by cloudwatch
```

6.3: Start cloudwatch log agent service

```bash
sudo systemctl start awslogsd
sudo systemctl enable awslogsd.service
```

6.4: Validate monitored logs on cloudwatch, go to **Cloudwatch > Log groups > /var/log/messages**

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step6.4.1.png" width="750"></kbd>
</div>
</br>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step6.4.2.png" width="750"></kbd>
</div>
</br>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step6.4.3.png" width="750"></kbd>
</div>
</br>
