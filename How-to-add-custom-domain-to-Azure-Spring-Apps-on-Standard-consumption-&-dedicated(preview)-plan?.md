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
For more information, see [Add certificate in Container App](https://learn.microsoft.com/en-us/azure/container-apps/custom-domains-certificates).
If you are using a custom domain and certification from third party, you can skip this step. As we may not be able to use the managed certificate for Azure Spring App on Standard consumption & dedicated(preview) plan. We would suggest creating App service custom domain, App Service certificate and configurate it before import to Azure Spring Apps. 

a. create an App Service custom domain. For more details https://learn.microsoft.com/en-us/azure/app-service/manage-custom-dns-buy-domain

<img width="441" alt="image" src="https://github.com/guohao1995/hao-blog/assets/49539832/49cc88fe-0755-452c-af49-b34ebfc9a5bf">

<img width="441" alt="image" src="https://github.com/guohao1995/hao-blog/assets/49539832/1581c3f1-8c5f-4041-9b19-61588a0c9388">

b. Create an azure app service certificate and configurate it. https://learn.microsoft.com/en-us/azure/app-service/configure-ssl-app-service-certificate?tabs=portal

<img width="605" alt="image" src="https://github.com/guohao1995/hao-blog/assets/49539832/136a8d70-e3c2-4107-acb7-4fc582ff076e">

c. Export the certificate. You can export the certificate as a PFX file in Azure Portal.

<img width="1153" alt="image" src="https://github.com/guohao1995/hao-blog/assets/49539832/e06cc2a0-6072-4985-bb8c-4b60a3218790">

<img width="648" alt="image" src="https://github.com/guohao1995/hao-blog/assets/49539832/41d9b801-df18-405b-aee8-89b7ed250a17">

You can setup a password when export App Service Certificate by following the instructions in [Export App Service Certificate and set up a password (microsoft.com)](https://techcommunity.microsoft.com/t5/apps-on-azure-blog/export-app-service-certificate-and-set-up-a-password/ba-p/3731559)

## 3. Import and configurated the certificate
Please navigate to the Container App Environment we created previously in Azure Portal, add the certificated with password which we exported in Step 2 or from third party as shown below.

<img width="1161" alt="image" src="https://github.com/guohao1995/hao-blog/assets/49539832/b769e354-8829-4978-9a1f-6ee1be1c1c4b">

If you did not set up password in Step 2, we can use Azure CLI to import this certificate. Here is a sample command for uploading a certificate for Container App Environment. For more details, please refer to [az containerapp env certificate | Microsoft Learn](https://learn.microsoft.com/en-us/cli/azure/containerapp/env/certificate?view=azure-cli-latest#az-containerapp-env-certificate-upload).

`az containerapp env certificate upload -g MyResourceGroup --name MyEnvironment --certificate-file MyFilepath`

Once validation and add succeeds, please use the DNS provider that is hosting your domain, create DNS records based on the Hostname record type you selected using the values shown in the Domain validation section. The records point the domain to your container app and verify that you own it. For the App Service custom domain, we can check the DNS zone resource in the same resource group with App Service Domain. [Custom domain names and certificates in Azure Container Apps | Microsoft Learn](https://learn.microsoft.com/en-us/azure/container-apps/custom-domains-certificates#environment)

Now please navigate to the Custom DNS suffix (Preview) in Container Apps environment page as shown below and configurate the DNS records based on the information shown in the Domain validation section.

<img width="839" alt="image" src="https://github.com/guohao1995/hao-blog/assets/49539832/2f7fa49a-bee6-41dd-919d-f9b3c4c144cb">

For the App Service custom domain, we can check the DNS zone resource in the same resource group with App Service Domain. 

<img width="945" alt="image" src="https://github.com/guohao1995/hao-blog/assets/49539832/0a272f76-7c33-4a6b-8e8d-0e04534bbcdc">

<img width="1159" alt="image" src="https://github.com/guohao1995/hao-blog/assets/49539832/fcbe638f-4a50-4bed-afb0-d6c3654c31b0">

## 4. Bind the custom domain to your app
Please navigate to the application of Azure Spring Apps in Azure Portal, if you did not create and deploy your app, please refer to [Quickstart: Build and deploy apps to Azure Spring Apps](https://learn.microsoft.com/en-us/azure/spring-apps/quickstart-deploy-apps) for more details.  we created previously in Azure Portal, add the certificated with password which we exported in Step 2 or from third party as shown below.

<img width="1156" alt="image" src="https://github.com/guohao1995/hao-blog/assets/49539832/202f6900-08f8-4f9b-b543-ca1bd2fb4c73">

After validating and adding the custom domain successfully, we can use the custom domain currently!

<img width="907" alt="image" src="https://github.com/guohao1995/hao-blog/assets/49539832/b811399c-6f28-4508-af9f-5e9f8e66f604">
