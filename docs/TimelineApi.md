# TimelineApi

All URIs are relative to *https://api.mydex.org*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getTimeline**](TimelineApi.md#getTimeline) | **GET** /timeline | Retrieve list of timeline items. |
| [**getTimelineItem**](TimelineApi.md#getTimelineItem) | **GET** /timeline/single-item | Retrieve a single timeline item. |


<a id="getTimeline"></a>
# **getTimeline**
> TimelineResponse getTimeline(connectionToken, uid, conId)

Retrieve list of timeline items.

Returns a list of timeline items which includes: referrals, calendar events and secure messages.

### Example
```java
// Import classes:
import org.mydex.api.pdx.sdk.ApiClient;
import org.mydex.api.pdx.sdk.ApiException;
import org.mydex.api.pdx.sdk.Configuration;
import org.mydex.api.pdx.sdk.auth.*;
import org.mydex.api.pdx.sdk.models.*;
import org.mydex.api.pdx.sdk.api.TimelineApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.mydex.org");
    
    // Configure OAuth2 access token for authorization: oauth2
    OAuth oauth2 = (OAuth) defaultClient.getAuthentication("oauth2");
    oauth2.setAccessToken("YOUR ACCESS TOKEN");

    TimelineApi apiInstance = new TimelineApi(defaultClient);
    String connectionToken = "abc123xyz456"; // String | Member's Connection Key
    String uid = "1234"; // String | The unique ID of a mydex member
    String conId = "1234-67890"; // String | The connection_id is a shared id between a connection and a member. It is a hyphenated combination of the member UID and the Dedicated Connection NID.
    try {
      TimelineResponse result = apiInstance.getTimeline(connectionToken, uid, conId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling TimelineApi#getTimeline");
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

[**TimelineResponse**](TimelineResponse.md)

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

<a id="getTimelineItem"></a>
# **getTimelineItem**
> TimelineSingleItemResponse getTimelineItem(connectionToken, uid, conId, featureBlock, featureBlockId)

Retrieve a single timeline item.

Returns a single timeline item based on feature block and feature block id requested e.g. a &#39;referral&#39; with id 123.

### Example
```java
// Import classes:
import org.mydex.api.pdx.sdk.ApiClient;
import org.mydex.api.pdx.sdk.ApiException;
import org.mydex.api.pdx.sdk.Configuration;
import org.mydex.api.pdx.sdk.auth.*;
import org.mydex.api.pdx.sdk.models.*;
import org.mydex.api.pdx.sdk.api.TimelineApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.mydex.org");
    
    // Configure OAuth2 access token for authorization: oauth2
    OAuth oauth2 = (OAuth) defaultClient.getAuthentication("oauth2");
    oauth2.setAccessToken("YOUR ACCESS TOKEN");

    TimelineApi apiInstance = new TimelineApi(defaultClient);
    String connectionToken = "abc123xyz456"; // String | Member's Connection Key
    String uid = "1234"; // String | The unique ID of a mydex member
    String conId = "1234-67890"; // String | The connection_id is a shared id between a connection and a member. It is a hyphenated combination of the member UID and the Dedicated Connection NID.
    String featureBlock = "referrals"; // String | The feature block the teimline item belongs to
    Integer featureBlockId = 123; // Integer | The specific ID of the record within the specified feature block e.g. if 'referrals' is the feature block, then this should be a specific referral id
    try {
      TimelineSingleItemResponse result = apiInstance.getTimelineItem(connectionToken, uid, conId, featureBlock, featureBlockId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling TimelineApi#getTimelineItem");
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
| **featureBlock** | **String**| The feature block the teimline item belongs to | [enum: referrals, secure_messages, calendar] |
| **featureBlockId** | **Integer**| The specific ID of the record within the specified feature block e.g. if &#39;referrals&#39; is the feature block, then this should be a specific referral id | |

### Return type

[**TimelineSingleItemResponse**](TimelineSingleItemResponse.md)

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

