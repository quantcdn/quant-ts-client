# ListOrchestrationBatches200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**orchestrationId** | **string** |  | [optional] [default to undefined]
**status** | **string** | Current orchestration status | [optional] [default to undefined]
**progress** | **object** | Orchestration progress counters | [optional] [default to undefined]
**batches** | [**Array&lt;ListOrchestrationBatches200ResponseBatchesInner&gt;**](ListOrchestrationBatches200ResponseBatchesInner.md) |  | [optional] [default to undefined]
**nextToken** | **number** | Batch index to pass as &#x60;startAfter&#x60; to fetch the next page. Absent on the last page. | [optional] [default to undefined]
**nextCursor** | **string** | Deprecated alias of &#x60;nextToken&#x60; as a string, for clients written before &#x60;startAfter&#x60;. Pass it as &#x60;cursor&#x60; or &#x60;startAfter&#x60;. | [optional] [default to undefined]

## Example

```typescript
import { ListOrchestrationBatches200Response } from '@quantcdn/quant-client';

const instance: ListOrchestrationBatches200Response = {
    orchestrationId,
    status,
    progress,
    batches,
    nextToken,
    nextCursor,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
