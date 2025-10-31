Multi-Server Web Deployment on Azure using Terraform and Ansible

This project demonstrates how to provision infrastructure on Microsoft Azure using Terraform and then configure and deploy a static website across multiple virtual machines using Ansible.

The setup installs Nginx on four Ubuntu servers and deploys a static index.html page to each machine using a multi-play Ansible playbook.

Objective:

- Provision Azure VMs using Terraform

- Configure servers and deploy web content using Ansible

- Use separate plays for installation and deployment (production-style workflow)

- Validate deployment across all machines

Architecture Overview
Component	Description
Terraform	Creates Azure infrastructure (VNet, NSG, 4 VMs, Public IPs)
Ansible	Installs Nginx and deploys static content
Ubuntu	Server OS
Nginx	Web server
Static HTML	Deployed website content
Project Structure
static-web/
├── inventory.ini         # Ansible hosts file
├── site.yml             # Multi-play Ansible playbook
├── verify.yml           # HTTP verification playbook
├── files/
│   └── index.html       # Website content to deploy
└── terraform/
    └── main.tf          # Terraform configuration for Azure

How to Run:

1. Deploy Infrastructure with Terraform
cd terraform
terraform init
terraform apply


Note the public IP addresses output by Terraform.

2. Configure Ansible Inventory

Example inventory.ini:

[webservers]
<public_ip_1>
<public_ip_2>
<public_ip_3>
<public_ip_4>

[webservers:vars]
ansible_user=azureuser
ansible_ssh_private_key_file=~/.ssh/id_rsa

3. Load SSH Key (if encrypted)
eval $(ssh-agent)
ssh-add ~/.ssh/id_rsa

4. Run Ansible Playbook
ansible-playbook -i inventory.ini site.yml

5. Verify Deployment
ansible-playbook -i inventory.ini verify.yml


or manually:

curl http://<public_ip>

Reflection:

- This project uses multiple plays to separate:

- Infrastructure preparation (installing Nginx)

- Application deployment (copying website files)

- Verification (HTTP checks)

- Separating installation and deployment improves maintainability, simplifies troubleshooting, and allows redeploying content without re-installing software.

Future Improvements:

- Add Azure Load Balancer

- Secure site with HTTPS

- Integrate CI/CD pipeline

- Deploy dynamic web application

Source Reference:

Static HTML content:
https://github.com/pravinmishraaws/Azure-Static-Website
