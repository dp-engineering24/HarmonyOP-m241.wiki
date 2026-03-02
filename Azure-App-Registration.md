# Azure App Registration

## Mission Brief: Microsoft Entra ID Setup for Harmony OP

To enable SSO and automatic directory synchronization, an App
Registration must be created in Microsoft Entra ID.\
This app will be used for Supabase authentication and Microsoft Graph
Directory Sync.

------------------------------------------------------------------------

## Phase 1: Create an App Registration

### 1. Login in to Entra ID

Visit https://entra.microsoft.com

Login with an Administrator account.

Navigate under:

App registrations \> New registration

------------------------------------------------------------------------

### 2. Configure the App Registration

**Name**

`Harmony OP (Dev)`

**Supported account types**

Select:

Accounts in any organizational directory (Multitenant)

This is mandatory to allow SaaS usage across different companies.


**Redirect URI**

Platform:

Web

URL:

`https://cgvngawvppiartpipgkd.supabase.co/auth/v1/callback`

Click Register.
<img width="892" height="878" alt="image" src="https://github.com/user-attachments/assets/e12f2dfc-441b-46f5-89e0-7319442c228e" />


------------------------------------------------------------------------

## Phase 2: Generate Credentials

### 1. Copy Application and Tenant ID

After registration, open the Overview page.

Copy and securely store:

Application (Client) ID\
Directory (Tenant) ID

------------------------------------------------------------------------

### 2. Create Client Secret

Navigate to:

Certificates & secrets

Click:

New client secret

Name:

`Supabase Auth`

Click Add.

IMPORTANT:

Immediately copy the Client Secret Value.\
It will not be visible again after leaving the page.

<img width="1614" height="872" alt="image" src="https://github.com/user-attachments/assets/53514b93-5110-42ae-b6c5-bf327c7d8c2b" />


------------------------------------------------------------------------

## Phase 3: Configure Microsoft Graph API Permissions

### 1. Add Microsoft Graph Permissions

Navigate to:

API permissions \> Add permission \> Microsoft Graph

------------------------------------------------------------------------

### 2. Add Delegated Permissions

Select Delegated permissions and add:

User.Read\
User.Read.All\
Group.Read.All

------------------------------------------------------------------------

### 3. Add Application Permissions

Select Application permissions and add:

User.Read.All\
Group.Read.All

Click Add permissions.

------------------------------------------------------------------------

### 4. Grant Admin Consent

Click:

Grant admin consent for \[Your Tenant Name\]

Confirm with Yes.

All permissions must show a green checkmark.
<img width="1606" height="721" alt="image" src="https://github.com/user-attachments/assets/d790bf6b-3f59-41c1-b62b-7485ad3fe59f" />



------------------------------------------------------------------------

## Phase 4: Create Test Data

### 1. Create Test Users

In Entra ID create 2 to 3 users, for example:

IT-Admin\
Regular Employee\
Optional additional user

------------------------------------------------------------------------

### 2. Create Test Groups

Create the following groups:

Engineering\
Human Resources

Assign the users to the groups.

------------------------------------------------------------------------

## Required Output

Once completed, securely provide:

Application (Client) ID\
Directory (Tenant) ID\
Client Secret Value

These are required to connect Supabase and activate Directory Sync.