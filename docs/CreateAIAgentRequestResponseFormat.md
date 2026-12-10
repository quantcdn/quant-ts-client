# CreateAIAgentRequestResponseFormat

Item output schema for orchestration runs: {type: json, jsonSchema}. Unknown keys are rejected. On update, null removes it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **string** |  | [default to undefined]
**jsonSchema** | **object** | A JSON Schema object | [default to undefined]

## Example

```typescript
import { CreateAIAgentRequestResponseFormat } from '@quantcdn/quant-client';

const instance: CreateAIAgentRequestResponseFormat = {
    type,
    jsonSchema,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
