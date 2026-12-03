
# SavePayee


## Properties

Name | Type
------------ | -------------
`name` | string
`hidden` | boolean
`categorization` | [PayeeCategorization](PayeeCategorization.md)
`default_category_id` | string

## Example

```typescript
import type { SavePayee } from ''

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "hidden": null,
  "categorization": null,
  "default_category_id": null,
} satisfies SavePayee

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SavePayee
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


