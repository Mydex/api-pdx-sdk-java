

# CalendarEventCommonRequestBodyFields

Common fields shared across all calendar event types

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**title** | **String** | Title of the event |  [optional] |
|**description** | **String** | Detailed description of the event |  [optional] |
|**startTimestamp** | **Long** | Start date and time as Unix timestamp |  [optional] |
|**endTimestamp** | **Long** | End date and time as Unix timestamp |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) | Status of the event |  [optional] |
|**organiser** | **String** | Creator of the event |  [optional] |
|**attendee** | **String** | Person attending the event |  [optional] |
|**location** | **String** | Event location |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| INVITED | &quot;INVITED&quot; |
| TENTATIVE | &quot;TENTATIVE&quot; |
| CONFIRMED | &quot;CONFIRMED&quot; |
| REJECTED | &quot;REJECTED&quot; |
| CANCELLED | &quot;CANCELLED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



