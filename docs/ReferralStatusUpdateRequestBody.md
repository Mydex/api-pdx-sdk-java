

# ReferralStatusUpdateRequestBody

Fields for updating the status of a referral (e.g. from 'Referred' to 'Accepted')

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **Integer** | ID of the referral to be updated |  |
|**status** | [**StatusEnum**](#StatusEnum) | Status the referral is to be updated to |  |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| REFERRED | &quot;Referred&quot; |
| IN_PROGRESS | &quot;In Progress&quot; |
| ACCEPTED | &quot;Accepted&quot; |
| REJECTED | &quot;Rejected&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



