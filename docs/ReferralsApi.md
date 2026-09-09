# ReferralsApi

All URIs are relative to *https://api.mydex.org*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**addReferral**](ReferralsApi.md#addReferral) | **POST** /referrals/add | Initiates a referral to a remote DSSA. |
| [**getAllReferrals**](ReferralsApi.md#getAllReferrals) | **GET** /referrals/read-all | Retrieve rall referrals for a given member. |
| [**getSingleReferral**](ReferralsApi.md#getSingleReferral) | **GET** /referrals/read-single | Retrieve a single referral by id for a given member. |
| [**postSelfReferral**](ReferralsApi.md#postSelfReferral) | **POST** /referrals/self-refer | Supports self-referral. |
| [**updateReferralStatus**](ReferralsApi.md#updateReferralStatus) | **PUT** /referrals/update-status | Supports updating the status of a referral. |


<a id="addReferral"></a>
# **addReferral**
> AddReferralResponse addReferral(connectionToken, uid, conId, addReferralRequestBody)

Initiates a referral to a remote DSSA.

Creates a new referral in the member&#39;s PDS targeting a remote service identified by a DSSA UUID. If the member is already connected to the remote DSSA the referral is created with status &#39;complete&#39; and the remote service is notified. If the member is not connected the referral is created with status &#39;pending&#39; and either an FTC URL is returned (member_present&#x3D;true) or a notification is sent to the member (member_present&#x3D;false).

### Example
```java
// Import classes:
import org.mydex.api.pdx.sdk.ApiClient;
import org.mydex.api.pdx.sdk.ApiException;
import org.mydex.api.pdx.sdk.Configuration;
import org.mydex.api.pdx.sdk.auth.*;
import org.mydex.api.pdx.sdk.models.*;
import org.mydex.api.pdx.sdk.api.ReferralsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.mydex.org");
    
    // Configure OAuth2 access token for authorization: oauth2
    OAuth oauth2 = (OAuth) defaultClient.getAuthentication("oauth2");
    oauth2.setAccessToken("YOUR ACCESS TOKEN");

    ReferralsApi apiInstance = new ReferralsApi(defaultClient);
    String connectionToken = "abc123xyz456"; // String | Member's Connection Key
    String uid = "1234"; // String | The unique ID of a mydex member
    String conId = "1234-67890"; // String | The connection_id is a shared id between a connection and a member. It is a hyphenated combination of the member UID and the Dedicated Connection NID.
    AddReferralRequestBody addReferralRequestBody = new AddReferralRequestBody(); // AddReferralRequestBody | 
    try {
      AddReferralResponse result = apiInstance.addReferral(connectionToken, uid, conId, addReferralRequestBody);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ReferralsApi#addReferral");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **connectionToken** | **String**| Member&#39;s Connection Key | |
| **uid** | **String**| The unique ID of a mydex member | |
| **conId** | **String**| The connection_id is a shared id between a connection and a member. It is a hyphenated combination of the member UID and the Dedicated Connection NID. | |
| **addReferralRequestBody** | [**AddReferralRequestBody**](AddReferralRequestBody.md)|  | [optional] |

### Return type

[**AddReferralResponse**](AddReferralResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Referral created successfully. Response shape varies depending on member connection status. |  -  |
| **400** | Bad Request |  -  |
| **401** | Unauthorized |  -  |

<a id="getAllReferrals"></a>
# **getAllReferrals**
> ReferralListResponse getAllReferrals(connectionToken, uid, conId)

Retrieve rall referrals for a given member.

Returns a list of referrals.

### Example
```java
// Import classes:
import org.mydex.api.pdx.sdk.ApiClient;
import org.mydex.api.pdx.sdk.ApiException;
import org.mydex.api.pdx.sdk.Configuration;
import org.mydex.api.pdx.sdk.auth.*;
import org.mydex.api.pdx.sdk.models.*;
import org.mydex.api.pdx.sdk.api.ReferralsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.mydex.org");
    
    // Configure OAuth2 access token for authorization: oauth2
    OAuth oauth2 = (OAuth) defaultClient.getAuthentication("oauth2");
    oauth2.setAccessToken("YOUR ACCESS TOKEN");

    ReferralsApi apiInstance = new ReferralsApi(defaultClient);
    String connectionToken = "abc123xyz456"; // String | Member's Connection Key
    String uid = "1234"; // String | The unique ID of a mydex member
    String conId = "1234-67890"; // String | The connection_id is a shared id between a connection and a member. It is a hyphenated combination of the member UID and the Dedicated Connection NID.
    try {
      ReferralListResponse result = apiInstance.getAllReferrals(connectionToken, uid, conId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ReferralsApi#getAllReferrals");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **connectionToken** | **String**| Member&#39;s Connection Key | |
| **uid** | **String**| The unique ID of a mydex member | |
| **conId** | **String**| The connection_id is a shared id between a connection and a member. It is a hyphenated combination of the member UID and the Dedicated Connection NID. | |

### Return type

[**ReferralListResponse**](ReferralListResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **401** | Unauthorized |  -  |

<a id="getSingleReferral"></a>
# **getSingleReferral**
> ReferralSingleResponse getSingleReferral(connectionToken, uid, conId, id)

Retrieve a single referral by id for a given member.

Returns the requested referral.

### Example
```java
// Import classes:
import org.mydex.api.pdx.sdk.ApiClient;
import org.mydex.api.pdx.sdk.ApiException;
import org.mydex.api.pdx.sdk.Configuration;
import org.mydex.api.pdx.sdk.auth.*;
import org.mydex.api.pdx.sdk.models.*;
import org.mydex.api.pdx.sdk.api.ReferralsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.mydex.org");
    
    // Configure OAuth2 access token for authorization: oauth2
    OAuth oauth2 = (OAuth) defaultClient.getAuthentication("oauth2");
    oauth2.setAccessToken("YOUR ACCESS TOKEN");

    ReferralsApi apiInstance = new ReferralsApi(defaultClient);
    String connectionToken = "abc123xyz456"; // String | Member's Connection Key
    String uid = "1234"; // String | The unique ID of a mydex member
    String conId = "1234-67890"; // String | The connection_id is a shared id between a connection and a member. It is a hyphenated combination of the member UID and the Dedicated Connection NID.
    String id = "1234"; // String | The record id requested.
    try {
      ReferralSingleResponse result = apiInstance.getSingleReferral(connectionToken, uid, conId, id);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ReferralsApi#getSingleReferral");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **connectionToken** | **String**| Member&#39;s Connection Key | |
| **uid** | **String**| The unique ID of a mydex member | |
| **conId** | **String**| The connection_id is a shared id between a connection and a member. It is a hyphenated combination of the member UID and the Dedicated Connection NID. | |
| **id** | **String**| The record id requested. | |

### Return type

[**ReferralSingleResponse**](ReferralSingleResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **401** | Unauthorized |  -  |

<a id="postSelfReferral"></a>
# **postSelfReferral**
> CreateResponse postSelfReferral(connectionToken, uid, conId, selfReferralRequestBody)

Supports self-referral.

Creates a new referral of type &#39;Self Referred&#39; in the member&#39;s PDS.

### Example
```java
// Import classes:
import org.mydex.api.pdx.sdk.ApiClient;
import org.mydex.api.pdx.sdk.ApiException;
import org.mydex.api.pdx.sdk.Configuration;
import org.mydex.api.pdx.sdk.auth.*;
import org.mydex.api.pdx.sdk.models.*;
import org.mydex.api.pdx.sdk.api.ReferralsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.mydex.org");
    
    // Configure OAuth2 access token for authorization: oauth2
    OAuth oauth2 = (OAuth) defaultClient.getAuthentication("oauth2");
    oauth2.setAccessToken("YOUR ACCESS TOKEN");

    ReferralsApi apiInstance = new ReferralsApi(defaultClient);
    String connectionToken = "abc123xyz456"; // String | Member's Connection Key
    String uid = "1234"; // String | The unique ID of a mydex member
    String conId = "1234-67890"; // String | The connection_id is a shared id between a connection and a member. It is a hyphenated combination of the member UID and the Dedicated Connection NID.
    SelfReferralRequestBody selfReferralRequestBody = new SelfReferralRequestBody(); // SelfReferralRequestBody | 
    try {
      CreateResponse result = apiInstance.postSelfReferral(connectionToken, uid, conId, selfReferralRequestBody);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ReferralsApi#postSelfReferral");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **connectionToken** | **String**| Member&#39;s Connection Key | |
| **uid** | **String**| The unique ID of a mydex member | |
| **conId** | **String**| The connection_id is a shared id between a connection and a member. It is a hyphenated combination of the member UID and the Dedicated Connection NID. | |
| **selfReferralRequestBody** | [**SelfReferralRequestBody**](SelfReferralRequestBody.md)|  | [optional] |

### Return type

[**CreateResponse**](CreateResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successfully created record. |  -  |
| **400** | Bad Request |  -  |
| **401** | Unauthorized |  -  |

<a id="updateReferralStatus"></a>
# **updateReferralStatus**
> UpdateResponse updateReferralStatus(connectionToken, uid, conId, referralStatusUpdateRequestBody)

Supports updating the status of a referral.

Updates the status of a member&#39;s referral specified by id. For example, having been referred to a service, the status is set by default to &#39;Referred&#39; and this route enables it to be updated to &#39;Accepted&#39; or &#39;Rejected&#39;

### Example
```java
// Import classes:
import org.mydex.api.pdx.sdk.ApiClient;
import org.mydex.api.pdx.sdk.ApiException;
import org.mydex.api.pdx.sdk.Configuration;
import org.mydex.api.pdx.sdk.auth.*;
import org.mydex.api.pdx.sdk.models.*;
import org.mydex.api.pdx.sdk.api.ReferralsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.mydex.org");
    
    // Configure OAuth2 access token for authorization: oauth2
    OAuth oauth2 = (OAuth) defaultClient.getAuthentication("oauth2");
    oauth2.setAccessToken("YOUR ACCESS TOKEN");

    ReferralsApi apiInstance = new ReferralsApi(defaultClient);
    String connectionToken = "abc123xyz456"; // String | Member's Connection Key
    String uid = "1234"; // String | The unique ID of a mydex member
    String conId = "1234-67890"; // String | The connection_id is a shared id between a connection and a member. It is a hyphenated combination of the member UID and the Dedicated Connection NID.
    ReferralStatusUpdateRequestBody referralStatusUpdateRequestBody = new ReferralStatusUpdateRequestBody(); // ReferralStatusUpdateRequestBody | 
    try {
      UpdateResponse result = apiInstance.updateReferralStatus(connectionToken, uid, conId, referralStatusUpdateRequestBody);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ReferralsApi#updateReferralStatus");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **connectionToken** | **String**| Member&#39;s Connection Key | |
| **uid** | **String**| The unique ID of a mydex member | |
| **conId** | **String**| The connection_id is a shared id between a connection and a member. It is a hyphenated combination of the member UID and the Dedicated Connection NID. | |
| **referralStatusUpdateRequestBody** | [**ReferralStatusUpdateRequestBody**](ReferralStatusUpdateRequestBody.md)|  | [optional] |

### Return type

[**UpdateResponse**](UpdateResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successfully created record. |  -  |
| **400** | Bad Request |  -  |
| **401** | Unauthorized |  -  |

