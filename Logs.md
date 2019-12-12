CodeMash **Logs** service logs all the requests and errors in your project. All the logs can be reached in dashboard. In addition, you can create your custom logs from your own application.

### `Install-Package CodeMash.Logs`

This package contains all of the methods for **Logs** service.

#### Dependencies
* Servicestack

### Working with Logs SDK

The following links explore the usage of Logs service:

1. [Connect](https://github.com/codemash-io/CodeMash.Net/blob/master/docs/1.%20Connecting%20to%20database.md)
2. [Logs Management](https://github.com/codemash-io/CodeMash.Net/blob/master/docs/1.%20Connecting%20to%20database.md)

#### Example

The following is an example of an application connecting and using Logs SDK.

```csharp
using System;
using CodeMash.Client;
using CodeMash.Logs.Services;
using CodeMash.Models.Entities;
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
            var logsService = new CodeMashLogsService(client);

            var response = await logsService.CreateLogAsync(new CreateLogRequest
            {
                Message = "My custom log",
                Items = new Dictionary<string, string>
                {
                    {"key1", "value1"}
                }
            });
        }
    }
}
```
