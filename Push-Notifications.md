CodeMash **Push Notifications** service allows you to push mobile notifications to your users. All notifications queuing and management is accessible through the dashboard. Using API methods you can register devices, push messages and more.

### `Install-Package CodeMash.Notifications`

This package contains all of the methods for **Email Notifications** and **Push Notifications** services.

#### Dependencies
* Servicestack

### Working with Push Notifications SDK

The following links explore the usage of push notifications service:

1. [Connect](https://github.com/codemash-io/CodeMash.Net/blob/master/docs/1.%20Connecting%20to%20database.md)
2. [Devices](https://github.com/codemash-io/CodeMash.Net/blob/master/docs/1.%20Connecting%20to%20database.md)
3. [Notifications](https://github.com/codemash-io/CodeMash.Net/blob/master/docs/1.%20Connecting%20to%20database.md)
4. [Templates](https://github.com/codemash-io/CodeMash.Net/blob/master/docs/1.%20Connecting%20to%20database.md)

#### Example

The following is an example of an application connecting and using Push Notifications SDK.

```csharp
using System;
using CodeMash.Client;
using CodeMash.Models.Entities;
using CodeMash.Notifications.Push.Services;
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
            var pushService = new CodeMashPushService(client);

            var response = pushService.SendPushNotification(new SendPushNotificationRequest
            {
                TemplateId = Guid.Parse("{TEMPLATE_ID}"),
                Users = new List<Guid> { Guid.Parse("{USER_ID}") }
            });
        }
    }
}
```
