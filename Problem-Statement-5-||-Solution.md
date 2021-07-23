# Solution || Day 5

**Directory Structure:**

<div align="left">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/directory-structure-module.png" width="350"></kbd>
</div>
</br>

[Terraform documentation for AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)

## Step 1 : Create a terraform directory

```bash
mkdir terraform
cd terraform
```

## Step 2 : Create module and wrapper code for creating subnets.

2.1 : Create module directory for subnets

```bash
touch main.tf vars.tf provider.tf output.tf backend.tf
mkdir subnet
touch subnet/main.tf subnet/output.tf subnet/vars.tf
```

- main.tf : This file will contain the wrapper code for creating the complete architecture with the help of modules.

- backend.tf : This defines where the terraform state will be stored loclally or remotely in S3.

- vars.tf : This file contains the parameters for arguments used in the wrapper code(main.tf)

- output.tf : In this file we are mentioning the output which act as the return value for the terraform module.

- provider.tf : It contains the providers section that is the most important part of terraform code as terraform relies on plugins called "providers" to interact with cloud providers, SaaS providers, and other APIs.

- subnet/main.tf : This files contain the main code for creating resource.

- subnet/vars.tf : This file contains variable required for creating resources.

- subnet/output.tf : In this file we keep outputs that will be used by other modules for refrencing other modules.

2.2: Create main.tf

```hcl

```

2.3: Create vars.tf

```hcl

```

2.4: Create output.tf

```hcl

```

2.5: Create provider.tf

```hcl

```

2.6: Create subnet/main.tf

```hcl

```

2.7: Create subnet/vars.tf

```hcl

```

2.8: Create subnet/output.tf

```hcl

```

## Step 3 : Create route tables

[ Note: As we have already created provider.tf, output.tf, main.tf and vars.tf, we will just use them from now on as wrapper code]

3.1: Create directory for Route_Table

```hcl
mkdir Route_Table
touch Route_Table/main.tf Route_Table/output.tf Route_Table/vars.tf
```

3.2: Create Route_Table/main.tf

```hcl

```

3.3: Create Route_Table/vars.tf

```hcl

```

3.4: Create Route_Table/output.tf

```hcl

```

## Step 4 : Create NAT gateway

4.1: Create directory for NAT

```hcl
mkdir NAT
touch NAT/main.tf NAT/output.tf NAT/vars.tf
```

4.2: Create NAT/main.tf

```hcl

```

4.3: Create NAT/vars.tf

```hcl

```

4.4: Create NAT/output.tf

```hcl

```

## Step 5 : Create security group

5.1: Create directory for Security-Group/

```hcl
mkdir Security-Group
touch Security-Group/main.tf Security-Group/output.tf Security-Group/vars.tf
```

5.2: Create Security-Group/main.tf

```hcl

```

5.3: Create Security-Group/vars.tf

```hcl

```

5.4: Create Security-Group/output.tf

```hcl

```

## Step 6 : Create application bation server

6.1: Create directory for BashionHost/

```hcl
mkdir BashionHost
touch BashionHost/main.tf BashionHost/output.tf BashionHost/vars.tf
```

6.2: Create BashionHost/main.tf

```hcl

```

6.3: Create BashionHost/vars.tf

```hcl

```

6.4: Create BashionHost/output.tf

```hcl

```

## Step 7 : Create 2 Frontend Ec2 servers

7.1: Create directory for Frontend/

```hcl
mkdir Frontend
touch Frontend/main.tf Frontend/output.tf Frontend/vars.tf
```

7.2: Create Frontend/main.tf

```hcl

```

7.3: Create Frontend/vars.tf

```hcl

```

7.4: Create Frontend/output.tf

```hcl

```

## Step 8 : Create 2 Salary Ec2 servers

8.1: Create directory for Salary/

```hcl
mkdir Salary
touch Salary/main.tf Salary/output.tf Salary/vars.tf
```

8.2: Create Salary/main.tf

```hcl

```

8.3: Create Salary/vars.tf

```hcl

```

8.4: Create Salary/output.tf

```hcl

```

## Step 9 : Create application load balancer and target groups

9.1: Create directory for ALB/

```hcl
mkdir ALB
touch ALB/main.tf ALB/output.tf ALB/vars.tf
```

9.2: Create ALB/main.tf

```hcl

```

9.3: Create ALB/vars.tf

```hcl

```

9.4: Create ALB/output.tf

```hcl

```

## Step 10 : Execute terraform code

10.1: Initialize terraform directory

```bash
terraform init
```

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day5terraform1.png" width="750"></kbd>
</div>

10.2: Lint and format terraform code

```bash
terraform fmt #Optional
```

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day5terraform2.png" width="750"></kbd>
</div>

10.3: Validate terraform code for syntax check and correct refrencing of resources.

```bash
terraform validate #Optional
```

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day5terraform3.png" width="750"></kbd>
</div>

10.4: Get execution plan

```bash
terraform plan
```

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day5terraform4.png" width="750"></kbd>
</div>

10.5: Execute terraform code

```bash
terraform apply
```

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day5terraform5.png" width="750"></kbd>
</div>

### You can validate the creation of resources by visiting the AWS console

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day5validate1.png" width="750"></kbd>
</div>

10.6: Cleanup resources created by terraform code

```bash
terraform destroy
```

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day5terraform5.png" width="750"></kbd>
</div>

## Step 11 : Automating resource setup using terraform IAC code

11.1: Create Jenkinsfile file in your terraform directory

```bash
cd terraform/
touch Jenkinsfile
```

11.2: Create Jenkinsfile

