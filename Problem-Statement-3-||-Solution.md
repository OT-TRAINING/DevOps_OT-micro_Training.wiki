## Problem Statement

- Write an Ansible Role for Java installation onto different OS, it should have the capability to setup any version of Java of user choice. For reference, check this

- Write an ElasticSearch Role for Java installation onto different OS, it should have the capability to setup any version of Java of user choice. For reference, check this

- Try setting up your Salary Application on remote host using Ansible.

## Solution

- Setting Java on Remote Host, here we are using Opstree Ansible Role to setup JAVA

```bash
ansible-galaxy install opstree_devops.java
```
**Note : When you use this command, this download the role in the default path of ansible, to bring this role in your "pwd" use : ansible-galaxy install opstree_devops.java -p ./**

To check the directory content : 

```bash
root@opstree:/home/ubuntu/GL/playbook/ansible/playbook# tree java
java
├── README.md
├── defaults
│   └── main.yml
├── media
│   └── java_version.png
├── meta
│   └── main.yml
├── site.yml
├── tasks
│   ├── install-debian.yml
│   ├── install-redhat.yml
│   └── main.yml
└── vars
    └── main.yml

5 directories, 9 files
```

Here we are setting up Java on one remote host, you can add multiple remote host in your inventory and start configuring. I have named my inventory file as "host"

```bash
root@opstree:/home/ubuntu/GL/playbook/ansible/playbook# cat host 
[host]
172.31.2.76 ansible_ssh_user=ec2-user
```
Playbook to call our Java role :

```yaml
---
- name: Installing Java
  become: true
  hosts: host
  roles:
    - role: java
```

And finally we run : ``ansible-playbook playbook.yml -I host``

Similarly, for ES we have used the Opstree ES Role to setup on our remote machines

```yaml
- name: Installing Java
  become: true
  hosts: host
  roles:
    - role: java

- name: Installation of Elasticsearch
  become: true
  hosts : host
  roles:
    - role: elastic
```
And run your playbook : ``ansible-playbook playbook.yml -I host``

<img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/ansible2.png" >

<img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/ansible1.png" >


Now, its time setup our Salary Application on our Remote Hosts, what we need to run our Salary application is the salary-0.0.1-SNAPSHOT.jar.
Here we will start our application as a service for that we would be different modules and functions like template, systems, with_items.

I have packaged my artifact on my host system that means from where we would be controlling our Ansible.

Playbook would look like in final :

```yaml
---
- name: Installing Java
  become: true
  hosts: host
  roles:
    - role: java

- name: Installation of Elasticsearch
  become: true
  hosts : host
  roles:
    - role: elastic
     
- name: Setting up JAR Application
  become: true
  hosts: host
  tasks:
    - name: Creating JAR artifact directory
      file:
        path: /opt/salary
        state: directory
        mode: 0775
  
    - name: Copying JAR artifact
      copy: 
        src: /home/ubuntu/GL/Salary-Application/salaryv2/target/salary-0.0.1-SNAPSHOT.jar
        dest: /opt/salary
        mode: 0644
       
    - name: Copying Service file for Salary App
      template: src={{ item.src }} dest={{ item.dest }} mode={{ item.fp }}
      with_items:
        - { src: 'salary.service.j2' , dest: '/etc/systemd/system/salary.service' ,  fp: '0644' }
        - { src: 'myapp.j2' , dest: '/opt/salary/myapp' , fp: '0777' }

    - name: Starting Salary App
      systemd:
        state: restarted
        name: salary
        daemon_reload: yes
        enabled: yes
```

Here we have service file for our application to run as service and a executable binary to start it as a service named as salary.service.j2

```bash
[Unit]
Description=My Salary Java App Service
[Service]
# The configuration file application.properties should be here:

#change this to your workspace
WorkingDirectory=/opt/salary

#path to executable. 
#executable is a bash script which calls jar file
ExecStart=/opt/salary/myapp

SuccessExitStatus=143
TimeoutStopSec=10
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

And executable binary named as myap.j2, which would be copied on our host system

```bash
#!/bin/sh
sudo java -jar salary-0.0.1-SNAPSHOT.jar 
```

And now once again run the playbook :

``ansible-playbook playbook.yml -I host``

<img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/ansible3.png" >

<img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/ansible4.png" >
