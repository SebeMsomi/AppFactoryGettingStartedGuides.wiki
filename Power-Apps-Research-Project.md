## Table of Content
1. Downloading PowerApps to a mobile phone
2. IDE environment for a Power App
3. Database connection configuration
4. Displaying data to a Power App

## Downloading PowerApps to a mobile phone
Download the PowerApps app from the App Store then sign in to PowerApps and you will see all the PowerApps apps built for and shared with you.

## IDE environment for a Power App
An environment is a space to store, manage, and share your organization's business data, apps, and flows. It also serves as a container to separate apps that might have different roles, security requirements, or target audiences. You can access Power Apps via browser. Sign in.<br/>
![](https://docs.microsoft.com/en-us/power-platform/admin/media/environment-list.png)

### Types of environments
<b>Production</b> - This is intended to be used for permanent work in an organization. It can be created and owned by an administrator

<b>Default or Staging</b> - special type of production environment. Each tenant has a default environment that's created automatically

<b>Developer</b> - Developer environments are created by users who have the Community Plan license. They're special environments intended only for use by the owner, and they can't be shared with other users

## Database Connection Configuration
Once signed in, go to “Connections” under the “Manage” section in the left navigation menu.

![Connection](https://pwrappscdn.azureedge.net/mediahandler/blog/media/PowerApps/blog/efd41374-fc87-4a60-a20d-745080da78ee.png)

Click or tap on “New connection” on the top right,

![](https://pwrappscdn.azureedge.net/mediahandler/blog/media/PowerApps/blog/5d6f1aa5-4a25-4530-8621-19c4eb4e362a.png)<br/>
And select “SQL Server” connector.

![](https://pwrappscdn.azureedge.net/mediahandler/blog/media/PowerApps/blog/28efbbcd-79cd-4024-a02d-01c4fc360430.png)

Select “Connect using on-premises data gateway” option to connect to your database on-premises.
 
Provide server name, database name, authentication type, user name and password. 

SQL Server connector supports using service accounts and we recommend you use a service account. 

You can then share this connection with other users who use the app, and this way users of the app don't need to be granted permissions at the database.<br/>
![](https://pwrappscdn.azureedge.net/mediahandler/blog/media/PowerApps/blog/aef992c3-3ab9-468b-94bb-7babb4daf53a.png)

## Displaying data to a Power App
The detail screen is normally for displaying data on Power Apps. However, there are some control that display data such as forms, gallery and etc

## Let's Build an App with Microsoft PowerApps 
Sign in for Power Apps on the link provided below.<br>
https://powerapps.microsoft.com/en-us/<br><br>
The simplest way to build a PowerApps app is to start from the data source.<br><br>
### To build app with MS PowerApps <br>
Step 1: Select your environment <br>
Step 2: Select PowerApps Application Type<br>
Step 3: Select storage Type <br>
Connect app to an online or on premises data source<br>

### <b>The first, simple app I created</b>
<a href = "https://apps.powerapps.com/play/9a48be22-62e1-4cba-92ad-a8b5fa9ebb12?tenantId=d63618bb-c84a-4ab2-aae8-2b5d8b091ec5&source=portal&screenColor=rgba(105%2C%20180%2C%2069%2C%201)"> Ticket</a>

These are the steps I took when I created the <b>Ticket</b> App<br>
Follow the steps to add Excel as an data source in PowerApps<br>
Step 1 Create an Excel file.<br>
![](https://csharpcorner-mindcrackerinc.netdna-ssl.com/article/how-to-add-excel-data-source-in-microsoft-powerapps/Images/image001.jpg)<br>
Step 2 We convert the data into Table.<br>
![](https://csharpcorner-mindcrackerinc.netdna-ssl.com/article/how-to-add-excel-data-source-in-microsoft-powerapps/Images/image002.jpg)<br>
Step 3 Log in to the PowerApps.<br>
Step 4 Create a New App in PowerApp.<br>
Step 5 Choose the blank App.<br>
![](https://csharpcorner-mindcrackerinc.netdna-ssl.com/article/how-to-add-excel-data-source-in-microsoft-powerapps/Images/image007.jpg)<br>
Step 6 Designing the App.<br>
Click on the Add Data Source.<br>
![](https://csharpcorner-mindcrackerinc.netdna-ssl.com/article/how-to-add-excel-data-source-in-microsoft-powerapps/Images/image009.jpg)<br>
Step 8 Choose the Connection<br>
I uploaded the Excel file on OneDrive and then used OneDrive for Business <br>
Step 9 Adding the Table Name<br>

`LookUp(RenameColumns(colDates,"ID","DateId"),And(Title=varUser.userPrincipalName,Date=DisplayDate)).DateId`<br>
Filter( Table, Formula1 [, Formula2, ... ] ) e.g. `Filter( IceCream, OnOrder > 0 )`

## Exercise
Create a basic application in Microsoft PowerApps where data source is MS Excel stored in OneDrive for Business. Show all the steps you'll you take
