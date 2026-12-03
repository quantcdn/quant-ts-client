# CreateEnvironmentRequestDatabaseCopyFrom

Optional. Copy an existing environment\'s database into the new environment\'s database. The copy is a database sync that starts once the new database exists; follow it with GET .../sync/database. Needs the trigger_sync permission (and trigger_prod_sync with a write token when the new environment is production), else 403.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sourceEnvironment** | **string** | The environment to copy the database from. Must exist and must not be the new environment. | [default to undefined]
**mtkConfig** | **string** | Optional. Base64 MTK YAML, as the database sync endpoint takes. | [optional] [default to undefined]

## Example

```typescript
import { CreateEnvironmentRequestDatabaseCopyFrom } from '@quantcdn/quant-client';

const instance: CreateEnvironmentRequestDatabaseCopyFrom = {
    sourceEnvironment,
    mtkConfig,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
