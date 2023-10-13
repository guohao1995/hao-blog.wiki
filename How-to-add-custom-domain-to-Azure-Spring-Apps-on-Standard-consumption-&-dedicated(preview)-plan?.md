This article shows you steps of how to add custom domain to Azure Spring Apps hosting on Standard consumption & dedicated(preview) plan. For adding custom domain to Azure Spring Apps with a private certificate on Standard or Enterprise plan，please refer to documentation [here](https://learn.microsoft.com/en-us/azure/spring-apps/how-to-custom-domain?tabs=Azure-portal). 

# Introduction
Azure Spring App has multiple hosting options and plans: Basic, Standard, Enterprise, and Standard consumption & dedicated(preview). Currently, Managed Certificate (Preview) feature is not supported in all Azure Spring Apps service plan yet. However, we still can add custom domain with managed certificate in Azure Spring Apps hosting on Standard consumption & dedicated(preview) plan.
<img width="922" alt="image" src="https://github.com/guohao1995/hao-blog/assets/49539832/bcee9ca1-425a-4e2c-829f-52ed94cba8a8">

In the Standard consumption and dedicated plan, all your applications share the same virtual network in the same Azure Container Apps environment which will allow managed certificate configuration. For more details, please refer to [here](https://learn.microsoft.com/en-us/azure/spring-apps/overview#standard-consumption-and-dedicated-plan). The following diagram shows the architecture of a virtual network in Azure Spring Apps:

<img width="594" alt="image" src="https://github.com/guohao1995/hao-blog/assets/49539832/d9876eb1-1b6b-4f1d-a8b9-f1be92d71c05">

# Prerequisites
* An Azure subscription. If you don't have a subscription, create a [free account](https://azure.microsoft.com/free/) before you begin.
* [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)
* An Azure Spring Apps Standard consumption and dedicated plan service instance. For more information, see [Quickstart: Provision an Azure Spring Apps Standard consumption and dedicated plan service instance](https://learn.microsoft.com/en-us/azure/spring-apps/quickstart-provision-standard-consumption-service-instance).
* A Spring app deployed to Azure Spring Apps. For more information, see [Quickstart: Build and deploy apps to Azure Spring Apps](https://learn.microsoft.com/en-us/azure/spring-apps/quickstart-deploy-apps).
* A domain name registered in the DNS registry as provided by a web hosting or domain provider.
* A certificate resource created under an Azure Container Apps environment. For more information, see [Add certificate in Container App](https://learn.microsoft.com/en-us/azure/container-apps/custom-domains-certificates).

# Configuration steps
## 1. Create and deploy to Azure Spring Apps resource in Standard consumption and dedicated plan service plan. 
Build and deploy apps to an Azure Spring Apps resource in Standard consumption and dedicated plan service plan. For more details, see [Quickstart: Provision an Azure Spring Apps Standard consumption and dedicated plan service instance](https://learn.microsoft.com/en-us/azure/spring-apps/quickstart-provision-standard-consumption-service-instance) and [Quickstart: Build and deploy apps to Azure Spring Apps](https://learn.microsoft.com/en-us/azure/spring-apps/quickstart-deploy-apps).

<img width="409" alt="image" src="https://github.com/guohao1995/hao-blog/assets/49539832/897cd3f0-ceba-4321-a964-c0eee3e131b9">

<img width="424" alt="image" src="https://github.com/guohao1995/hao-blog/assets/49539832/3db88b7e-910d-4cd3-be9f-7474dbc6afad">

## 2. Register a domain name and create a managed certificate
If you already have a custom domain and certificated exported as .pfx file from third party, you can skip this step. For more information, see [Add certificate in Container App](https://learn.microsoft.com/en-us/azure/container-apps/custom-domains-certificates).

<img width="441" alt="image" src="https://github.com/guohao1995/hao-blog/assets/49539832/49cc88fe-0755-452c-af49-b34ebfc9a5bf">

Configurate the certificate and create a key vault. For more details, please refer to [here](https://learn.microsoft.com/en-us/azure/app-service/configure-ssl-app-service-certificate?tabs=portal#store-certificate-in-azure-key-vault) <img width="1153" alt="image" src="https://github.com/guohao1995/hao-blog/assets/49539832/fd6cf3cc-2545-41ce-9284-94041329b79d">

<img width="441" alt="image" src="https://github.com/guohao1995/hao-blog/assets/49539832/1581c3f1-8c5f-4041-9b19-61588a0c9388">

<img width="1145" alt="image" src="https://github.com/guohao1995/hao-blog/assets/49539832/756fb517-84c9-4b93-81a5-99ce4716d867">

## 3. Export the certificate and configurated under Azure Container Apps environment

## 3. Import the certificate and configurated under Azure Container Apps environment
For more information, see [Add certificate in Container App](https://learn.microsoft.com/en-us/azure/container-apps/custom-domains-certificates).
Please use Azure CLI to upload the certificate, for more details, please refer to [az containerapp env certificate | Microsoft Learn](https://learn.microsoft.com/en-us/cli/azure/containerapp/env/certificate?view=azure-cli-latest#az-containerapp-env-certificate-upload(containerapp))
`az containerapp env certificate upload -g MyResourceGroup --name MyEnvironment --certificate-file MyFilepath`
Please refer to the wiki of [export the certificate with password](https://techcommunity.microsoft.com/t5/apps-on-azure-blog/export-app-service-certificate-and-set-up-a-password/ba-p/3731559) and configurated under Azure Container Apps environment
<img width="930" alt="image" src="https://github.com/guohao1995/hao-blog/assets/49539832/3c971751-cff7-4820-91c6-c12312613210">

## 4. Bind the custom domain to your app
