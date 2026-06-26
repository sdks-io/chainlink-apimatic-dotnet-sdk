
# Chain Details Fee Tokens

## Class Name

`ChainDetailsFeeTokens`

## Cases

| Type | Factory Method |
|  --- | --- |
| `List<string>` | ChainDetailsFeeTokens.FromListOfString(List<string> listOfString) |
| [`List<FeeTokenEnriched>`](../../../doc/models/fee-token-enriched.md) | ChainDetailsFeeTokens.FromListOfFeeTokenEnriched(List<FeeTokenEnriched> listOfFeeTokenEnriched) |

## List<string>

### Initialization Code

#### Example

```csharp
ChainDetailsFeeTokens value = ChainDetailsFeeTokens.FromListOfString(
    new List<string>
    {
        "String1",
    }
);
```

## List<FeeTokenEnriched>

### Initialization Code

#### Example

```csharp
ChainDetailsFeeTokens value = ChainDetailsFeeTokens.FromListOfFeeTokenEnriched(
    new List<FeeTokenEnriched>
    {
        new FeeTokenEnriched
        {
            Symbol = "symbol6",
            Name = "name2",
            Address = "address8",
            Decimals = 18,
        },
    }
);
```

