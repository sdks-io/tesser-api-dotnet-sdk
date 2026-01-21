# Health

```csharp
HealthController healthController = client.HealthController;
```

## Class Name

`HealthController`


# Get Health

```csharp
GetHealthAsync()
```

## Response Type

[`Task<Models.Response>`](../../doc/models/response.md)

## Example Usage

```csharp
try
{
    Response result = await healthController.GetHealthAsync();
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

