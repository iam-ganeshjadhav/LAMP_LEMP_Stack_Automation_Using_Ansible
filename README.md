# LAMP & LEMP Stack Automation Using Ansible

This project demonstrates how to **automate LAMP and LEMP stack installation and deployment** on a **target server (EC2 / Linux server)** using **Ansible**.  
The automation installs required packages, manages services, and deploys a sample application automatically using playbooks.

---

##  Project Overview

- Configuration management is done using **Ansible**
- Target server is accessed via **SSH**
- One playbook for **LAMP (Apache + MySQL + PHP)**
- One playbook for **LEMP (Nginx + MySQL/MariaDB + PHP-FPM)**
- Fully automated and repeatable setup

---

##  Architecture Flow
![PP-FPM](IMG/8.png)

## Architecture DIAGRAM
![PP-FPM](IMG/7.png)

---

##  Project Structure
```
.
├── IMG
├── inventory
├── lamp.yml
├── lemp.yml
└── README.md
```


---

#  LAMP Stack Automation

## What is LAMP?
LAMP stands for:

- **L**inux – Operating System
- **A**pache – Web Server
- **M**ySQL / MariaDB – Database
- **P**HP – Server-side scripting language

---

##  LAMP Automation – What Ansible Does

- Installs Apache (`httpd`)
- Installs MySQL / MariaDB
- Installs PHP and required modules
- Starts and enables all services
- Deploys a PHP application on Apache
- Ensures idempotency (safe re-runs)

---

##  Run LAMP Playbook

```bash
ansible-playbook -i inventory lamp.yml
```

##  LAMP Result

- Apache web server running  
- PHP application accessible via browser  
- Database service running  
- Fully automated setup  

---

##  LEMP Stack Automation

### What is LEMP?

LEMP stands for:

- **Linux** – Operating System  
- **ENginx** – Web Server  
- **MySQL / MariaDB** – Database  
- **PHP-FPM** – FastCGI Process Manager  

---

##  LEMP Automation – What Ansible Does

- Installs Nginx  
- Installs MariaDB  
- Installs PHP and PHP-FPM  
- Configures PHP execution via PHP-FPM  
- Starts and enables all services  
- Deploys a dynamic PHP page  
- Displays the target server’s instance IP  

---

##  Run LEMP Playbook

```bash
ansible-playbook -i inventory lemp.yml
```

##  LEMP Result

- Nginx web server running  
- PHP executed via PHP-FPM  
- Instance IP displayed on webpage  
- Clean and automated deployment  

---

##  What We Learn From This Project

- Basics of Ansible architecture  
- Writing Ansible playbooks  
- Package installation using `dnf`  
- Service management using `systemd`  
- Difference between LAMP and LEMP  
- PHP execution flow in Apache vs Nginx  
- Automating real-world server setup  
- Idempotent infrastructure automation  
- Hands-on DevOps configuration management  

---
##  Screenshots

| Name | Screenshot |
|------|------------|
| LAMP | ![Nginx](IMG/1.png) |
| LAMP FILE EXECUTION ON LINUX  | ![PHP-FPM](IMG/2.png) |
| EC2 INSTANCE | ![Instance ](IMG/3.png) |
| LEMP | ![Ninx](IMG/4.png) |
| LEMP FILE EXECUTION ON LINUX  | ![PP-FPM](IMG/5.png) |



##  Key Differences: LAMP vs LEMP

| Feature        | LAMP              | LEMP                  |
|---------------|-------------------|-----------------------|
| Web Server    | Apache            | Nginx                 |
| PHP Handling  | mod_php           | PHP-FPM               |
| Performance   | Moderate          | High                  |
| Configuration | Simple            | More control          |
| Use Case      | Small–Medium apps | High-performance apps |

---

## Author

**Ganesh Jadhav**  
Cloud & DevOps Enthusiast  
BCA Graduate  
Hands-on experience with AWS, Linux, Ansible, Terraform, CI/CD  

---

##  Conclusion

This project shows how Ansible can be used to automate complete web stack deployments, reducing manual effort, errors, and setup time.  
Both LAMP and LEMP stacks are widely used in production, and automating them is a core DevOps skill.
