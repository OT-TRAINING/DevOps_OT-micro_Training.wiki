## Labs detail || IAC using Terraform modules & remote state

It is an unsaid rule in development that if we are using a chunk of code repeatedly, then create a function of it and call it whenever needed. A similar approach is well-liked in terraform called Modules.

Modules can either be loaded from the local filesystem, or a remote source. Terraform supports a variety of remote sources, including the Terraform Registry, most version control systems, HTTP URLs, and Terraform Cloud or Terraform Enterprise private module registries.

In this lab we will try to explore the concept of Terraform modules. We would be primarily exploring below aspects of Terraform

* Terraform Module
* Terraform Nested Modules
* Terraform Remote State 
* Terraform Orchestration via jenkins

> * For the reference of [Terraform Modules.](https://learn.hashicorp.com/tutorials/terraform/module)

## Must Do :

#### Note: Continuing from yesterday's assignment ......

- Now create modules for your previously created resources and then call the created modules in main file.

- Create your codebase in such a way that multiple persons from the same team can work on that code.

- Orchestrate your Terrafome code using jenkins in such a way that your delta changes in infrastructure should get approval before execution.  

## Good to Do :

- Now create modules for your previously created resources and then call the created modules in main codebase according to the given diagram.

![](./img/Terraform-modules.png)

#### In the above diagram you can see multiple layers used to create modules, let me explain the significance of each layer.

- Module Layer-I: In this layer, we have modules of each and every resource which is going to be used in the bigger scheme of creating infra. You conclude is as the building block of our infrastructure as suggested in the below-mentioned snippet.

```
# Layer-I 
$  cat vpc.tf
resource "aws_vpc" "main" {
  ......
}
$  cat subnet.tf
resource "aws_subnet" "subnet_1" {
  ....
}
```
- Module Layer-II: In this layer, we have our customized modules with respect to the use-cases, for eg: to have networking in place, the layer-II networking component will be calling the modules from layer-I, the below code snippet will give better clarity.

```
$  cat network_component.tf
# Layer-II Network Component
module "vpc" {
  source = "Layer-I/vpc"
  .....  
}
module "subnet" {
  source = "Layer-I/subnet"
  .....  
}
......
``` 