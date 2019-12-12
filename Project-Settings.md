### Get Project Settings  

#### Request

| Route | Method | Description |  
| :--- | :--- | :--- |  
| /{version}/projects/{projectId} | GET | Gets your project settings. |  

#### Example

```csharp
var projectService = new CodeMashProjectService(new CodeMashClient(apiKey, projectId));
var settings = projectService.GetProjectAsync(new GetProjectRequest());
```