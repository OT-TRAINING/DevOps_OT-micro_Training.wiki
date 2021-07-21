# Solution || Day 3

## Problem Statement

### Ansible Ad-hoc Tasks

- Install ansible using package manager.
- List the content of /tmp folder.
- Create a file in /tmp/[name].
- Print the content of  /tmp/[name] file
- Delete file/tmp/[name]

### Ansible Module Tasks

- Create an inventory file having the VM’s of all your team members(4).
- Create a group of 2 team members each let’s say group1 & group2
- Perform below operations using modules
  - Validate if your VM(control-server) is able to communicate with all your members VM
  - Create user1 & user2 in group1 VM’s
  - Create user3 & user4 in group2 VM’s
  - Install nginx on all VM’s

### Ansible Playbook Tasks

- Create a Playbook to setup your local system.
  - Create a user for yourself
    - ansible-galaxy install opstree_devops.usermanagement
  - Install Nginx
    - Use package module

## Solution

STEP 1 : Install docker

```bash
cd /tmp
curl -fsSL https://test.docker.com -o test-docker.sh
sudo sh test-docker.sh
```

Step 2 : Clone git repo <https://gitlab.com/ot-external-training/globallogic/trainers/ansible.git>

Step 3 : Build images

```bash
sudo make build
```

Step 4 : Perform ad-hoc tasks

4.1: In the repository move to directory bootstrap_script, setup docker containers and log in the controlserver container.

```bash
sudo make initialize-setup #To setup docker containers
sudo docker exec -it controlserver bash #To log in the control server container
```

4.2: Move to /src directory and perform following command

```bash
./ansibleBootstrapScript.sh -h            #To list possible commands 
./ansibleBootstrapScript.sh -l            #To list content in /tmp directory
./ansibleBootstrapScript.sh -c <filename> #To create file in /tmp directory
./ansibleBootstrapScript.sh -p <filename> #To print content of file in /tmp directory
./ansibleBootstrapScript.sh -d <filename> #To delete file from /tmp directory
```

4.3: Exit from container Perform cleanup

```bash
exit
sudo make cleanup
```

Step 5 : Perform ad-hoc tasks

5.1: Now move to modules dorectory and initialize containers and log in to control server.

```bash
sudo make initialize-setup #To setup docker containers
sudo docker exec -it controlserver bash #To log in the control server container
```

5.2: Move to /src directory and perform following command

```bash
./setup.sh -h   #To list possible commands 
./setup.sh -p   #To ping all servers from control server
./setup.sh -cg1 #To create user1 & user2 in group1 VM’s
./setup.sh -cg2 #To create user3 & user4 in group2 VM’s
./setup.sh -n   #To instll nginx on all servers
```

5.3: Exit from container Perform cleanup

```bash
exit
sudo make cleanup
```

Step 6 : Perform playbook tasks

6.1: Now move to playbook dorectory and initialize containers and log in to control server.

```bash
sudo make initialize-setup #To setup docker containers
sudo docker exec -it controlserver bash #To log in the control server container
```

6.2: Move to /src directory and perform following command

```bash
./setup.sh -h #To list possible commands 
./setup.sh -i #To install opstree_devops.usermanagement role
./setup.sh -r #To execute user creation and nginx installation ansible playbook
```

6.3: Exit from container Perform cleanup

```bash
exit
sudo make cleanup
```
