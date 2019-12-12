You can only create your custom logs. Other CRUD operations are not supported to use through API.

## Create Log  

#### Request

| Route | Request Class | Method | Description |  
| :--- | :--- | :--- | :--- |  
| /v1/logs | CreateLogRequest | POST | Creates a custom log. |  

#### Example

```csharp
var client = new CodeMashClient(apiKey, projectId);
var logsService = new CodeMashLogsService(client);

var response = await logsService.CreateLogAsync(new CreateLogRequest
{
    Message = "My custom log",
    Items = new Dictionary<string, string>
    {
        {"key1", "value1"}
    },
    Level = "Information"
});
```

#### Attribute restrictions

**_Level_** - must be one of the values: **Information**, **Warning**, **Error**.
