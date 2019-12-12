CodeMash **Email Notifications** service allows you to send emails to your users, collection users or selected emails. All email queuing and management is accessible through the dashboard. You can also send emails through API.

### `Install-Package CodeMash.Notifications`

This package contains all of the methods for **Email Notifications** and **Push Notifications** services.

#### Dependencies
* Servicestack

### Working with Email Notifications SDK

The following links explore the usage of email notifications service:

1. [Connect](https://github.com/codemash-io/CodeMash.Net/blob/master/docs/1.%20Connecting%20to%20database.md)
2. [Emails](https://github.com/codemash-io/CodeMash.Net/blob/master/docs/1.%20Connecting%20to%20database.md)

#### Example

The following is an example of an application connecting and using Email Notifications SDK.

```csharp
using System;
using CodeMash.Client;
using CodeMash.Models.Entities;
using CodeMash.Notifications.Email.Services;
using CodeMash.Repository;
using Isidos.CodeMash.ServiceContracts;

namespace ConsoleApplication
{
    class Program
    {
        static void Main(string[] args)
        {
            var projectId = Guid.Parse("{YOUR_PROJECT_ID}");
            var apiKey = "{YOUR_SECRET_KEY}";

            var client = new CodeMashClient(apiKey, projectId);
            var emailService = new CodeMashEmailService(client);

            var response = emailService.SendEmail(new SendEmailRequest
            {
                Emails = new [] { "test@email.com" }
            });
        }
    }
}
```
