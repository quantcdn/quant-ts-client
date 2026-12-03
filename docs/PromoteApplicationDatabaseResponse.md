# PromoteApplicationDatabaseResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **string** |  | [optional] [default to undefined]
**orgName** | **string** |  | [optional] [default to undefined]
**appName** | **string** |  | [optional] [default to undefined]
**active** | **string** | The database now in use. | [optional] [default to undefined]
**previous** | **string** | The database kept for rollback. Absent when there was none. | [optional] [default to undefined]
**environments** | **Array&lt;string&gt;** | Every environment that uses the database. | [optional] [default to undefined]
**redeployed** | **Array&lt;string&gt;** | Environments whose service was updated onto a new task definition revision with a forced new deployment. | [optional] [default to undefined]
**redeployQueued** | **Array&lt;string&gt;** | Environments whose redeploy did not fit the request\&#39;s time budget and was queued. Not done yet; a failure is only logged. | [optional] [default to undefined]
**redeployFailed** | [**Array&lt;PromoteApplicationDatabaseResponseRedeployFailedInner&gt;**](PromoteApplicationDatabaseResponseRedeployFailedInner.md) | Environments whose redeploy could not be started. The switch is done; they still run the previous revision, which still works. | [optional] [default to undefined]
**upToDate** | **Array&lt;string&gt;** | Environments that needed no redeploy: already on the new revision, or without a running service. | [optional] [default to undefined]
**redeployRequired** | **Array&lt;string&gt;** | redeployFailed plus redeployQueued: the environments that still run the previous task definition. | [optional] [default to undefined]
**warnings** | **Array&lt;string&gt;** | Environments whose variables could not be updated. Repeat the request. | [optional] [default to undefined]
**note** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { PromoteApplicationDatabaseResponse } from '@quantcdn/quant-client';

const instance: PromoteApplicationDatabaseResponse = {
    message,
    orgName,
    appName,
    active,
    previous,
    environments,
    redeployed,
    redeployQueued,
    redeployFailed,
    upToDate,
    redeployRequired,
    warnings,
    note,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
