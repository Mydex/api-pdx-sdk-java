

# ReferralListResponseReferralsInner


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **Integer** |  |  [optional] |
|**serviceIdentifier** | **UUID** | A UUIDv4 that uniquely identifies the service this referral relates to |  [optional] |
|**createdTimestamp** | **Long** |  |  [optional] |
|**serviceId** | **Integer** |  |  [optional] |
|**serviceName** | **String** |  |  [optional] |
|**serviceDescription** | **String** |  |  [optional] |
|**serviceContactNumber** | **String** |  |  [optional] |
|**serviceEmail** | **String** |  |  [optional] |
|**serviceUrl** | **String** |  |  [optional] |
|**type** | **String** |  |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) |  |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| REFERRED | &quot;Referred&quot; |
| IN_PROGRESS | &quot;In Progress&quot; |
| ACCEPTED | &quot;Accepted&quot; |
| REJECTED | &quot;Rejected&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



