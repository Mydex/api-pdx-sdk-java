

# SecureMessage

A single message within a conversation

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | Message ID |  [optional] |
|**conversationId** | **String** | Conversation identifier |  [optional] |
|**messageTo** | **String** | Recipient of the message (present on sent messages) |  [optional] |
|**messageFrom** | **String** | Sender of the message (present on received messages) |  [optional] |
|**timeSent** | **String** | Timestamp when message was sent |  [optional] |
|**timeReceived** | **String** | Timestamp when message was received |  [optional] |
|**messageContent** | **String** | Content of the message |  [optional] |
|**serviceIdentifier** | **UUID** | A UUIDv4 that uniquely identifies the service this message relates to, if one was provided |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) | Message status |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| SENT | &quot;sent&quot; |
| RECEIVED | &quot;received&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



