You can only call your functions through API. All other function management operations are done through the dashboard.

## Execute Function

#### Request

| Route | Request Class | Method | Description |  
| :--- | :--- | :--- | :--- |  
| /v1/serverless/functions/{Id}/execute | ExecuteFunctionRequest | GET, POST | Executes a function. |  

#### Example

```csharp
var client = new CodeMashClient(apiKey, projectId);
var codeService = new CodeMashCodeService(client);

var response = await codeService.ExecuteFunctionAsync(new ExecuteFunctionRequest
{
    Id = Guid.Parse("{FUNCTION_ID}"),
});
```
