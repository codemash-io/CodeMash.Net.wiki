CodeMash **Code** service allows to add your own custom serverless functions which can be later used in various triggers, scheduled tasks or called through API.

### `Install-Package CodeMash.Code`

This package contains all of the methods for **Code** service.

#### Dependencies
* Servicestack

### Working with Code SDK

The following links explore the usage of Code service:

1. [Connect](https://github.com/codemash-io/CodeMash.Net/blob/master/docs/1.%20Connecting%20to%20database.md)
2. [Functions Management](https://github.com/codemash-io/CodeMash.Net/blob/master/docs/1.%20Connecting%20to%20database.md)

#### Example

The following is an example of an application connecting and using Code SDK.

```csharp
using System;
using CodeMash.Client;
using CodeMash.Code.Services;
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
            var codeService = new CodeMashCodeService(client);

            var response = await codeService.ExecuteFunctionAsync(new ExecuteFunctionRequest
            {
                Id = Guid.Parse("{FUNCTION_ID}"),
            });
        }
    }
}
```
