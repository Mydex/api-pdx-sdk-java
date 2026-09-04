

# TimelineItemReferral

A single timeline item representing a referral

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**featureBlock** | **String** | Type of feature block this timeline item belongs to |  [optional] |
|**featureBlockId** | **Integer** | ID of the feature block record i.e. the referral id |  [optional] |
|**serviceIdentifier** | **UUID** | A UUIDv4 that uniquely identifies the service this referral relates to |  [optional] |
|**instance** | **String** |  |  [optional] |
|**source** | **String** | The context within which this record was created i.e. the specific connection |  [optional] |
|**createdTimestamp** | **Long** |  |  [optional] |
|**updatedTimestamp** | **Long** |  |  [optional] |
|**serviceId** | **Integer** | The id of the service that the referral relates to |  [optional] |
|**serviceName** | **String** |  |  [optional] |
|**serviceDescription** | **String** |  |  [optional] |
|**serviceUrl** | **String** |  |  [optional] |
|**serviceEmail** | **String** |  |  [optional] |
|**contactName** | **String** |  |  [optional] |
|**contactTitle** | **String** |  |  [optional] |
|**contactNumber** | **String** |  |  [optional] |
|**referrerName** | **String** |  |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) |  |  [optional] |
|**externalId** | **String** |  |  [optional] |
|**startTime** | **Long** |  |  [optional] |
|**endTime** | **Long** |  |  [optional] |
|**isProcessed** | **Boolean** |  |  [optional] |
|**completeTime** | **Integer** |  |  [optional] |
|**memo** | **String** |  |  [optional] |
|**duration** | **String** |  |  [optional] |
|**referreeBackground** | **String** |  |  [optional] |
|**referreeRequirements** | **String** |  |  [optional] |
|**referreeAvailability** | **Object** | Availability of the referree in AM/PM slots |  [optional] |
|**type** | **String** |  |  [optional] |
|**startTimestamp** | **String** |  |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| REFERRED | &quot;Referred&quot; |
| IN_PROGRESS | &quot;In Progress&quot; |
| ACCEPTED | &quot;Accepted&quot; |
| REJECTED | &quot;Rejected&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



