
# Fee Token Enriched

*This model accepts additional fields of type object.*

## Structure

`FeeTokenEnriched`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Symbol` | `string` | Required | Token symbol (e.g., LINK, WETH) |
| `Name` | `string` | Required | Token name (e.g., Chainlink, Wrapped Ether) |
| `Address` | `string` | Required | Token contract address on this chain |
| `Decimals` | `int` | Required | Number of decimals for the token<br><br>**Constraints**: `>= 0`, `<= 18` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CcipDirectoryAndConfigurationRestApiV1.Standard.Models;
using CcipDirectoryAndConfigurationRestApiV1.Standard.Utilities;

FeeTokenEnriched feeTokenEnriched = new FeeTokenEnriched
{
    Symbol = "symbol6",
    Name = "name4",
    Address = "address0",
    Decimals = 18,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

