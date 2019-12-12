CodeMash **Membership** service provides many operations for user management like user authentication and authorization.

### `Install-Package CodeMash.Membership`

This package contains all of the methods for **Membership** service.

#### Dependencies
* Servicestack

### Working with Membership SDK

The following links explore the usage of Membership service:

1. [Connect](https://github.com/codemash-io/CodeMash.Net/blob/master/docs/1.%20Connecting%20to%20database.md)
1. [User Registration](https://github.com/codemash-io/CodeMash.Net/blob/master/docs/1.%20Connecting%20to%20database.md)
2. [Authentication](https://github.com/codemash-io/CodeMash.Net/blob/master/docs/1.%20Connecting%20to%20database.md)
3. [User Management](https://github.com/codemash-io/CodeMash.Net/blob/master/docs/1.2.%20InsertOne.md) 

#### Example

The following is an example of an application connecting and using Membership SDK.

```csharp
using System;
using CodeMash.Client;
using CodeMash.Membership.Services;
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
            var membershipService = new CodeMashMembershipService(client);

            membershipService.RegisterUser(new RegisterUserRequest
            {
                Email = "test@email.com",
                Password = "password123"
            });
        }
    }
}
```
