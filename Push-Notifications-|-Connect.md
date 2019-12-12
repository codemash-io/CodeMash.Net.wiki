To start using Push Notifications API you firstly need to enable push notifications service in your CodeMash dashboard.

### 1. Create a Client

For push and all other services you need to create a client to be able to send requests to our servers.

```csharp
var projectId = Guid.Parse("{YOUR_PROJECT_ID}");
var apiKey = "{YOUR_SECRET_KEY}";

var client = new CodeMashClient(apiKey, projectId);
```

### 2. Initialize push notifications service

After you have created the client you can initialize push notifications service.

```csharp
var pushService = new CodeMashPushService(client);
```
