Users can be authenticated using our built-in CodeMash authentication (using credentials) or other third party provider. Currently supported third party providers: FaceBook, Twitter, Microsoft Azure Active Directory.

## Credentials authentication  

#### Request

| Route | Request Class | Method | Description |  
| :--- | :--- | :--- | :--- |  
| /auth/credentials | Authenticate | POST | Authenticate user using credentials authentication. |  

#### Example

```csharp
var client = new CodeMashClient(apiKey, projectId);
var membershipService = new CodeMashMembershipService(client);

membershipService.AuthenticateCredentialsAsync("test@email.com", "password123", permanentSession: true);
```
