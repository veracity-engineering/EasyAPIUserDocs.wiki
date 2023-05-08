**$\color{red}{\textsf{Note}}$**

**$\color{red}{\textsf{EasyAPI is still in private preview phase.}}$**

Contents:
* [How EasyAPI works](https://github.com/veracity-engineering/EasyAPIUserDocs/wiki/Get-started-with-EasyAPI#how-easyapi-works)
* [Connect to data sources](https://github.com/veracity-engineering/EasyAPIUserDocs/wiki/Get-started-with-EasyAPI#connect-to-data-sources)
* [Create API Endpoints](https://github.com/veracity-engineering/EasyAPIUserDocs/wiki/Get-started-with-EasyAPI#create-api-endpoints)
* [Generate Code and Docker IMage](https://github.com/veracity-engineering/EasyAPIUserDocs/wiki/Get-started-with-EasyAPI#generate-code-and-docker-image)
* [Publish to hosting platform](https://github.com/veracity-engineering/EasyAPIUserDocs/wiki/Get-started-with-EasyAPI#publish-to-hosting-platform)
* [Integrate with API Management](https://github.com/veracity-engineering/EasyAPIUserDocs/wiki/Get-started-with-EasyAPI#integrate-with-api-management)

***

Welcome to the getting started guide for EasyAPI. This tour shows you  how EasyAPI works, what it can do, and how to design and build simple APIs with a few clicks to unleash the power of data through modern API.

For a quick overview of how EasyAPI works and how to use it, you can browse the screens in this guide in just a few minutes. For a more thorough understanding, you can read through each section, perform the steps, and create your own API and publish, share with others.
![image](https://user-images.githubusercontent.com/12164432/236752286-7f1cc6f6-f416-4343-bf48-00c31b15fdce.png)

The above screenshot illustrates EasyAPI web application layout, it is consisted of 4 sub pages

* Home (1): it is the landing page when you login EasyAPI, in the page there're 2 sections, the top section is 'My Projects'(6), it lists the latest 4 projects you recently visited; and the bottom section shows 'Statistics' (7) of your current deployed APIs, the number of API sets, number of running API sets, number of Failed API sets, and number of stopped API sets.
* My Projects (2): lists all the projects that you have access to, including the projects created by you, or projects that shared to you, in the sub page of it,  you can also create and design APIs.
* Published APIs (3): lists all the API sets that you have published to hosting platform, you can track their status and manage the operation status of them. 
* Administration (4): it is only visiablefor EasyAPI admins, manage the user who can access EasyAPI and their roles and privilege.  

On the right side of the header of the screen, there is also a switch button (5), it is visible when you are admin of EasyAPI, allows you to turn on/off admin view

* when it is turned on,  you can access all projects in EasyAPI instance
* when it is turned off, you can only access projects you have access to like normal user.

## How EasyAPI works

With EasyAPI, you can:

1. Create data source connection, and connect to the data. Now EasyAPI does not support data transformation, so each API Endpoint can only use one data source.
1. EasyAPI will get the metadata of the source data, you can use it to design the API in a visualized way. When using Azure SQL DB as source, you can also use advanced SQL Script mode to join multiple tables/views and transform data using SQL Query. Another interesting useful feature 'Row Level Security' is also included in the SQL Script mode.
1. Generating the API code, you can download the OpenAPI specification and source code to you local for further improvement, using EasyAPI as a initializer of creating API project. 
1. Generating the docker image and stored in a secured image registry
1. Publishing the docker image of the API set to the hosting platform in a few click
1. Manage the lifecycle for your API sets




EasyAPI starts with data sharing Restful APIs, it simplifies the API design, creating and hosting process. You can quickly make an API online in a few minutes and grant customer access to the APIs, tremendously reduce the lead time to market for your idea, lower the barrier for data owner create value of data and decline the experiments cost.

Let's get started!

## Connect to data sources

After create the project, it will brings you to data source page automatically.

By click the '**+New data source**' button you can start to create the data source.

![image](https://user-images.githubusercontent.com/12164432/236752937-bd4bd483-1138-4553-9748-d872795ebc52.png)

In the new pop-up window start to define the data source, choose the data source type, and click '**Next**' button

![image](https://user-images.githubusercontent.com/12164432/236752988-8052aef8-6025-4e76-935f-513ebbdcb962.png)

In the new window, please enter the data source information, after the mandatory fields are input, click the '**Test**' button to verify the connection

![image](https://user-images.githubusercontent.com/12164432/236753041-364c4efa-5c7b-4b22-83fa-a306ec1d422d.png)

When the validation is finished, click '**Save**' button to save the connection. This connection could be reused in multiple API endpoints in the project.

## Create API Endpoints

Go back to the **API List** (1), and click the '**New Folder**' (2) button to create a new Folder, input **Folder Name** and **Description**, and click '**Save**' button. In the new folder, click '**+**' (3) to create new API endpoint

![image](https://user-images.githubusercontent.com/12164432/236753716-ea6cd386-582f-4cb0-bf0e-0b5eff9bc460.png)

In the new Edit API endpoint window, the **Select Folder** box is prefilled based on the folder you choose in previous step, and then you need to enter the **API Name**, **Router**, please be noticed the Router should start with '/', and it will be part  of the final API URL. 

You then need to select the data source, pick one of data source you defined in previous step in the **Select database**, in a few seconds you will see the **Table/View** contents available for select, before that, think about your use case, we provide 2 mode for designing the APIs, **Wizard Mode** and **Script Mode** (4). Wizard Mode is to deal with simple API cases, if your source data for API is only in one table/view, and not require some advanced features, we recommend you to start with this. Script Mode requires some SQL scripting skills, and it provides  you a chance to bring your complex SQL in the the API design, in addition we provide RLS feature . For this tutorial, we will start with **Wizard Mode**, and **Script Mode** will be explained in Script Mode and Row Level Security.

In the **Tables/Views**, you will see all the tables or views that your user account has access to visit, choose one as source data, and click '**Next**' button.

![image](https://user-images.githubusercontent.com/12164432/236754186-712e935a-1dcd-4e89-8f59-bd9e21f10b26.png)

You will now see the metadata of the selected source data

* **Field Name**: the column name
* **Type**: data type of the column
* **Request field** (1): when you select the field, you need to provide it as input parameter when you call the API, it is like 'where customerid = <input customerid>'.
* **Is multiple** (2): it should be only selected for the fields that be chosen as requested field, this flag tells program if the input parameter should support multiple values, when it is selected, it is like 'where customerid in ( <input customerid1>, <input customerid2>...)'.
* **Response field**(3): when you select the fields, it will be in the response data schema when you call the API.
* **Order field**: you can define the response data's order, only apply it on the fields that selected as response fields.
* **Alias**: you can give an alias for the response field name if you like 
* **Description**: you can write some business description of the fields, will be visible in the Swagger.

![image](https://user-images.githubusercontent.com/12164432/236754428-38443f52-712b-4b58-a73b-a8910dd9ce36.png)

You can also choose if **enable the pagination** (4), if you tick the box, it will add 2 request parameter for the API, **Page Number** and **Page Size**.

Click the **Preview **(5), give a try, if it works as expected, go back and click the **Save **(6) button the save the API design.

![image](https://user-images.githubusercontent.com/12164432/236754542-a6a72790-5936-4548-89af-49e9d5010b14.png)

Now you have created your first API endpoint!

## Generate Code and Docker Image

You can generate API code and image at any time, now you have you first API, let's try to generate code and image.

Go back to the **API List**, and you can click the '**Generate Code**' button to start.

![image](https://user-images.githubusercontent.com/12164432/236754945-69c61cf0-a300-44f9-b4c6-bf048d8c9095.png)

In the pop-up window, choose the** Support Type**, we now only support ASP.Net Core, we are in progress of upgrading it to newer version, and also consider other type, like NodeJS in the future. you can also define the **Version **of the code, input the major and minor version number, the last part of version is generated by system using timestamp and sequence number. Click '**OK**' button when you are ready. And it will bring you automatically to the **Generated code** page

![image](https://user-images.githubusercontent.com/12164432/236755060-f78c4d3c-3340-468a-b976-de74ccd29a72.png)

You will see there's a new record in the list, the Generate Status shows **Stated → InProgress → Completed**

![image](https://user-images.githubusercontent.com/12164432/236755143-d5dfc6f1-473d-45e1-b524-469b1bc91a63.png)

![image](https://user-images.githubusercontent.com/12164432/236755184-15bc7e30-4a2d-413d-90a1-fe6ad445f0b7.png)

You can also see, when generated status becomes Completed in the Actions, the '**Download generated code**' and '**Generate docker image**' button will be clickable. You can download the code to your computer and open it with decompression software and you get a project that you can open with Visual Studio.  

![image](https://user-images.githubusercontent.com/12164432/236755256-48f1e065-b426-4545-8505-784d89685adc.png) 
![image](https://user-images.githubusercontent.com/12164432/236755272-9f8993af-ed95-4431-ac3a-ed50927a2b4a.png)

Now let's generate the docker image, it will take a few minutes to generate the docker image and you will see the **Build Status** changes when it is completed. The generated API will be stored in a secured image registry dedicated to EasyAPI.

![image](https://user-images.githubusercontent.com/12164432/236755334-4a2ac1b3-9f48-481c-9c01-c1954e156ad2.png) 
![image](https://user-images.githubusercontent.com/12164432/236755358-486a2815-3fcf-4a6c-940c-cd2dfbedb77b.png) 
![image](https://user-images.githubusercontent.com/12164432/236755378-6857bc59-3be1-437d-be9c-dc6fe91f62c5.png) 
![image](https://user-images.githubusercontent.com/12164432/236755404-e9e76ebb-ea6c-414d-9322-5466e7d740c5.png)

## Publish to hosting platform

Now after build image successfully, you can publish it to the hosting platform by click the '**Publish**' button.

![image](https://user-images.githubusercontent.com/12164432/236755558-d3e1ae65-b0a9-4c0a-8b7f-4e62fce55c19.png)

In the new pop-up window, you need to define the **API set** name and click '**Next Step**' button.

The API set name should be a unique name in the system and the length of the name is limited to 18 characters (Single-Byte)

![image](https://user-images.githubusercontent.com/12164432/236755622-7192629a-38b0-44e5-92f6-7e16c59f25e9.png)

The next step, you will need to register necessary API and Swagger UI's app id in the Veracity identity, click the '**+ New**' button, it will take some time, and when it is succeeded, you will see the variables returned from Veracity Identity. And now you can choose '**Save & Publish**'

![image](https://user-images.githubusercontent.com/12164432/236755705-a0e43b12-771f-4858-aa91-d42f7909ab8a.png)

In the Published API page, you can see a new record, and the status will be updated to '**Running**' when it is deployed successfully.

![image](https://user-images.githubusercontent.com/12164432/236755756-55395df7-80cf-4cfa-8132-ccb59b36e75e.png)

Click the View button, you can see more details about the published API sets, and you can click the swagger UI to try out.

![image](https://user-images.githubusercontent.com/12164432/236755821-c65662b3-c999-4e2f-86d2-0c83803d5c6b.png)

In the bottom, you can also control the API to be stop, or start, you can also choose to use different version of code to republish this API set.

Now you have you first API up and running!

## Integrate with API Management

This is now a manual step, please contact EasyAPI product owner or system admin to assist you in making the API sets available in API Management Portal.



