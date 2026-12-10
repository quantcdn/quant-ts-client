# ResizeApplicationDatabaseRequest

At least one sizing field: instanceClass, storageGb, multiAz for an RDS instance; minAcu, maxAcu, secondsUntilAutoPause for an Aurora Serverless cluster (`class: aurora-serverless`). The fields of the other class answer 400.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instanceClass** | **string** |  | [optional] [default to undefined]
**storageGb** | **number** | Grows only, by at least 10 %. | [optional] [default to undefined]
**multiAz** | **boolean** |  | [optional] [default to undefined]
**applyImmediately** | **boolean** | false: in the next maintenance window. Ignored for aurora-serverless (always now). | [optional] [default to true]
**minAcu** | **number** | aurora-serverless only. Steps of 0.5; 0 lets the cluster pause. | [optional] [default to undefined]
**maxAcu** | **number** | aurora-serverless only. Steps of 0.5. | [optional] [default to undefined]
**secondsUntilAutoPause** | **number** | aurora-serverless only: idle time before a 0-ACU cluster pauses. | [optional] [default to undefined]

## Example

```typescript
import { ResizeApplicationDatabaseRequest } from '@quantcdn/quant-client';

const instance: ResizeApplicationDatabaseRequest = {
    instanceClass,
    storageGb,
    multiAz,
    applyImmediately,
    minAcu,
    maxAcu,
    secondsUntilAutoPause,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
