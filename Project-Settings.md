### Get Project Settings  

Gets your project settings.

```
GET /{version}/projects/{projectId}
```

#### Example

```csharp
var projectService = new CodeMashProjectService(new CodeMashClient(apiKey, projectId));
var settings = projectService.GetProjectAsync(new GetProjectRequest());
```