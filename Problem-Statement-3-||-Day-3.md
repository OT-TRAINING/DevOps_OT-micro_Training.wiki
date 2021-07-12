## Labs detail || AMI's using packer 

Devops team maintains a Golden Image (Base Image) which is a production ready base image with pre-installed required software like java,tomcat,nagios-client, default-system users. For security patch or software version update we have to keep updating the Base Image which requires AMI updation and creation process.

## Must Do :

- Packer Download and install

- Create a Basic Json template ( base_image.json) of packer

- Build the packer to create your AMI

- Provision in Packer
   - Golden AMI having hardened Linux
   - ES AMI build on top of Golder AMI

- For reference : [Check this!](https://galaxy.ansible.com/search?deprecated=false&keywords=opstree&order_by=-relevance&page=1&page_size=40)

- Trigger Packer using Jenkins

- Ensure your Workflow

<div align="center">
  <img src="https://image.slidesharecdn.com/packer-161210163912/95/packer-by-hashicorp-7-638.jpg?cb=1481388191" height="450" width="750">
</div>

## Good To Do :

- MySQL AMI build on top of Golder AMI
- Java AMI build on top of Golder AMI