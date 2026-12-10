# ListAIAgents200ResponseAgentsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**agentId** | **string** |  | [optional] [default to undefined]
**name** | **string** |  | [optional] [default to undefined]
**description** | **string** |  | [optional] [default to undefined]
**group** | **string** |  | [optional] [default to undefined]
**modelId** | **string** |  | [optional] [default to undefined]
**temperature** | **number** |  | [optional] [default to undefined]
**maxTokens** | **number** |  | [optional] [default to undefined]
**allowedTools** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**assignedSkills** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**longContext** | **boolean** |  | [optional] [default to undefined]
**reasoningEffort** | **string** | Reasoning effort (Anthropic effort). Must be one of the levels the model lists in capabilities.effortLevels. Unset uses the caller or model default. | [optional] [default to undefined]
**guardrailPreset** | **string** |  | [optional] [default to undefined]
**filterPolicies** | **Array&lt;string&gt;** | Filter policy IDs applied to this agent\&#39;s requests (organisation agents) | [optional] [default to undefined]
**mcpServers** | [**Array&lt;ListAIAgents200ResponseAgentsInnerMcpServersInner&gt;**](ListAIAgents200ResponseAgentsInnerMcpServersInner.md) | Attached MCP servers. A platform agent shows its organisation overlay\&#39;s attachments. | [optional] [default to undefined]
**responseFormat** | [**ListAIAgents200ResponseAgentsInnerResponseFormat**](ListAIAgents200ResponseAgentsInnerResponseFormat.md) |  | [optional] [default to undefined]
**isGlobal** | **boolean** |  | [optional] [default to undefined]
**hasOverlay** | **boolean** |  | [optional] [default to undefined]
**createdAt** | **string** |  | [optional] [default to undefined]
**updatedAt** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ListAIAgents200ResponseAgentsInner } from '@quantcdn/quant-client';

const instance: ListAIAgents200ResponseAgentsInner = {
    agentId,
    name,
    description,
    group,
    modelId,
    temperature,
    maxTokens,
    allowedTools,
    assignedSkills,
    longContext,
    reasoningEffort,
    guardrailPreset,
    filterPolicies,
    mcpServers,
    responseFormat,
    isGlobal,
    hasOverlay,
    createdAt,
    updatedAt,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
