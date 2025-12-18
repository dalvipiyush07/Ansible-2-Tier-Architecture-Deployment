# Ansible 2-Tier Architecture Deployment

## Overview
This project demonstrates a simple 2-tier architecture deployment using Ansible on AWS EC2 instances. 
The setup includes an Application Server running Nginx and PHP, and a Database Server running MariaDB.
Ansible is used to automate package installation, service management, and basic application deployment.


![](./img/overview.png)

## Architecture
- Ansible Control Node
- App Server (Nginx + PHP + PHP-FPM)
- DB Server (MariaDB)

## Prerequisites
- AWS EC2 instances (Amazon Linux 2023)
- Ansible installed on control node
- SSH key-based authentication
- Security Group allowing SSH (22) and HTTP (80)

## Inventory Configuration
The inventory file defines the app server and database server with SSH access.

```
[appserver]
172.31.7.210 ansible_user=ec2-user ansible_ssh_private_key_file=/home/ec2-user/appserver2.pem

[dbserver]
172.31.3.208 ansible_user=ec2-user ansible_ssh_private_key_file=/home/ec2-user/appserver2.pem
```

## Playbook Details
### App Server Tasks
- Install Nginx, PHP, and PHP-FPM
- Start and enable required services
- Deploy a PHP test file using Ansible copy module

### Database Server Tasks
- Install MariaDB server
- Start and enable MariaDB service
- Create a sample database for testing
![](./img/code.vs.png)

## Run the Playbook
Syntax check:
```
ansible-playbook -i inventory.ini 2-tier.yml --syntax-check
```

Execute playbook:
```
ansible-playbook -i inventory.ini 2-tier.yml
```
![](./img/outuput.png)

## Verification
### Access the App Server public IP in a browser to verify PHP page

![](./img/succsess.png)

### Login to DB Server and confirm database creation using MariaDB

![](./img/db.png)

## Project Structure
```
.
├── 2-tier.yml
├── inventory.ini
└── README.md
```

## Conclusion
This project helps beginners understand Ansible fundamentals by implementing a real-world 2-tier setup with automation.

## Author
Piyush Dalvi  
GitHub: https://github.com/dalvipiyush07  
LinkedIn: https://www.linkedin.com/in/piyush-dalvi-5b1499382/

