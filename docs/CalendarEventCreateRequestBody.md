

# CalendarEventCreateRequestBody

Fields for creating a generic calendar event

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**title** | **String** | Title of the event |  |
|**description** | **String** | Detailed description of the event |  [optional] |
|**startTimestamp** | **Long** | Start date and time as Unix timestamp |  |
|**endTimestamp** | **Long** | End date and time as Unix timestamp |  |
|**status** | [**StatusEnum**](#StatusEnum) | Status of the event |  |
|**organiser** | **String** | Creator of the event |  [optional] |
|**attendee** | **String** | Person attending the event |  [optional] |
|**location** | **String** | Event location |  [optional] |
|**type** | [**TypeEnum**](#TypeEnum) | Type of event |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| INVITED | &quot;INVITED&quot; |
| TENTATIVE | &quot;TENTATIVE&quot; |
| CONFIRMED | &quot;CONFIRMED&quot; |
| REJECTED | &quot;REJECTED&quot; |
| CANCELLED | &quot;CANCELLED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| APPOINTMENT | &quot;Appointment&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



