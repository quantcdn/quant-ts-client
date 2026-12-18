# Application

An application. The fields depend on the route: the list returns appName, organisation, metadata and environments; the single read returns the state of the production environment; create returns the create result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**appName** | **string** | Application name | [default to undefined]
**organisation** | **string** | Organisation machine name | [default to undefined]
**database** | [**ApplicationDatabase**](ApplicationDatabase.md) |  | [optional] [default to undefined]
**databaseEndpoint** | **string** | Single read: the endpoint address of the active database instance. Absent when the application has no database. | [optional] [readonly] [default to undefined]
**filesystem** | [**ApplicationFilesystem**](ApplicationFilesystem.md) |  | [optional] [default to undefined]
**filesystemId** | **string** | Single read: the shared filesystem ID. Absent or null when the application has no filesystem. | [optional] [readonly] [default to undefined]
**cache** | [**ApplicationCache**](ApplicationCache.md) |  | [optional] [default to undefined]
**composeDefinition** | [**Compose**](Compose.md) |  | [optional] [default to undefined]
**metadata** | **{ [key: string]: string; }** | Free-form key/value metadata. Maximum 50 pairs. Keys are 1-128 characters, values 0-256 characters. Letters, digits, space and + - &#x3D; . _ : / @ only. Keys starting with \&#39;quant:\&#39; are reserved. | [optional] [default to undefined]
**metadataAvailable** | **boolean** | Present on the detail response; false when metadata could not be read | [optional] [readonly] [default to undefined]
**status** | **string** | Single read: the status of the production service (for example ACTIVE), or CREATING or FAILED while the application is created. | [optional] [readonly] [default to undefined]
**deploymentStatus** | **string** | Single read: the state of the latest production deployment. | [optional] [readonly] [default to undefined]
**creationStatus** | **string** | Single read: present while the application is created, and after a failed create. | [optional] [readonly] [default to undefined]
**currentStep** | **string** | Single read: the create step in progress, while creationStatus is creating. | [optional] [readonly] [default to undefined]
**completedSteps** | **Array&lt;string&gt;** | Single read: the create steps that are complete. | [optional] [readonly] [default to undefined]
**errorMessage** | **string** | Single read: why the create failed, when creationStatus is failed. | [optional] [readonly] [default to undefined]
**deploymentInformation** | [**Array&lt;ApplicationDeploymentInformationInner&gt;**](ApplicationDeploymentInformationInner.md) | Single read: the deployments of the production service, newest first | [optional] [readonly] [default to undefined]
**imageReference** | [**ApplicationImageReference**](ApplicationImageReference.md) |  | [optional] [default to undefined]
**spotConfiguration** | [**SpotConfiguration**](SpotConfiguration.md) |  | [optional] [default to undefined]
**containerNames** | **Array&lt;string&gt;** | List of container names | [optional] [readonly] [default to undefined]
**minCapacity** | **number** | Deprecated: the API does not return this value here. Read minCapacity on the environment. | [optional] [default to undefined]
**maxCapacity** | **number** | Deprecated: the API does not return this value here. Read maxCapacity on the environment. | [optional] [default to undefined]
**desiredCount** | **number** | Single read: desired task count of the production service | [optional] [default to undefined]
**runningCount** | **number** | Single read: running task count of the production service | [optional] [default to undefined]
**environmentNames** | **Array&lt;string&gt;** | Deprecated: the API does not return this list. Read environments on the list response. | [optional] [readonly] [default to undefined]
**environments** | [**Array&lt;ApplicationEnvironmentsInner&gt;**](ApplicationEnvironmentsInner.md) | List response: a summary of each environment | [optional] [readonly] [default to undefined]

## Example

```typescript
import { Application } from '@quantcdn/quant-client';

const instance: Application = {
    appName,
    organisation,
    database,
    databaseEndpoint,
    filesystem,
    filesystemId,
    cache,
    composeDefinition,
    metadata,
    metadataAvailable,
    status,
    deploymentStatus,
    creationStatus,
    currentStep,
    completedSteps,
    errorMessage,
    deploymentInformation,
    imageReference,
    spotConfiguration,
    containerNames,
    minCapacity,
    maxCapacity,
    desiredCount,
    runningCount,
    environmentNames,
    environments,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
