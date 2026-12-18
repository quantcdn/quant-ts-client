# ApplicationDeploymentInformationInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**deploymentId** | **string** | Deprecated: not returned | [optional] [default to undefined]
**taskDefinitionArn** | **string** | Deprecated: not returned | [optional] [default to undefined]
**createdAt** | **string** | Deployment creation timestamp | [optional] [default to undefined]
**updatedAt** | **string** | Last change to the deployment | [optional] [default to undefined]
**status** | **string** | Deployment status: PRIMARY, ACTIVE or INACTIVE | [optional] [default to undefined]
**rolloutState** | **string** | IN_PROGRESS, COMPLETED or FAILED | [optional] [default to undefined]
**rolloutStateReason** | **string** | Why the rollout is in its state | [optional] [default to undefined]
**desiredCount** | **number** | Tasks the deployment wants | [optional] [default to undefined]
**pendingCount** | **number** | Tasks that are starting | [optional] [default to undefined]
**runningCount** | **number** | Tasks that run | [optional] [default to undefined]
**failedTasks** | **number** | Tasks that failed to start | [optional] [default to undefined]
**imageTag** | **string** | Deprecated: not returned | [optional] [default to undefined]

## Example

```typescript
import { ApplicationDeploymentInformationInner } from '@quantcdn/quant-client';

const instance: ApplicationDeploymentInformationInner = {
    deploymentId,
    taskDefinitionArn,
    createdAt,
    updatedAt,
    status,
    rolloutState,
    rolloutStateReason,
    desiredCount,
    pendingCount,
    runningCount,
    failedTasks,
    imageTag,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
