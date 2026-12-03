# ResizeApplicationDatabaseResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **string** |  | [optional] [default to undefined]
**orgName** | **string** |  | [optional] [default to undefined]
**appName** | **string** |  | [optional] [default to undefined]
**instanceId** | **string** |  | [optional] [default to undefined]
**role** | **string** |  | [optional] [default to undefined]
**applyImmediately** | **boolean** |  | [optional] [default to undefined]
**changes** | [**ResizeApplicationDatabaseResponseChanges**](ResizeApplicationDatabaseResponseChanges.md) |  | [optional] [default to undefined]
**statusUrl** | **string** | The API path to poll. | [optional] [default to undefined]
**note** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ResizeApplicationDatabaseResponse } from '@quantcdn/quant-client';

const instance: ResizeApplicationDatabaseResponse = {
    message,
    orgName,
    appName,
    instanceId,
    role,
    applyImmediately,
    changes,
    statusUrl,
    note,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
