You can do CRUD and other operations with your user objects.

## Get User  

#### Request

| Route | Request Class | Method | Description |  
| :--- | :--- | :--- | :--- |  
| /v1/membership/users/{Id} | GetUserRequest | GET | Gets one user. |  

#### Example

```csharp
var client = new CodeMashClient(apiKey, projectId);
var membershipService = new CodeMashMembershipService(client);

var response = await membershipService.GetUserAsync(new GetUserRequest
{
    Id = Guid.Parse("{USER_ID}")
});
```

## Get Users List

#### Request

| Route | Request Class | Method | Description |  
| :--- | :--- | :--- | :--- |  
| /v1/membership/users/invite | GetUsersRequest | GET | Gets many users. | 

#### Example

```csharp
var client = new CodeMashClient(apiKey, projectId);
var membershipService = new CodeMashMembershipService(client);

var response = await membershipService.GetUsersListAsync(new GetUsersRequest());
```

## Update User

#### Request

| Route | Request Class | Method | Description |  
| :--- | :--- | :--- | :--- |  
| /v1/membership/users | UpdateUserRequest | PUT | Edits user. | 

#### Example

```csharp
var client = new CodeMashClient(apiKey, projectId);
var membershipService = new CodeMashMembershipService(client);

var response = await membershipService.UpdateUserAsync(new UpdateUserRequest
{
    Id = Guid.Parse("{USER_ID}"),
    DisplayName = "Updated Name"
});
```

## Delete User

#### Request

| Route | Request Class | Method | Description |  
| :--- | :--- | :--- | :--- |  
| /v1/membership/users | DeleteUserRequest | DELETE | Deletes user. | 

#### Example

```csharp
var client = new CodeMashClient(apiKey, projectId);
var membershipService = new CodeMashMembershipService(client);

var reponse = await membershipService.DeleteUserAsync(new DeleteUserRequest
{
    Id = Guid.Parse("{USER_ID}"),
});
```

## Block User

#### Request

| Route | Request Class | Method | Description |  
| :--- | :--- | :--- | :--- |  
| /v1/membership/users/{Id}/block | BlockUserRequest | PUT | Blocks selected user preventing the use of authenticated actions. | 

#### Example

```csharp
var client = new CodeMashClient(apiKey, projectId);
var membershipService = new CodeMashMembershipService(client);

var reponse = await membershipService.BlockUserAsync(new BlockUserRequest
{
    Id = Guid.Parse("{USER_ID}"),
});
```

## Unblock User

#### Request

| Route | Request Class | Method | Description |  
| :--- | :--- | :--- | :--- |  
| /v1/membership/users/{Id}/unblock | UnblockUserRequest | PUT | Unblocks blocked user. | 

#### Example

```csharp
var client = new CodeMashClient(apiKey, projectId);
var membershipService = new CodeMashMembershipService(client);

var reponse = await membershipService.UnblockUserAsync(new UnblockUserRequest
{
    Id = Guid.Parse("{USER_ID}"),
});
```
