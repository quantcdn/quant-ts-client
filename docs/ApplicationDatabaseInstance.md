# ApplicationDatabaseInstance


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instanceId** | **string** |  | [optional] [default to undefined]
**role** | **string** |  | [optional] [default to undefined]
**status** | **string** | Poll this for a database being added. | [optional] [default to undefined]
**statusMessage** | **string** | Why a database failed. | [optional] [default to undefined]
**engine** | **string** |  | [optional] [default to undefined]
**_class** | **string** | Present for an Aurora Serverless cluster only. Absent: an RDS instance. A serverless database has minAcu, maxAcu and secondsUntilAutoPause and no instanceClass, storageGb, multiAz or pendingModifications; rdsStatus is the cluster status. | [optional] [default to undefined]
**minAcu** | **number** | aurora-serverless only. | [optional] [default to undefined]
**maxAcu** | **number** | aurora-serverless only. | [optional] [default to undefined]
**secondsUntilAutoPause** | **number** | aurora-serverless only. | [optional] [default to undefined]
**rdsStatus** | **string** | The live instance status. Absent when it could not be read. | [optional] [default to undefined]
**endpoint** | **string** |  | [optional] [default to undefined]
**port** | **number** |  | [optional] [default to undefined]
**instanceClass** | **string** |  | [optional] [default to undefined]
**storageGb** | **number** |  | [optional] [default to undefined]
**multiAz** | **boolean** |  | [optional] [default to undefined]
**pendingModifications** | [**ApplicationDatabaseInstancePendingModifications**](ApplicationDatabaseInstancePendingModifications.md) |  | [optional] [default to undefined]
**createdAt** | **number** | Unix epoch milliseconds. | [optional] [default to undefined]
**retiredAt** | **number** | previous only: when it stopped being the active database. | [optional] [default to undefined]
**environments** | **Array&lt;string&gt;** | next only: the environments that have a user on this instance. | [optional] [default to undefined]
**environmentCredentialsSecrets** | [**Array&lt;ApplicationDatabaseInstanceEnvironmentCredentialsSecretsInner&gt;**](ApplicationDatabaseInstanceEnvironmentCredentialsSecretsInner.md) | next only: the names of the secrets that hold each environment\&#39;s credentials for this instance. Names, never values. | [optional] [default to undefined]
**environmentVariables** | **Array&lt;string&gt;** | next only: DB_NEXT_HOST, DB_NEXT_PORT, DB_NEXT_DATABASE, DB_NEXT_ENGINE. | [optional] [default to undefined]
**environmentSecretReferences** | **Array&lt;string&gt;** | next only: DB_NEXT_USERNAME and DB_NEXT_PASSWORD, secret references to the per-environment secrets above. Never values. | [optional] [default to undefined]

## Example

```typescript
import { ApplicationDatabaseInstance } from '@quantcdn/quant-client';

const instance: ApplicationDatabaseInstance = {
    instanceId,
    role,
    status,
    statusMessage,
    engine,
    _class,
    minAcu,
    maxAcu,
    secondsUntilAutoPause,
    rdsStatus,
    endpoint,
    port,
    instanceClass,
    storageGb,
    multiAz,
    pendingModifications,
    createdAt,
    retiredAt,
    environments,
    environmentCredentialsSecrets,
    environmentVariables,
    environmentSecretReferences,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
