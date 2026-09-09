

# AddReferralResponse

Response from creating a referral via /referrals/add. The shape varies depending on member connection status: 'complete' when the member is already connected to the remote DSSA, 'pending' with url/qr when the member is present but not connected, and 'pending' with message when the member is not present and has been notified.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**success** | **Integer** | Indicates success |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) | &#39;complete&#39; when the member is already connected to the remote DSSA; &#39;pending&#39; when the member needs to complete the FTC flow |  [optional] |
|**message** | **String** | Present only when status is &#39;pending&#39;. Describes the pending action taken. |  [optional] |
|**url** | **URI** | FTC URL the member should be redirected to. Present only when status is &#39;pending&#39; and member_present is true. |  [optional] |
|**qr** | **String** | QR code data URI for the FTC URL. Present only when status is &#39;pending&#39; and member_present is true. |  [optional] |
|**referralId** | **Integer** | ID of the newly created referral |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| COMPLETE | &quot;complete&quot; |
| PENDING | &quot;pending&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



