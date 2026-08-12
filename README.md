# azure-bicep-infrastructure

Infrastructure as Code on Microsoft Azure using Bicep — AZ-104 practice project

## Overview

This project demonstrates deploying Azure infrastructure using **Bicep**, Microsoft's Infrastructure as Code (IaC) language, instead of manually clicking through the Azure Portal. It builds on the concepts from a portal-based project by automating and codifying the same kind of secure networking setup.

## Architecture

- **Resource Group**: `rg-bicep-project`
- **Storage Account**: Standard_LRS storage account, deployed via Bicep, with public blob access disabled and TLS 1.2 enforced
- **Network Security Group**: `nsg-bicep-project` — RDP (port 3389) access restricted to a single trusted IP address, defined as a deployment parameter
- **Virtual Network**: `vnet-bicep-project` with a dedicated subnet (`subnet-web`), linked to the NSG

## Skills Demonstrated

- Writing Infrastructure as Code using Bicep
- Installing and configuring Azure CLI and Bicep CLI (via Homebrew)
- Authenticating to Azure via CLI (`az login`)
- Parameterizing deployments (e.g., dynamically passing in a trusted IP address)
- Deploying multi-resource templates (`az deployment group create`)
- Applying secure-by-default networking principles in code (NSG rules, TLS enforcement, disabled public blob access)
- Managing Azure resources repeatably and consistently through code rather than manual portal steps

## How It Works

1. Resources are defined declaratively in [`main.bicep`](./main.bicep)
2. The deployment is triggered via Azure CLI:
   ```bash
   az deployment group create \
     --resource-group rg-bicep-project \
     --template-file main.bicep \
     --parameters myIpAddress=<your-ip>/32
   ```
3. Azure Resource Manager reads the Bicep file and provisions all defined resources in a single, repeatable deployment

## Screenshots

*(Add your screenshot here, e.g.:)*

![Resource Group Overview](resource-group-overview.png)

## Notes

This project was built using Azure CLI and Bicep on macOS, with all resources provisioned via command-line deployment rather than the Azure Portal — reflecting real-world Infrastructure as Code practices used by cloud administrators.
