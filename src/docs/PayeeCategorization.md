
# PayeeCategorization

How new transactions for this payee are categorized.  \"history\" uses the category from the payee\'s recent transactions, \"fixed\" always uses the category chosen for the payee, and \"none\" leaves them uncategorized.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { PayeeCategorization } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies PayeeCategorization

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PayeeCategorization
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


