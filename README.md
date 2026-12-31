# Barcelona Golden Era Website Deployment

A DevOps project demonstrating the deployment of a static website celebrating FC Barcelona's Golden Era using **AWS EC2, Terraform, Ansible, and Nginx**.

## Project Overview

This project focuses on automating infrastructure provisioning and website deployment on AWS.

The architecture uses two EC2 instances:

- **Control Node:** Used to manage infrastructure and execute Ansible playbooks.
- **Managed Node:** Hosts the Barcelona Golden Era static website using Nginx.

Terraform is used for infrastructure provisioning, while Ansible automates Nginx installation, configuration, and website deployment through reusable roles.

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Virtual server hosting |
| Terraform | Infrastructure provisioning |
| Ansible | Configuration management and deployment |
| Ubuntu Linux | Operating system |
| Nginx | Web server |
| Jinja2 | Dynamic Nginx configuration |
| Git & GitHub | Version control and project hosting |

---

## Overall Project Architecture

The following diagram illustrates the complete workflow, from AWS infrastructure provisioning to the final website deployment.

![Overall Terraform and Ansible Architecture](Screenshots/Architecture/terraform-ansible-architecture.png)

### Deployment Workflow

1. **Infrastructure Provisioning:** Terraform provisions the required AWS EC2 infrastructure.
2. **SSH Connection:** The Ansible Control Node connects to the Managed Node through SSH.
3. **Configuration Management:** Ansible executes the main playbook (`site.yaml`).
4. **Nginx Installation:** The `nginx-install` role installs and configures Nginx.
5. **Website Deployment:** The `website-role` copies the static website files to the Managed Node.
6. **Website Hosting:** Nginx serves the Barcelona Golden Era website to visitors.

---

## Terraform Architecture

Terraform is used to provision the AWS infrastructure required for the project.

![Terraform Architecture](Screenshots/Architecture/terraform-architecture.png)

### Infrastructure Components

- **Control Node:** Ubuntu EC2 instance used to manage infrastructure and run Ansible.
- **Managed Node:** Ubuntu EC2 instance that hosts the website.
- **AWS Provider:** Allows Terraform to communicate with AWS.
- **Security Groups:** Control network access to the EC2 instances.

---

## Ansible Architecture

Ansible follows a Control Node and Managed Node architecture. The Control Node manages the configuration and deployment of the Managed Node through SSH.

### Ansible Workflow

```mermaid
flowchart TD
    A["Control Node - AWS EC2<br/>Ubuntu Linux"] --> B["Ansible Playbook<br/>site.yaml"]
    B --> C["nginx-install Role"]
    B --> D["website-role"]
    C --> E["SSH Connection"]
    D --> E
    E --> F["Managed Node - AWS EC2<br/>Ubuntu Linux"]
    F --> G["Nginx Web Server"]
    G --> H["Barcelona Golden Era Website"]

    C1["Install Nginx<br/>Configure Nginx<br/>Enable Nginx"] -.-> C
    D1["Create Website Directory<br/>Copy Website Files<br/>Set Permissions"] -.-> D
    C1 ~~~ D1
```

### Components

**1. Control Node**

The Control Node is responsible for managing the deployment.

- Executes Ansible playbooks.
- Maintains the inventory file.
- Connects to the Managed Node using SSH.
- Executes reusable Ansible roles.

**2. Inventory**

The inventory file defines the Managed Node details required by Ansible.

Example:

```ini
[webservers]
YOUR_MANAGED_NODE_IP ansible_user=ubuntu ansible_ssh_private_key_file=/path/to/your-key.pem
```

**3. Main Playbook – `site.yaml`**

The main playbook defines the target hosts and executes the roles in sequence.

```yaml
---
- name: Deploy Barcelona website
  hosts: webservers
  become: yes

  roles:
    - nginx-install
    - website-role
```

**4. Ansible Roles**

The deployment uses two reusable roles:

| Role | Responsibility |
|---|---|
| `nginx-install` | Installs and configures Nginx |
| `website-role` | Copies website files to the Managed Node |

**5. Managed Node**

The Managed Node receives the configuration and website files from Ansible.

- Runs Ubuntu Linux.
- Hosts the Nginx web server.
- Stores the Barcelona website files.
- Serves the website over HTTP.

---

## Project Structure

