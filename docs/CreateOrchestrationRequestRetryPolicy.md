# CreateOrchestrationRequestRetryPolicy


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**maxRetries** | **number** | Maximum retry attempts per item for agent and tool items (retries 408, 429, 5xx and timeouts) | [optional] [default to 3]
**backoffMs** | **number** | Base backoff in milliseconds; doubles per retry with jitter, capped at 30 seconds | [optional] [default to 1000]

## Example

```typescript
import { CreateOrchestrationRequestRetryPolicy } from '@quantcdn/quant-client';

const instance: CreateOrchestrationRequestRetryPolicy = {
    maxRetries,
    backoffMs,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
