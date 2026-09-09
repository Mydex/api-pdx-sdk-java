

# AddReferralRequestBody

Fields for initiating a referral to a remote DSSA via /referrals/add

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**remoteDssaUuid** | **UUID** | UUIDv4 of the remote DSSA the referral is being made to |  |
|**memberPresent** | **Boolean** | Whether the member is present to complete the FTC flow. If true, an FTC URL is returned for immediate redirect. If false, a notification is sent to the member. |  |
|**returnTo** | **URI** | URL the member is redirected to after completing the FTC flow |  |
|**referralData** | [**AddReferralData**](AddReferralData.md) |  |  |



