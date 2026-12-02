# V2RuleBotChallengeActionRobotChallengeVerifiedBots

What a verified bot of each category gets on this rule: allow (skip the challenge), challenge (as any visitor) or block (403). An omitted category is allow. On PATCH, only the supplied categories change. Applies only to bots Quant verifies; AI training crawlers are never verified and are always challenged.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**search** | **string** | Search crawlers: Googlebot, Bingbot, Applebot, DuckDuckBot, Yandex, Baidu | [optional] [default to SearchEnum_Allow]
**ai_search** | **string** | AI search and user fetchers: OAI-SearchBot, ChatGPT-User, PerplexityBot, Meta-ExternalFetcher | [optional] [default to AiSearchEnum_Allow]
**preview** | **string** | Link previews: Facebook, WhatsApp, LinkedIn, X, Telegram, BingPreview | [optional] [default to PreviewEnum_Allow]
**monitor** | **string** | Uptime monitors: UptimeRobot, Pingdom | [optional] [default to MonitorEnum_Allow]
**other** | **string** | Other verified bots: AdsBot-Google, Mediapartners-Google, GoogleOther, adidxbot | [optional] [default to OtherEnum_Allow]

## Example

```typescript
import { V2RuleBotChallengeActionRobotChallengeVerifiedBots } from '@quantcdn/quant-client';

const instance: V2RuleBotChallengeActionRobotChallengeVerifiedBots = {
    search,
    ai_search,
    preview,
    monitor,
    other,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
