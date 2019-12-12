To start using Code API you firstly need to enable code service in your CodeMash dashboard.

### 1. Create a Client

For code and all other services you need to create a client to be able to send requests to our servers.

```csharp
var projectId = Guid.Parse("{YOUR_PROJECT_ID}");
var apiKey = "{YOUR_SECRET_KEY}";

var client = new CodeMashClient(apiKey, projectId);
```

### 2. Initialize code service

After you have created the client you can initialize code service.

```csharp
var codeService = new CodeMashCodeService(client);
```
