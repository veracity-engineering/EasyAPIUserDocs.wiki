**$\color{red}{\textsf{Note}}$**

**$\color{red}{\textsf{EasyAPI is still in private preview phase.}}$**

In this article

* [How to Start the Script Mode]()
* [Use Request Parameter]()
* [Define Row-level security when designing API]()
* [Bind User and RLS group]()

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
