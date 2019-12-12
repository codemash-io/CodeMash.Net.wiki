To start using Logs API you firstly need to enable logs service in your CodeMash dashboard.

### 1. Create a Client

For logs and all other services you need to create a client to be able to send requests to our servers.

```csharp
var projectId = Guid.Parse("{YOUR_PROJECT_ID}");
var apiKey = "{YOUR_SECRET_KEY}";

var client = new CodeMashClient(apiKey, projectId);
```

### 2. Initialize logs service

After you have created the client you can initialize logs service.

```csharp
var logsService = new CodeMashLogsService(client);
```
