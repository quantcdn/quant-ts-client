# TokensCreate201Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token** | **string** | The plain text token (shown once) | [optional] [default to undefined]
**id** | **number** | Token ID | [optional] [default to undefined]
**name** | **string** |  | [optional] [default to undefined]
**scopes** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**projects** | **Array&lt;number&gt;** |  | [optional] [default to undefined]
**applications** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**preset** | **string** |  | [optional] [default to undefined]
**expires_at** | **string** |  | [optional] [default to undefined]
**expiry_limited_by_parent** | **boolean** | True when expires_at was cut to the expiry of the token that made this request. A token cannot create a token that expires after it. | [optional] [default to undefined]
**created_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { TokensCreate201Response } from '@quantcdn/quant-client';

const instance: TokensCreate201Response = {
    token,
    id,
    name,
    scopes,
    projects,
    applications,
    preset,
    expires_at,
    expiry_limited_by_parent,
    created_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
