
# Error Response Exception

*This model accepts additional fields of type object.*

## Structure

`ErrorResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Error` | `string` | Required | Error type identifier |
| `MessageProperty` | `string` | Required | Human-readable error message |
| `RequestId` | `Guid?` | Optional | Unique identifier for the request, useful for debugging and support |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
try
{
    // make the API call
}
catch (ApiException e)
{
    if (e is ErrorResponseException)
    {
        // TODO: Handle ErrorResponseException
        Console.WriteLine(e.Message);
    }
}
```

