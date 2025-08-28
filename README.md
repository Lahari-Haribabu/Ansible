# 🚀 Ansible Static Website Deployment

This repository contains Ansible playbooks to:

* Display basic system info (`date` and `uptime`)
* Install **Nginx** and serve a static website
* Ensure Nginx service is running and enabled

---

## 📂 Project Structure

```
playbooks/
│── deploy_static_page_play.yml   # Main playbook
│── index.html                    # Static HTML page
│── README.md                     # Project documentation
```

---

## ⚙️ Prerequisites

* Ubuntu/Debian servers
* Ansible installed on your control node

Install Ansible on Ubuntu:

```bash
sudo apt update
sudo apt install ansible -y
```

---

## 🖥️ Inventory File

Update `/etc/ansible/hosts` (or a custom inventory file):

```ini
[servers]
server_1 ansible_host=18.219.242.218
server_2 ansible_host=18.220.188.182
server_3 ansible_host=18.221.193.21

[prd]
server_1
```

---

## ▶️ Running Playbooks

### 1. Show date & uptime

```bash
ansible-playbook deploy_static_page_play.yml --tags "dates"
```

### 2. Deploy static website to `prd` group

```bash
ansible-playbook deploy_static_page_play.yml --tags "deploy"
```

---

## 📜 Example Playbook

```yaml
- name: Dates Playbook
  hosts: servers
  tasks:
    - name: show date
      command: date
    - name: show uptime
      command: uptime

- name: Install nginx and serve static website
  hosts: prd
  become: yes
  tasks:
    - name: Install nginx
      apt:
        name: nginx
        state: latest
        update_cache: yes

    - name: Start and enable nginx
      service:
        name: nginx
        state: started
        enabled: yes

    - name: Deploy web page
      copy:
        src: index.html
        dest: /var/www/html/index.html
```

---

## 🌍 Accessing the Website

After running the playbook, open your browser and visit:

```
http://<server_public_ip>
```

You should see your **static HTML page**.

---

## 📌 Notes

* The playbook uses `apt`, so it’s optimized for **Debian/Ubuntu** servers.
* Ensure port `80` is open in your firewall or cloud security group.

---
