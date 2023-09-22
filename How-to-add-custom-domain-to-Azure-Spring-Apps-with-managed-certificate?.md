This article shows you steps of how to add custom domain to Azure Spring Apps by using managed certificate. For adding custom domain to Azure Spring Apps with a private certificate on Standard or Enterprise plan，please refer to documentation [here](https://learn.microsoft.com/en-us/azure/spring-apps/how-to-custom-domain?tabs=Azure-portal). 

### Introduction
Azure Spring App has multiple hosting options and plans: Basic, Standard, Enterprise, and Standard consumption & dedicated(preview). Currently, Managed Certificate (Preview) feature is not supported in all Azure Spring Apps service plan yet. However, we still can add custom domain with managed certificate in Azure Spring Apps hosting on Standard consumption & dedicated(preview) plan.
<img width="922" alt="image" src="https://github.com/guohao1995/hao-blog/assets/49539832/bcee9ca1-425a-4e2c-829f-52ed94cba8a8">

In the Standard consumption and dedicated plan, all your applications share the same virtual network in the same Azure Container Apps environment which will allow managed certificate configuration. The following diagram shows the architecture of a virtual network in Azure Spring Apps:

> > <img width="594" alt="image" src="https://github.com/guohao1995/hao-blog/assets/49539832/d9876eb1-1b6b-4f1d-a8b9-f1be92d71c05">


