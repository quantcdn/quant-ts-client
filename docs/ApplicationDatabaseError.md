# ApplicationDatabaseError


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **string** |  | [optional] [default to undefined]
**operation** | **string** | 409 only: the operation that holds the application\&#39;s lock. | [optional] [default to undefined]
**requested** | **string** | 409 only: the operation that was refused. | [optional] [default to undefined]
**instanceId** | **string** | 409 only: the pending or previous database that blocks the request, or the provision in flight. | [optional] [default to undefined]
**statusUrl** | **string** | 409 only: for a provision in flight, the path to poll on the platform (this API serves it at the database route). | [optional] [default to undefined]
**environments** | **Array&lt;string&gt;** | Promote 409 only: the environments that have no user, or unreadable credentials, on the instance. | [optional] [default to undefined]
**errors** | **Array&lt;string&gt;** | Delete 500 only: what could not be cleaned up. | [optional] [default to undefined]

## Example

```typescript
import { ApplicationDatabaseError } from '@quantcdn/quant-client';

const instance: ApplicationDatabaseError = {
    message,
    operation,
    requested,
    instanceId,
    statusUrl,
    environments,
    errors,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
