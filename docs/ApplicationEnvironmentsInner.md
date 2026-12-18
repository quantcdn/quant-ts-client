# ApplicationEnvironmentsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**envName** | **string** | Environment name | [optional] [default to undefined]
**status** | **string** | Service status, or CREATING or FAILED while the environment is created | [optional] [default to undefined]
**deploymentStatus** | **string** | COMPLETED, IN_PROGRESS, FAILED or CREATING | [optional] [default to undefined]
**desiredCount** | **number** | Desired task count | [optional] [default to undefined]
**runningCount** | **number** | Running task count | [optional] [default to undefined]
**creationStatus** | **string** | Present while the environment is created, and after a failed create | [optional] [default to undefined]
**currentStep** | **string** | The create step in progress | [optional] [default to undefined]
**errorMessage** | **string** | Why the create failed | [optional] [default to undefined]

## Example

```typescript
import { ApplicationEnvironmentsInner } from '@quantcdn/quant-client';

const instance: ApplicationEnvironmentsInner = {
    envName,
    status,
    deploymentStatus,
    desiredCount,
    runningCount,
    creationStatus,
    currentStep,
    errorMessage,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
