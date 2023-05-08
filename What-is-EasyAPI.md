**EasyAPI** is a collection of software services, apps, and connectors that work together to turn your source data into modern APIs which is ready to share or sell to your partners or customers. Your data could be a stored in various format and storage, through the connector of **EasyAPI**, you can quickly connect to them and **EasyAPI** can parse/fetch the data schema to help you easily define your API in a user-friendly web interface.  You are not required to have programming capability to create or maintain the APIs. **EasyAPI** can help you to save tremendous amount of time and cost to create APIs so that you can have better chance to quickly experiment your new idea or response to new business opportunities faster than your opponents.

## **The Parts of EasyAPI**
The EasyAPI is consisted of 
- A web app to **design** APIs/generate API codes/images
- Maritime AppCity K8S cluster to **host** APIs
- Veracity API Management to **protect** and **expose** APIs
- Veracity Marketplace to **share** or **sell** APIs
![image](https://user-images.githubusercontent.com/12164432/236751763-bd29df8f-38e1-4a64-a705-74f3bea865d4.png)

## **The Flow of Using EasyAPI**

A common flow of using EasyAPI from API provider view is login the EasyAPI web application and create a new project. After navigating into the project, the first step is to create a data source by providing the connection information. The connector supported by EasyAPI now is only Azure SQL Server, but we have planned to support other commonly used data sources in our roadmap. The second step is to create a folder in the project, the folder represents a logical collection of APIs, for example, a user folder might contain all API endpoints that dealing users, and under the folder you can create APIs. Repeating the above steps, you will gradually create your API endpoints collection. You can in any stage choose generate code to generate the API code and docker images which will be stored in different format and locations. When the docker image is built you can click button to publish to the hosting platform, and within a few click you will have the API deployed to the hosting platform, and get the swagger UI for testing. 

The last step is to make the published API available in the API management portal which is a single entry for APIs for those who wants to explore and subscribe APIs. This step now still needs manual process, please contact system admin for more guidance. We are in progress to integrate with Veracity API management, it will be automated in the near future.

## Hosting Service

EasyAPI now mainly support in deploying the APIs to Maritime AppCity platform, in the future we are also in collaborating with Veracity team and see if there are Veracity Hosting Services to be supported.

EasyAPI now do not support uploading custom docker images or integrating with CI/CD pipeline for hosting, which is not the priority in EasyAPI current stage.