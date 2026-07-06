

# CalendarAppointmentCreateRequestBody

Fields for creating a calendar event of type 'Appointment'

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
|**context** | [**ContextEnum**](#ContextEnum) | The context the appointment belongs to e.g. a referral |  |
|**contextId** | **Integer** | The id of the specific context record that this appointment relates to e.g. the referral id |  |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| INVITED | &quot;INVITED&quot; |
| TENTATIVE | &quot;TENTATIVE&quot; |
| CONFIRMED | &quot;CONFIRMED&quot; |
| REJECTED | &quot;REJECTED&quot; |
| CANCELLED | &quot;CANCELLED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: ContextEnum

| Name | Value |
|---- | -----|
| REFERRAL | &quot;referral&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



