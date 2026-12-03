# ResizeApplicationDatabaseRequest

At least one of instanceClass, storageGb, multiAz.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instanceClass** | **string** |  | [optional] [default to undefined]
**storageGb** | **number** | Grows only, by at least 10 %. | [optional] [default to undefined]
**multiAz** | **boolean** |  | [optional] [default to undefined]
**applyImmediately** | **boolean** | false: in the next maintenance window. | [optional] [default to true]

## Example

```typescript
import { ResizeApplicationDatabaseRequest } from '@quantcdn/quant-client';

const instance: ResizeApplicationDatabaseRequest = {
    instanceClass,
    storageGb,
    multiAz,
    applyImmediately,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
