To start using Email Notifications API you firstly need to enable email service in your CodeMash dashboard.

### 1. Create a Client

For email and all other services you need to create a client to be able to send requests to our servers.

```csharp
var projectId = Guid.Parse("{YOUR_PROJECT_ID}");
var apiKey = "{YOUR_SECRET_KEY}";

var client = new CodeMashClient(apiKey, projectId);
```

### 2. Initialize email service

After you have created the client you can initialize email service.

```csharp
var emailService = new CodeMashEmailService(client);
```
