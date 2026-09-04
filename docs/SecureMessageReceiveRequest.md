

# SecureMessageReceiveRequest

Request to receive a secure message

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**messageContent** | **String** | Content of the message |  |
|**conversationId** | **String** | ID of the conversation formatted like {context}-{context_id} where context is e.g. &#39;referral&#39; and context_id is the id of the specifc record in that context. |  |
|**serviceIdentifier** | **UUID** | A UUIDv4 that uniquely identifies the service this message relates to. Optional, but when present allows the SP to link the message to a specific service. |  [optional] |
|**serviceId** | **Integer** | ID of the service this message relates to. Optional. |  [optional] |
|**messageFrom** | **String** | Sender user ID |  |



