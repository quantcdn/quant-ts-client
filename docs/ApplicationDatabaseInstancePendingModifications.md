# ApplicationDatabaseInstancePendingModifications

A resize RDS has accepted but not applied yet. Absent when there is none.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instanceClass** | **string** |  | [optional] [default to undefined]
**storageGb** | **number** |  | [optional] [default to undefined]
**multiAz** | **boolean** |  | [optional] [default to undefined]

## Example

```typescript
import { ApplicationDatabaseInstancePendingModifications } from '@quantcdn/quant-client';

const instance: ApplicationDatabaseInstancePendingModifications = {
    instanceClass,
    storageGb,
    multiAz,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
