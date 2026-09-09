

# AddReferralData

Referral data object containing the service identifier and common referral fields

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**serviceId** | **Integer** | ID of the service being referred to |  [optional] |
|**serviceIdentifier** | **UUID** | A UUIDv4 that uniquely identifies the service this referral relates to |  |
|**referreeBackground** | **String** | Background information about the referree |  [optional] |
|**referreeRequirements** | **String** | Requirements of the referree |  [optional] |
|**referreeAvailability** | [**ReferralCommonRequestBodyFieldsReferreeAvailability**](ReferralCommonRequestBodyFieldsReferreeAvailability.md) |  |  [optional] |
|**referrerName** | **String** | Name of the person making the referral |  [optional] |
|**serviceName** | **String** | Name of the service |  [optional] |
|**serviceDescription** | **String** | Description of the service |  [optional] |
|**serviceUrl** | **URI** | URL of the service |  [optional] |
|**serviceEmail** | **String** | Email address of the service |  [optional] |
|**contactNumber** | **String** | Contact number for the service |  [optional] |
|**memo** | **String** | Internal memo or notes |  [optional] |
|**startTime** | **Long** | Start time as a Unix timestamp |  [optional] |