```groovy
pipeline {
    agent 'any'
    stages {
        stage('Initialize Terraform') {
            steps {
                script {
                    try {
                        sh "terraform init"
                    }
                    catch(Exception e) {
                        def buildStatus = 'ERROR'
                        def colorName = 'RED'
                        def colorCode = '#FF0000'
                        def subject = "ENVIRONMENT: QA \nJOB_NAME: ${env.JOB_NAME} \nBUILD_ID: ${env.BUILD_NUMBER} \nBUILD_STATUS: ${buildStatus}"
                        def summary = "Terraform build was not successful \nBUILD_URL: ${env.BUILD_URL}"
                        if (buildStatus == 'STARTED') {
                            color = 'YELLOW'
                            colorCode = '#FFFF00'
                        } else if (buildStatus == 'SUCCESSFUL') {
                            color = 'GREEN'
                            colorCode = '#00FF00'
                        } else {
                            color = 'RED'
                            colorCode = '#FF0000'
                        }
                        slackSend (channel: "test-notification", color: colorCode, message: summary)
                        throw e
                    }
                }
            }
        }

        stage('Lint terragrunt') {
            steps {
                script {
                    try {
                        sh "terraform fmt -list=true -write=false -diff=true"
                    }
                    catch(Exception e) {
                        def buildStatus = 'ERROR'
                        def colorName = 'RED'
                        def colorCode = '#FF0000'
                        def subject = "ENVIRONMENT: QA \nJOB_NAME: ${env.JOB_NAME} \nBUILD_ID: ${env.BUILD_NUMBER} \nBUILD_STATUS: ${buildStatus}"
                        def summary = "Terraform build was not successful \nBUILD_URL: ${env.BUILD_URL}"
                        if (buildStatus == 'STARTED') {
                            color = 'YELLOW'
                            colorCode = '#FFFF00'
                        } else if (buildStatus == 'SUCCESSFUL') {
                            color = 'GREEN'
                            colorCode = '#00FF00'
                        } else {
                            color = 'RED'
                            colorCode = '#FF0000'
                        }
                        slackSend (channel: "test-notification", color: colorCode, message: summary)
                        throw e
                    }
                }
            }
        }


        stage('Plan Terraform') {
            steps {
                script {
                    try {
                        sh "terraform plan"
                    }
                    catch(Exception e) {
                        def buildStatus = 'ERROR'
                        def colorName = 'RED'
                        def colorCode = '#FF0000'
                        def subject = "ENVIRONMENT: QA \nJOB_NAME: ${env.JOB_NAME} \nBUILD_ID: ${env.BUILD_NUMBER} \nBUILD_STATUS: ${buildStatus}"
                        def summary = "Terraform build was not successful \nBUILD_URL: ${env.BUILD_URL}"
                        if (buildStatus == 'STARTED') {
                            color = 'YELLOW'
                            colorCode = '#FFFF00'
                        } else if (buildStatus == 'SUCCESSFUL') {
                            color = 'GREEN'
                            colorCode = '#00FF00'
                        } else {
                            color = 'RED'
                            colorCode = '#FF0000'
                        }
                        slackSend (channel: "test-notification", color: colorCode, message: summary)
                        throw e
                    }
                }
            }
        }

        stage('Conformation to Setup instance') {
            steps {
                input 'Please check the creation of resources in previous stage and confirm configurations to setup AWS instance / instances:'
            }
        }

        stage('Execute Terraform') {
            steps {
                script {
                    try {
                        sh "terraform apply --auto-approve"
                    }
                    catch(Exception e) {
                        def buildStatus = 'ERROR'
                        def colorName = 'RED'
                        def colorCode = '#FF0000'
                        def subject = "ENVIRONMENT: QA \nJOB_NAME: ${env.JOB_NAME} \nBUILD_ID: ${env.BUILD_NUMBER} \nBUILD_STATUS: ${buildStatus}"
                        def summary = "Terraform build was not successful \nBUILD_URL: ${env.BUILD_URL}"
                        if (buildStatus == 'STARTED') {
                            color = 'YELLOW'
                            colorCode = '#FFFF00'
                        } else if (buildStatus == 'SUCCESSFUL') {
                            color = 'GREEN'
                            colorCode = '#00FF00'
                        } else {
                            color = 'RED'
                            colorCode = '#FF0000'
                        }
                        slackSend (channel: "test-notification", color: colorCode, message: summary)
                        throw e
                    }
                }
            }
        }
        
        stage('Successful Notification') {
            steps {
                script {
                    try {
                        echo "Successfully executed the pipeline"
                        def buildStatus = 'SUCCESSFUL'
                        def colorName = 'RED'
                        def colorCode = '#FF0000'
                        def subject = "ENVIRONMENT: QA \nJOB_NAME: ${env.JOB_NAME} \nBUILD_ID: ${env.BUILD_NUMBER} \nBUILD_STATUS: ${buildStatus}"
                        def summary = "Terraform build was successful \nBUILD_URL: ${env.BUILD_URL}"
                        if (buildStatus == 'STARTED') {
                            color = 'YELLOW'
                            colorCode = '#FFFF00'
                        } else if (buildStatus == 'SUCCESSFUL') {
                            color = 'GREEN'
                            colorCode = '#00FF00'
                        } else {
                            color = 'RED'
                            colorCode = '#FF0000'
                        }
                        slackSend (channel: "test-notification", color: colorCode, message: summary)
                    }
                    catch(Exception e) {
                        throw e
                    }
                }
            }
        }
    }
}
```

11.3: Go to jenkins and now create a pipeline job named Terraform-Architecture-CI

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day5jenkins1.png" width="750"></kbd>
</div>

11.4: Configure the Jenkins job

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day5jenkins2.png" width="750"></kbd>
</div>

11.5: Execute the Jenkins job

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day5jenkins3.png" width="750"></kbd>
</div>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day5jenkins4.png" width="750"></kbd>
</div>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day5jenkins5.png" width="750"></kbd>
</div>