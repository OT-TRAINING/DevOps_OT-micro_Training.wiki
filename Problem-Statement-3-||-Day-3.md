## Labs detail || Ansible and AMI's using packer orchestrated by Jenkins

Ansible is an open-source software provisioning, configuration management, and application-deployment tool enabling infrastructure as code. 

In the world of MicroServices, immutable deployments is a highly recommended strategy. It demands that every release get a fresh environment, all the way down to the lowest level - or in case of AWS, the AMI. Devops team maintains a Golden Image (Base Image) which is a production ready base image which can bundle the base operating system, application server/runtime, scripts, agents, etc. along with a versioned application artifact.

In this lab we will try to explore the concept configuration Management using Ansible and building Golden AMI's using Hashicorp Packer. We would be primarily exploring below aspects of Packer

* Ansible
* Builders
* Provisioners using Ansible
* Post-processors
* AWS AMI's

> * For the reference of [Ansible.](https://www.ansible.com/overview/how-ansible-works)
> * For the reference of [Packer.](https://www.packer.io/docs/terminology)

<div align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/2/24/Ansible_logo.svg/1200px-Ansible_logo.svg.png" height="100" width="100">
</div>


<div align="center">
  <img src="https://i1.wp.com/codeblog.dotsandbrackets.com/wp-content/uploads/2017/05/packer-logo.jpg?resize=302%2C399&ssl=1" height="100" width="100">
</div>

## Must Do :

- Write an Ansible Role for Java installation onto different OS, it should have the capability to setup any version of Java of user choice.

### Building AMI : 

- Create a Basic Json template ( base_image.json) of packer to create a Golden Image AMI for your AWS environment and commit your code to repository.

- Now, provisioning in Packer, you can provision your AMI as per your choice using Shell Script or any configuration management tool like Ansible, Chef etc. You have to provision :
   - ElasticSearch AMI build on top of Golden AMI. For reference using Ansible role : [Check this!](https://galaxy.ansible.com/opstree_devops/elasticsearch)

- Validate the packer json file before running to build.

- After validating your template, build/run the packer to create your very first provisioned Golden AMI.

- We can implement scanning the AMI for Security Vulnerabilities, configuring AWS Inspector

- Trigger Packer to build and provision AMI using Jenkins.


<div align="center">
  <img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/packer1.png" height="450" width="750">
</div>

Pipeline would look like :

```bash
stage ('Fetch') { //Clone Github repo to workspace

steps { checkout scm

    }

}

stage('Build') { //Build AMI based on Packer templates

steps { dir('packer') {

sh "packer.io validate -var \"region=${REGION}\" -var \"environment=${ENVIRONMENT}\" -var \"aws_access_key=${ACCESS_KEY}\" -var \"aws_secret_key=${SECRET_KEY}\" base_image.json"

sh "packer.io build -var \"region=${REGION}\" -var \"environment=${ENVIRONMENT}\" -var \"aws_access_key=${ACCESS_KEY}\" -var \"aws_secret_key=${SECRET_KEY}\" base_image.json"

  }

}
```
## Good To Do :

- Elasticsearch Installation using Ansible Role.
- MySQL AMI build on top of Golder AMI
- Java AMI build on top of Golder AMI
- Try implementing using AWS CodePipeline.