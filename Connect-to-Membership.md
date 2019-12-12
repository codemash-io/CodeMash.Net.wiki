Membership service is enabled automatically when you create a project. This means you can start using membership SDK right after you create a project.

### 1. Create a Client

For membership and all other services you need to create a client to be able to send requests to our servers.

```csharp
var projectId = Guid.Parse("{YOUR_PROJECT_ID}");
var apiKey = "{YOUR_SECRET_KEY}";

var client = new CodeMashClient(apiKey, projectId);
```

### 2. Initialize membership service

After you have created the client you can initialize membership service.

```csharp
var membershipService = new CodeMashMembershipService(client);
```
