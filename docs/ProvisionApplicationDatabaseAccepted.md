# ProvisionApplicationDatabaseAccepted


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **string** |  | [optional] [default to undefined]
**orgName** | **string** |  | [optional] [default to undefined]
**appName** | **string** |  | [optional] [default to undefined]
**instanceId** | **string** |  | [optional] [default to undefined]
**engine** | **string** |  | [optional] [default to undefined]
**status** | **string** |  | [optional] [default to undefined]
**statusUrl** | **string** | The API path to poll. | [optional] [default to undefined]
**environmentVariables** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**environmentSecretReferences** | **Array&lt;string&gt;** | DB_NEXT_USERNAME and DB_NEXT_PASSWORD: secret references into the new database\&#39;s own credentials. Never values. | [optional] [default to undefined]
**note** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ProvisionApplicationDatabaseAccepted } from '@quantcdn/quant-client';

const instance: ProvisionApplicationDatabaseAccepted = {
    message,
    orgName,
    appName,
    instanceId,
    engine,
    status,
    statusUrl,
    environmentVariables,
    environmentSecretReferences,
    note,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
