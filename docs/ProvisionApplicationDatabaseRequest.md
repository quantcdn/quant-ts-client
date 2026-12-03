# ProvisionApplicationDatabaseRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**engine** | **string** |  | [default to undefined]
**instanceClass** | **string** |  | [optional] [default to InstanceClassEnum_DbT4gMicro]
**storageGb** | **number** | Allocated storage in GiB. Storage autoscaling is on, up to 1000. | [optional] [default to 20]
**multiAz** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { ProvisionApplicationDatabaseRequest } from '@quantcdn/quant-client';

const instance: ProvisionApplicationDatabaseRequest = {
    engine,
    instanceClass,
    storageGb,
    multiAz,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
