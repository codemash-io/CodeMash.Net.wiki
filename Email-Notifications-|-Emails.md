You can create, send and delete emails emails using the SDK. All other function management operations are done through the dashboard.

## Send Email

#### Request

| Route | Request Class | Method | Description |  
| :--- | :--- | :--- | :--- |  
| /v1/notifications/email | SendEmailRequest | POST | Sends an email message. |  

#### Example

```csharp
var client = new CodeMashClient(apiKey, projectId);
var emailService = new CodeMashEmailService(client);

var response = await emailService.SendEmailAsync(new SendEmailRequest
{
    TemplateId = Guid.Parse("{TEMPLATE_ID}"),
    Emails = new [] { "test@email.com" }
});
```

## Delete Email

#### Request

| Route | Request Class | Method | Description |  
| :--- | :--- | :--- | :--- |  
| /v1/notifications/email/{id} | DeleteEmailRequest | DELETE | Deletes an email from queue. |  

#### Example

```csharp
var client = new CodeMashClient(apiKey, projectId);
var emailService = new CodeMashEmailService(client);

var response = emailService.DeleteEmailAsync(new DeleteEmailRequest
{
    Id = "{EMAIL_ID}"
});
```

#### Requirements

Only an email which is in a state "Pending" can be deleted.
