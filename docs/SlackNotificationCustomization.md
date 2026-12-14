

# SlackNotificationCustomization

A template's changes to an account Slack notification.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**enabled** | **Boolean** | Whether the account Slack notification posts for this template. It also needs to be on itself (`enabled`). |  |
|**customized** | **List&lt;SlackNotificationSetting&gt;** | The settings this template changes. The others follow the account Slack notification. |  |
|**createdAt** | **OffsetDateTime** | When the template first changed the Slack notification. |  |
|**updatedAt** | **OffsetDateTime** | When the template's changes last changed. |  |



