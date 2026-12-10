# ListOrchestrationBatches200ResponseBatchesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**index** | **number** | Batch index; the value used for &#x60;startAfter&#x60;/&#x60;nextToken&#x60; | [optional] [default to undefined]
**batchId** | **string** |  | [optional] [default to undefined]
**orchestrationId** | **string** |  | [optional] [default to undefined]
**iteration** | **number** |  | [optional] [default to undefined]
**itemCount** | **number** |  | [optional] [default to undefined]
**completedCount** | **number** |  | [optional] [default to undefined]
**failedCount** | **number** |  | [optional] [default to undefined]
**status** | **string** |  | [optional] [default to undefined]
**startedAt** | **string** |  | [optional] [default to undefined]
**completedAt** | **string** |  | [optional] [default to undefined]
**error** | **string** |  | [optional] [default to undefined]
**results** | [**Array&lt;ListOrchestrationBatches200ResponseBatchesInnerResultsInner&gt;**](ListOrchestrationBatches200ResponseBatchesInnerResultsInner.md) | Per-item results | [optional] [default to undefined]

## Example

```typescript
import { ListOrchestrationBatches200ResponseBatchesInner } from '@quantcdn/quant-client';

const instance: ListOrchestrationBatches200ResponseBatchesInner = {
    index,
    batchId,
    orchestrationId,
    iteration,
    itemCount,
    completedCount,
    failedCount,
    status,
    startedAt,
    completedAt,
    error,
    results,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
