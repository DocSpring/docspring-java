

# AskSupportHelpRequest

A question about DocSpring. Never include secrets, credentials or your users' data.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**question** | **String** | What you want to know, in a sentence or two. For a follow-up, send the questions and answers so far as `conversation`. |  |
|**tool** | **String** | The API operation, MCP tool or CLI command involved, if any. |  [optional] |
|**error** | **String** | The exact error text, if any. |  [optional] |
|**conversation** | [**List&lt;SupportHelpTurn&gt;**](SupportHelpTurn.md) | For a chat: the questions and answers so far, oldest first, when `question` follows on from them. At most 40 turns: start a new conversation after that. |  [optional] |



