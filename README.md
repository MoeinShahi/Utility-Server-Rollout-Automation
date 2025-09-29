# 🚀 Utility Server Rollout Automation  

Automated rollout of a utility server environment using **Python** + **Ansible** on Linux.  
This project provisions a server, installs essential utilities, and ensures consistent configuration with minimal manual steps.  

---

## 📖 Project Overview  

In modern telecom and cloud environments, setting up utility servers is a repetitive task.  
This project automates:  
- Provisioning a Linux server (local or cloud).  
- Installing common utilities (web server, Docker, monitoring agent).  
- Configuring firewall, users, and logging.  
- Providing a Python-based CLI to manage deployments, check status, and roll back.  

The goal is to showcase **automation, scripting, and Linux expertise** aligned with roles like **AI/Automation Developer Trainee at Nokia**.  

---

## ⚙️ Tech Stack  

- **Python 3** → rollout orchestrator (CLI, logging, status checks)  
- **Ansible** → configuration management & automation  
- **Linux (Ubuntu 22.04)** → target environment  
- **Optional**:  
  - **Vagrant** → local VM provisioning  
  - **Terraform** → cloud provisioning (AWS/Azure/GCP)  

---

## 🏗️ Features  

- ✅ **One-click server rollout** → deploys services automatically  
- ✅ **Services included**:  
  - Nginx (web server)  
  - Docker (container engine)  
  - Node Exporter (basic monitoring)  
- ✅ **Python CLI tool**:  
  - `deploy` → rollout automation  
  - `status` → check installed services  
  - `rollback` → uninstall services/reset state  
- ✅ **Logging & Error Handling** → track rollout history  
- ✅ **Reusable Playbooks** → extendable for other services  

---

## 📂 Project Structure  

