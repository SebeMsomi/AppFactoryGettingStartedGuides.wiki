## Table of Content
1. Downloading PowerApps to a mobile phone
2. IDE environment for a Power App
3. Database connection configuration
4. Displaying data to a Power App

## Downloading PowerApps to a mobile phone
Download the PowerApps app from the App Store then sign in to PowerApps and you will see all the PowerApps apps built for and shared with you.

## IDE environment for a Power App
An environment is a space to store, manage, and share your organization's business data, apps, and flows. It also serves as a container to separate apps that might have different roles, security requirements, or target audiences. You can access Power Apps via browser. Sign in.

### Types of environments
<b>Production</b> - This is intended to be used for permanent work in an organization. It can be created and owned by an administrator

<b>Default or Staging</b> - special type of production environment. Each tenant has a default environment that's created automatically

<b>Developer</b> - Developer environments are created by users who have the Community Plan license. They're special environments intended only for use by the owner, and they can't be shared with other users

## Database Connection Configuration
Once signed in, go to “Connections” under the “Manage” section in the left navigation menu. 
Click or tap on “New connection” on the top right,
And select “SQL Server” connector.
Select “Connect using on-premises data gateway” option to connect to your database on-premises.
 
Provide server name, database name, authentication type, user name and password. 

SQL Server connector supports using service accounts and we recommend you use a service account. 

You can then share this connection with other users who use the app, and this way users of the app don't need to be granted permissions at the database.
