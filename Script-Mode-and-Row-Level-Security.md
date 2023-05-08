**$\color{red}{\textsf{Note}}$**

**$\color{red}{\textsf{EasyAPI is still in private preview phase.}}$**

In this article

* [How to Start the Script Mode](https://github.com/veracity-engineering/EasyAPIUserDocs/wiki/Script-Mode-and-Row-Level-Security#how-to-start-the-script-mode)
* [Use Request Parameter](https://github.com/veracity-engineering/EasyAPIUserDocs/wiki/Script-Mode-and-Row-Level-Security#use-request-parameter)
* [Define Row-level security when designing API](https://github.com/veracity-engineering/EasyAPIUserDocs/wiki/Script-Mode-and-Row-Level-Security#define-row-level-security-when-designing-api)
* [Bind User and RLS group](https://github.com/veracity-engineering/EasyAPIUserDocs/wiki/Script-Mode-and-Row-Level-Security#bind-user-and-rls-group)

Script Mode is valid when the data source is Azure SQL Database. Unlike the Wizard mode, Script Mode is an advanced mode, the user of script mode should have basic SQL query capability.  In the Script Mode, user can write complicated SQL Query to join different tables/views and transform/aggregate in different ways, the result could be used as the output of the API. 

**Note. The Script Mode now only support query, DML/DDL commands like Insert, Update, Delete, Create, Alter, Drop, Exec, Truncate, etc. are not allowed in Script Mode.**

## How to Start the Script Mode

The Script Mode could be started when you design the API endpoint, selecting the radio button for Script Mode will bring you to the Script Mode interface.

![image](https://user-images.githubusercontent.com/12164432/236771078-b058586c-856c-4a98-8ac1-853d6022d69b.png)

Unlike Wizard Mode, you will not see the schema of the table ( you don't need to select a single table/view), instead, you will see

1. A script input box, here is where you edit your SQL query, the reserved key words of SQL query will be highlighted
1. Check box for request parameter, you need to define the request parameter, we will introduce how to use it in below sections
1. Check box for Row-Level Security, the Row-Level Security is now available only for Script Mode as an advanced feature, we will also introduce how to use it in below sections

Here you can try to type in a simple query in the script input box, use the preview to test if it works.

![image](https://user-images.githubusercontent.com/12164432/236771158-722be300-6cd6-4806-bdcb-e5dff4828a4d.png)

You can also test some query with join and aggregation like

![image](https://user-images.githubusercontent.com/12164432/236771211-fdee3d5a-fdd4-4c1a-b65a-2e1f23eafd0a.png)

## Use Request Parameter

The request parameter in script mode is defined in following steps.

Tick the box of '**Request parameter**', and you need to define the request parameter name and its data type, and also write the SQL WHERE clause like below

![image](https://user-images.githubusercontent.com/12164432/236771300-261598aa-0d52-42e6-8e03-a86ec71e9447.png)

**Note. Please always assign a name to a column, for example the aggregated columns, the query might fail if the column has not a name.**

You can now use '**Preview**' to check if the query works as expected.

![image](https://user-images.githubusercontent.com/12164432/236771407-70e2a4f4-789d-424a-ba6f-5481d6eeb0b8.png)

Click the '**Save**' button to save the API design. 

If you want the the request parameter support multiple values, please click the check box of '**Multiple value**s'(1). You can also add or remove request parameters by click the '**add**'(2) or '**remove**'(3) button

![image](https://user-images.githubusercontent.com/12164432/236773168-71de0701-9bdb-4487-ae1a-3d86ad5a1bc9.png)

Now you have the API designed using Script Mode!

## Define Row-level security when designing API

What is Row-level security in EasyAPI? Row-level security in EasyAPI can be used to restrict data access for given users. RLS groups is defined when designing the API, it restricts data access at the row level, and you can bind the user to the RLS group in operation phase. 

Let's see how it works.  

We need to understand the business scenario and source data.  In the sample data below, we have calculated sells quantity and amount for customer company, and we need to share these data to customers by API. We don't want to create APIs for each of customer, and we don't want to create an API using company name as request parameter, because that has the risk of leak the data as long as you know the company name, it is not secured.  Thus, the idea is we should know who is calling this API and only returns the records that he or his system have access.  

We now want to share the data to the company 'Bulk Discount Store'.

![image](https://user-images.githubusercontent.com/12164432/236773281-42cf0a00-43c9-4920-9799-dcce792f487c.png)

To achieve this, you need to create '**RLS group**' first

![image](https://user-images.githubusercontent.com/12164432/236773341-8c4f10b6-c69f-4e84-914f-609b2614c0da.png)

Then we go back to this API design window

1. Click the check box of '**Row-Level Security**'
1. Choose the RLS group you created in the drop box 
1. Choose the table name 
1. Choose the column name 
1. Choose the operator
1. Type in the company name

You can see it added an SQL parts '**AND $UserGroup('RLSG_Bulk_Discount_Store')**' into the script in the end.

![image](https://user-images.githubusercontent.com/12164432/236773465-31958b9b-9480-4719-8c1e-5d17c552ead0.png)

Now you need to adjust the SQL parts in the script to the right place in the query. This part should be part of WHERE clause in this scenario, but since we don't have WHERE clause in previous sample, we need to manual add the '**WHERE**', and because we don't have other where conditions, the '**AND**' could removed from the generated SQL parts. Then you will get a query like below.

![image](https://user-images.githubusercontent.com/12164432/236773744-17a84ca3-8b7e-4a7e-8e52-25756a24c831.png)

Now you can click '**Preview**' button to validate if it works well. In the Preview & Test window you can see the option of RLS Group, it is to simulate the case if you are in the group or now, choose the group in the drop box makes system assumes you are already in the group (because now you have not defined users in the group yet)

![image](https://user-images.githubusercontent.com/12164432/236773813-773a84a8-e748-4c4a-819e-a68ea8314ff7.png)

And click the '**Test**' button, you will see it returns the record for 'Bulk Discount Store'

![image](https://user-images.githubusercontent.com/12164432/236773878-a8c2b2f4-d77f-427f-a4c4-cd732380b52f.png)


If you remove the group and run the test, it should return empty result

![image](https://user-images.githubusercontent.com/12164432/236773919-91c373b9-e7b2-477f-874e-5100ab8d7508.png)


It means you have successfully implemented RLS group in API design. 

Now let's generate code and image, publish it to the host platform.

## Bind User and RLS group

We have designed RLS group in the API, and we now need to bind the user with group, here the user could be a real user or a client id as long as it is registered as valid user in Veracity Identity. 

Separating the RLS group definition and user binding could help separating the responsibility of API designer and API operator. The users could be bind into groups without republish the API sets, reduce the downtime of APIs.

The RLS groups could be managed in API sets list, click the down arrow button on the right of '**View**' button, choose '**View RLS groups**'.

![image](https://user-images.githubusercontent.com/12164432/236774031-73c8e311-21e7-42ea-abf9-77a6299fda23.png)


You now shall see the list of RLS group in the new window, click the 'Edit' button to manage the users of the group

![image](https://user-images.githubusercontent.com/12164432/236774093-10f4af0c-1614-4a6e-9395-3815e1491db4.png)


In the new window, you can see the user list of users and several buttons 

* **New User**: add single new user or client id by providing the user email or client id
* **Group Update**: allow you to add users from other API sets' RLS groups where you have access to
* **Upload Users**: upload a txt file with a list of users, one row per user email/client id. You are allowed to upload maximum 30 users in a batch for now.
* **Download**: download the current users as a txt file into your local environment

![image](https://user-images.githubusercontent.com/12164432/236774277-bdcb4787-1bc0-44ca-943c-053a30a55177.png)


_NB. The action here will also result in adding new users (client) into EasyAPI user list. And user/client should still subscribe the API through API management to pass the authentication. The RLS group for API is only for authorization._

_After we manage the integration with APIM, we will implement authentication level access management in EasyAPI, but we are not there yet._