```text
barcelona_deployment/
│
├── Screenshots/
│   ├── Architecture/
│   │   ├── terraform-architecture.png
│   │   └── terraform-ansible-architecture.png
│   │
│   ├── Ansible_output/
│   ├── AWS/
│   ├── terraform_output/
│   └── website/
│
├── roles/
│   ├── nginx-install/
│   │   ├── defaults/
│   │   ├── handlers/
│   │   ├── meta/
│   │   ├── tasks/
│   │   └── templates/
│   │       └── barcelona.conf.j2
│   │
│   └── website-role/
│       ├── defaults/
│       ├── handlers/
│       ├── meta/
│       ├── tasks/
│       └── files/
│           └── Barcelona_Golden_ERA/
│
├── inventory.ini.example
├── site.yaml
├── .gitignore
└── README.md
```

---

## Ansible Implementation

The deployment is organized using Ansible Roles to maintain modularity and reusability.

### 1. Nginx Installation Role

**Role:** `nginx-install`

Responsibilities:

- Updates the APT package repository.
- Installs Nginx.
- Enables and starts the Nginx service.
- Configures the Nginx virtual host using a Jinja2 template.
- Enables the website configuration.
- Removes the default Nginx configuration.
- Reloads Nginx when configuration changes.

### 2. Website Deployment Role

**Role:** `website-role`

Responsibilities:

- Creates the website root directory.
- Copies HTML, CSS, JavaScript, and image files to the Managed Node.
- Sets appropriate file ownership and permissions.
- Restarts Nginx when website files change.

## Nginx Configuration

A Jinja2 template is used to generate the Nginx configuration dynamically.

The configuration uses variables such as:

- `website_root`
- `website_port`
- `website_domain`

This makes the configuration easier to customize and reuse.

---

## Deployment Instructions

### Prerequisites

- AWS account
- Terraform installed (for infrastructure provisioning)
- Ansible installed on the Control Node
- SSH access to the Managed Node
- Git installed

### Step 1: Clone the Repository

```bash
git clone https://github.com/Afnan3311/Barcelona-Website-Deployment.git

cd Barcelona-Website-Deployment
```

### Step 2: Configure Ansible Inventory

Create your inventory file using the example:

```bash
cp inventory.ini.example inventory.ini
```

Update the inventory with your Managed Node's public IP address and SSH private key path.

### Step 3: Test the Connection

```bash
ansible -i inventory.ini webservers -m ping
```

### Step 4: Check Playbook Syntax

```bash
ansible-playbook -i inventory.ini --syntax-check site.yaml
```

### Step 5: Deploy the Website

```bash
ansible-playbook -i inventory.ini site.yaml
```

After successful execution, access the website using:

```text
http://YOUR_MANAGED_NODE_PUBLIC_IP
```

---

## Project Screenshots

### 1. Terraform Infrastructure Provisioning

![Terraform Output](Screenshots/terraform_output/Terraform_output.png)

### 2. AWS EC2 Infrastructure

![Control Node and Managed Node](Screenshots/AWS/Control%20Node%20And%20Manager%20Node.png)

### 3. Ansible Deployment Execution

![Ansible Execution](Screenshots/Ansible_output/Ansible_execution.png)

![Ansible Execution Details](Screenshots/Ansible_output/Ansible_execution1.png)

### 4. Ansible Role Structure

![Ansible Folder Structure](Screenshots/Ansible_output/Ansible_folder_structure.png)

### 5. Nginx Service Status

![Nginx Running](Screenshots/Ansible_output/Nginx_running.png)

### 6. Deployed Website

![Barcelona Golden Era Website](Screenshots/website/Website.png)

---

## Key Learnings

- Infrastructure provisioning using Terraform.
- Managing AWS EC2 instances.
- Working with Ansible Control Node and Managed Node architecture.
- Creating and organizing reusable Ansible Roles.
- Using Jinja2 templates for dynamic configuration.
- Automating Nginx installation and configuration.
- Deploying static websites using Ansible.
- Managing project source code using Git and GitHub.

## Future Improvements

- Configure HTTPS using SSL/TLS.
- Connect a custom domain.
- Implement CI/CD automation using Jenkins.
- Automate infrastructure and website deployment workflows.

---

## Author

**Mohammed Afnan K A**

- GitHub: [Afnan3311](https://github.com/Afnan3311)
- LinkedIn: [Mohammed Afnan](https://linkedin.com/in/mohammed-afnan04)

---

*Built as a hands-on project to strengthen practical DevOps, Linux, AWS, Terraform, and Ansible skills.*
