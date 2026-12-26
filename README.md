<p align="center">

# 🚀 Azure DevOps CI/CD with Azure Key Vault & Container Registry

<p align="center">
<img src="https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" />
<img src="https://img.shields.io/badge/Azure_DevOps-0078D7?style=for-the-badge&logo=azuredevops&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/CI%2FCD-Implemented-success?style=for-the-badge" />
</p>

<p align="center">

<b>Secure CI/CD Pipeline Implementation using Workload Identity Federation, Azure Key Vault and Azure Container Registry.</b>
</p>

<p align="center">

![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoft-azure&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=for-the-badge&logo=azure-devops&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![YAML](https://img.shields.io/badge/YAML-CB171E?style=for-the-badge&logo=yaml&logoColor=white)

## 📌 Project Overview

This project demonstrates an end-to-end CI/CD integration between Azure DevOps and Microsoft Azure, focusing on secure authentication, centralized secrets management, Docker image creation, and publishing container images to Azure Container Registry (ACR).

The implementation uses **Workload Identity Federation (WIF)** to establish secure Azure DevOps service connections without maintaining long-lived client secrets.

## 🎯 Project Objectives

- Configure Azure infrastructure using Azure Portal.
- Implement Azure Container Registry for Docker image storage.
- Configure Azure Key Vault for centralized secrets management.
- Implement Azure RBAC for access control.
- Establish secure Azure DevOps service connections using Workload Identity Federation.
- Integrate Key Vault with Azure Pipelines.
- Automate Docker image build and push operations using YAML pipelines.
- Apply resource cleanup practices to minimize unnecessary cloud costs.

## 🏗️ Architecture

```text
                Azure DevOps
                     |
                     |
              Azure Repos
                     |
             azure-pipelines.yml
                     |
                     v
             Azure DevOps Pipeline
                     |
          +----------+----------+
          |                     |
          v                     v
   Azure Key Vault        Azure Container
          |                Registry (ACR)
          |                     |
   Retrieve Secret         Build & Push
          |                     |
          v                     v
    Secret Available       Docker Image
    to Pipeline            contoso-app
```

### Authentication Flow

```text
Azure DevOps
     |
     v
Workload Identity Federation
     |
     v
Microsoft Entra ID
     |
     v
Azure Resource Access
     |
     +---- Azure Key Vault
     |
     +---- Azure Container Registry
```

## 🛠️ Technology Stack

| Technology | Purpose |
| :--- | :--- |
| **Microsoft Azure** | Cloud infrastructure |
| **Azure DevOps** | CI/CD automation |
| **Azure Container Registry** | Docker image storage |
| **Azure Key Vault** | Secrets management |
| **Microsoft Entra ID** | Identity and authentication |
| **Workload Identity Federation** | Secretless authentication |
| **Azure RBAC** | Access management |
| **Docker** | Container image creation |
| **YAML** | Pipeline configuration |
| **PowerShell** | Pipeline verification |

## ☁️ Azure Resources Configuration

| Resource | Configuration |
| :--- | :--- |
| **Resource Group** | `rg-contoso-devops-lab` |
| **Region** | Central India |
| **Azure Container Registry** | `acrcontosolab<yourname>` |
| **ACR SKU** | Basic |
| **ACR Permission Mode** | RBAC Registry Permissions |
| **Azure Key Vault** | `kv-ctslab-ar` |
| **Soft Delete Retention** | 7 Days |
| **Key Vault Permission Model** | Azure RBAC |

> **Note:** The lab resources were deleted after successful implementation to avoid unnecessary ongoing cloud charges.

## 🔐 Azure RBAC Configuration

The following roles were configured:

| Identity | Role | Scope |
| :--- | :--- | :--- |
| Azure user | Key Vault Secrets Officer | Key Vault |
| `sc-azure-dev` identity | Key Vault Secrets User | Key Vault |
| `sc-acr-dev` identity | Appropriate ACR push permission | Container Registry |

The required ACR push permission depends on the registry's RBAC permission model.

## 🔗 Azure DevOps Service Connections

Two service connections were configured:

1. **`sc-azure-dev`**
   - **Type:** Azure Resource Manager
   - **Authentication:** Workload Identity Federation
   - **Scope:** Lab Resource Group
   - **Purpose:** Azure resource access and Key Vault integration.

2. **`sc-acr-dev`**
   - **Type:** Docker Registry
   - **Registry:** Azure Container Registry
   - **Authentication:** Workload Identity Federation
   - **Purpose:** Docker image build and push operations.

## 📂 Project Structure

```text
azure-devops-acr-keyvault-lab/
│
├── Dockerfile
├── index.html
├── azure-pipelines.yml
└── README.md
```

## 🐳 Dockerfile

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

## ⚙️ Azure Pipeline Configuration

The pipeline performs the following operations:
1. Retrieves secrets from Azure Key Vault.
2. Verifies secure secret availability.
3. Builds the Docker image.
4. Pushes the image to Azure Container Registry.
5. Tags the image with the Azure DevOps Build ID and `latest`.

### Pipeline YAML

```yaml
trigger:
- main

pool: AzureLab-Pool

variables:
  imageRepository: 'contoso-app'

steps:

# Retrieve secrets from Key Vault
- task: AzureKeyVault@2
  displayName: 'Get secrets from Key Vault'
  inputs:
    azureSubscription: 'sc-azure-dev'
    KeyVaultName: 'kv-ctslab-ar'
    SecretsFilter: 'dbpassword'
    RunAsPreJob: false

# Verify secret availability
- task: PowerShell@2
  displayName: 'Verify Key Vault secret'
  inputs:
    targetType: 'inline'
    script: |
      if ([string]::IsNullOrEmpty($env:DB_PASSWORD)) {
          Write-Host "Secret retrieval failed"
          exit 1
      }

      Write-Host "SUCCESS: Key Vault secret retrieved."
  env:
    DB_PASSWORD: $(dbpassword)

# Build and push Docker image
- task: Docker@2
  displayName: 'Build and push Docker image'
  inputs:
    command: 'buildAndPush'
    containerRegistry: 'sc-acr-dev'
    repository: '$(imageRepository)'
    Dockerfile: '$(Build.SourcesDirectory)/Dockerfile'
    tags: |
      $(Build.BuildId)
      latest
```

> **Security:** Never print secret values in pipeline logs or commit credentials to source control. The secret name shown above is the final pipeline configuration used in the lab.

## 🔄 CI/CD Workflow

| Step | Operation | Result |
| :---: | :--- | :--- |
| 1 | Code committed to Azure Repos | Pipeline triggered |
| 2 | Azure Key Vault task | Secret retrieved |
| 3 | PowerShell verification | Secret availability verified |
| 4 | Docker build | Container image created |
| 5 | Docker push | Image uploaded to ACR |
| 6 | Image tagging | Build ID and `latest` tags created |

## 🧪 Implementation Results

The following outcomes were successfully verified:
- [x] Azure Resource Group provisioned.
- [x] Azure Container Registry created.
- [x] Azure Key Vault configured.
- [x] Azure RBAC roles assigned.
- [x] Workload Identity Federation configured.
- [x] Azure Resource Manager Service Connection verified.
- [x] ACR Service Connection verified.
- [x] Key Vault secret retrieval successful.
- [x] Docker image built successfully.
- [x] Docker image pushed successfully to ACR.
- [x] Azure resources deleted after completion.

## 🔍 Troubleshooting

### Issue 1: Key Vault secret retrieval
- **Problem:** Pipeline could not retrieve the requested secret.
- **Resolution:**
  - Verified the secret name in Azure Key Vault.
  - Checked secret version and enabled status.
  - Verified the Key Vault Secrets User role assignment.
  - Confirmed the correct service connection identity.

### Issue 2: Secret variable unavailable in Bash
- **Problem:** Bash verification reported an empty environment variable.
- **Resolution:**
  - Verified Azure Key Vault task execution.
  - Investigated pipeline variable mapping.
  - Used PowerShell for secret availability verification.
  - Avoided printing sensitive values in logs.

### Issue 3: Docker image push
- **Validation:**
  - Verified ACR service connection.
  - Checked required registry permissions.
  - Confirmed successful image publishing.

## 💰 Cost Management

The lab used:
- **Azure Container Registry** – Basic SKU.
- **Azure Key Vault** – Standard tier.

After successful validation, the lab Resource Group was deleted to avoid unnecessary ongoing resource charges. Actual charges may vary depending on usage, region, and billing.

## 🔒 Security Best Practices

- Prefer Workload Identity Federation over long-lived client secrets.
- Apply least-privilege RBAC permissions.
- Store sensitive values in Azure Key Vault.
- Never hardcode credentials in YAML files.
- Never expose secrets in pipeline logs.
- Delete unused cloud resources after lab completion.
- Protect service connection access.

## 📚 Official Documentation

- [Azure DevOps Documentation](https://learn.microsoft.com/en-us/azure/devops/)
- [Azure Container Registry](https://learn.microsoft.com/en-us/azure/container-registry/)
- [Azure Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/)
- [Workload Identity Federation](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation)
- [Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/)
- [Docker Documentation](https://docs.docker.com/)

## 👨‍💻 Project Status

**Completed** – Successfully implemented and validated.

This project demonstrates secure Azure DevOps integration with Azure services, automated Docker image publishing, centralized secrets management, and identity-based authentication.

⭐ *If you find this project useful, feel free to explore the repository and connect!*

`#Azure` `#AzureDevOps` `#DevOps` `#Docker` `#AzureKeyVault` `#ACR` `#CICD` `#CloudComputing` `#WorkloadIdentityFederation`
<p align="center">
<img src="https://img.shields.io/badge/Project-Completed-success?style=for-the-badge" />
<img src="https://img.shields.io/badge/Pipeline-Successful-brightgreen?style=for-the-badge" />
<img src="https://img.shields.io/badge/Resources-Cleaned%20Up-blue?style=for-the-badge" />
</p>

Successfully implemented and validated an Azure DevOps CI/CD workflow integrating secure identity federation, centralized secrets management and automated Docker image publishing.

<p align="center">
<b>Built with Azure ☁️ | Automated with DevOps 🚀 | Secured with WIF 🔐</b>
</p>

⭐ If you find this project useful, feel free to star the repository!</p>
