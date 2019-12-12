You can either register or invite user using our built-in CodeMash authentication. This authentication uses email and password for authentication.

## Register User  

#### Request

| Route | Request Class | Method | Description |  
| :--- | :--- | :--- | :--- |  
| /v1/membership/users/register | RegisterUserRequest | POST | Create user account for particular project. |  

#### Example

```csharp
var client = new CodeMashClient(apiKey, projectId);
var membershipService = new CodeMashMembershipService(client);

membershipService.RegisterUser(new RegisterUserRequest
{
    Email = "test@email.com",
    Password = "password123"
});
```

#### Membership Settings

There are some settings for user registration inside your dashboard under sections **Registration** and **Verification**.  

**_User registers as_** - if you don't provide roles during registration, user will be given selected role.  

**_Verification by email needed_** - if this is checked, user will be unverified until activated through email. Email service needs to be enabled for this option. Also in your template you have to set a token named **_@Model.ValidationToken_** which will be replaced by verification token.


## Invite User  

#### Request

| Route | Request Class | Method | Description |  
| :--- | :--- | :--- | :--- |  
| /v1/membership/users/invite | InviteUserRequest| POST | Invite user to particular project. | 

#### Example

```csharp
var client = new CodeMashClient(apiKey, projectId);
var membershipService = new CodeMashMembershipService(client);

membershipService.InviteUserAsync(new InviteUserRequest
{
    Email = "test@email.com",
});
```

#### Membership Settings

There are some settings for user invitation inside your dashboard under sections **Registration** and **Invitation**.  

**_User registers as_** - if you don't provide roles during registration, user will be given selected role.  

**_Allow invite users_** - this must be checked for invitations to work! Email service needs to be enabled for this option. Also in your template you have to set a token named **_@Model.ValidationToken_** which will be replaced by invitation token.