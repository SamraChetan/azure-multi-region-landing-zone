# Azure Multi-Region Landing Zone (India & USA)

[![Terraform](https://img.shields.io/badge/Terraform-%3E%3D1.6-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Azure](https://img.shields.io/badge/Microsoft_Azure-Multi--Region-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

Modular Terraform Infrastructure-as-Code (IaC) implementing an enterprise **Multi-Region (India & USA) 3-Tier Azure Architecture** with **Azure Front Door**, **Application Gateway (WAF)**, **Internal Load Balancer**, **Azure Firewall**, **VPN Gateway**, **Azure Bastion**, **Key Vault**, **Storage Account**, and **Azure Policy**.

## Architecture

```mermaid
graph TD
    Users["Users"] --> AFD["Azure Front Door"]
    AFD --> WAF_IN["App Gateway WAF (India)"]
    AFD --> WAF_US["App Gateway WAF (USA)"]

    subgraph IN["India Region VNet"]
        WAF_IN --> FE_IN["Frontend Subnet (2x VMs + NSG)"]
        FE_IN --> ILB_IN["Internal Load Balancer"]
        ILB_IN --> BE_IN["Backend Subnet (2x VMs + NSG)"]
        BE_IN --> DB_IN["Database Subnet (DB VM + NSG)"]
        BAS_IN["Bastion Subnet"] --> BE_IN
        BAS_IN --> DB_IN
        FW_IN["Azure Firewall"]
        VPN_IN["VPN Gateway"]
        KV_IN["Azure Key Vault"]
        SA_IN["Storage Account"]
    end

    subgraph US["USA Region VNet"]
        WAF_US --> FE_US["Frontend Subnet (2x VMs + NSG)"]
        FE_US --> ILB_US["Internal Load Balancer"]
        ILB_US --> BE_US["Backend Subnet (2x VMs + NSG)"]
        BE_US --> DB_US["Database Subnet (DB VM + NSG)"]
        BAS_US["Bastion Subnet"] --> BE_US
        BAS_US --> DB_US
        FW_US["Azure Firewall"]
        KV_US["Azure Key Vault"]
    end

    Admin["Administrator"] --> BAS_IN
    Admin --> BAS_US
```

## Repository Structure

```text
azure-multi-region-landing-zone/
├── modules/
│   ├── network/        # VNet, Frontend/Backend/Database/Bastion Subnets, NSGs
│   ├── security/       # Azure Firewall, Application Gateway WAF, Key Vault
│   ├── compute/        # Frontend VMs, Backend VMs, Internal LB, Database VM
│   └── global/         # Azure Front Door, VPN Gateway, Storage Account, Policy
├── environments/
│   ├── dev/            # Dev environment root & terraform.tfvars.example
│   ├── uat/            # UAT environment root & terraform.tfvars.example
│   └── prod/           # Prod environment root & terraform.tfvars.example
├── .gitignore
├── LICENSE
└── README.md
```

## Quick Start

```bash
cd environments/prod
cp terraform.tfvars.example terraform.tfvars
terraform init
terraform plan -var-file="terraform.tfvars"
```
