

# OpenSupportTicketRequest

A problem that blocks the user, a wrong result or a question for the DocSpring team. Never include secrets, credentials or your users' data.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**title** | **String** | One line, written like an issue title. |  |
|**kind** | **SupportReportKind** | What kind of problem this is. |  |
|**category** | **SupportReportCategory** | The part of DocSpring this is about. |  [optional] |
|**description** | **String** | What was tried, what was expected and what happened. |  |
|**impact** | **SupportReportImpact** | `blocked`: the task could not be done. `worked_around`: it was done another way. `friction`: it was only slower. |  [optional] |
|**task** | **String** | What the user asked for, in a short phrase. |  [optional] |
|**requestIds** | **List&lt;String&gt;** | The request IDs of the requests that went wrong: `error.request_id` in an error response, or any response's `X-Request-Id` header. |  [optional] |
|**tool** | **String** | The API operation, MCP tool or CLI command involved. |  [optional] |
|**error** | **String** | The exact error text. |  [optional] |
|**suggestion** | **String** | What would have helped. |  [optional] |
|**source** | **SupportReportSource** | `user`: the user asked for this to be sent. `agent` (the default): an AI agent noticed the problem itself. |  [optional] |
|**session** | **String** | A label the sender chooses for its work, such as a session ID, a branch or a task name. When an account runs several agents at once, each can list only the tickets opened with its own label. |  [optional] |
|**agent** | [**SupportReportAgent**](SupportReportAgent.md) | The AI agent sending this, as it describes itself. Stored as unverified. |  [optional] |



