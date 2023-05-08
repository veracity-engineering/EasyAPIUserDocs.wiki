_### Note_

_### EasyAPI is still in private preview phase._

Contents:
* [How EasyAPI works](https://github.com/veracity-engineering/EasyAPIUserDocs/wiki/Get-started-with-EasyAPI#how-easyapi-works)
* [Connect to data sources](https://github.com/veracity-engineering/EasyAPIUserDocs/wiki/Get-started-with-EasyAPI#connect-to-data-sources)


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