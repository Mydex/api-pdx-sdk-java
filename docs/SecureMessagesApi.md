# SecureMessagesApi

All URIs are relative to *https://api.mydex.org*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getSecureMessageConversation**](SecureMessagesApi.md#getSecureMessageConversation) | **GET** /secure-messages/conversation | Retrieve all secure messages for a given conversation. |
| [**postSecureMessageReceive**](SecureMessagesApi.md#postSecureMessageReceive) | **POST** /secure-messages/receive | Supports sending a message to the member&#39;s PDS. |
| [**postSecureMessageSend**](SecureMessagesApi.md#postSecureMessageSend) | **POST** /secure-messages/send | Supports sending a message from the member&#39;s PDS. |


<a id="getSecureMessageConversation"></a>
# **getSecureMessageConversation**
> SecureMessageConversationResponse getSecureMessageConversation(connectionToken, uid, conId, conversationId)

Retrieve all secure messages for a given conversation.

Returns a list of secure messages that form part of a conversation.

### Example
```java
// Import classes:
import org.mydex.api.pdx.sdk.ApiClient;
import org.mydex.api.pdx.sdk.ApiException;
import org.mydex.api.pdx.sdk.Configuration;
import org.mydex.api.pdx.sdk.auth.*;
import org.mydex.api.pdx.sdk.models.*;
import org.mydex.api.pdx.sdk.api.SecureMessagesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.mydex.org");
    
    // Configure OAuth2 access token for authorization: oauth2
    OAuth oauth2 = (OAuth) defaultClient.getAuthentication("oauth2");
    oauth2.setAccessToken("YOUR ACCESS TOKEN");

    SecureMessagesApi apiInstance = new SecureMessagesApi(defaultClient);
    String connectionToken = "abc123xyz456"; // String | Member's Connection Key
    String uid = "1234"; // String | The unique ID of a mydex member
    String conId = "1234-67890"; // String | The connection_id is a shared id between a connection and a member. It is a hyphenated combination of the member UID and the Dedicated Connection NID.
    String conversationId = "referral-123"; // String | The specific ID of the conversation that groups messages together
    try {
      SecureMessageConversationResponse result = apiInstance.getSecureMessageConversation(connectionToken, uid, conId, conversationId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling SecureMessagesApi#getSecureMessageConversation");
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
| **conversationId** | **String**| The specific ID of the conversation that groups messages together | |

### Return type

[**SecureMessageConversationResponse**](SecureMessageConversationResponse.md)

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

<a id="postSecureMessageReceive"></a>
# **postSecureMessageReceive**
> CreateResponse postSecureMessageReceive(connectionToken, uid, conId, secureMessageReceiveRequest)

Supports sending a message to the member&#39;s PDS.

Creates a new received message in the member&#39;s PDS.

### Example
```java
// Import classes:
import org.mydex.api.pdx.sdk.ApiClient;
import org.mydex.api.pdx.sdk.ApiException;
import org.mydex.api.pdx.sdk.Configuration;
import org.mydex.api.pdx.sdk.auth.*;
import org.mydex.api.pdx.sdk.models.*;
import org.mydex.api.pdx.sdk.api.SecureMessagesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.mydex.org");
    
    // Configure OAuth2 access token for authorization: oauth2
    OAuth oauth2 = (OAuth) defaultClient.getAuthentication("oauth2");
    oauth2.setAccessToken("YOUR ACCESS TOKEN");

    SecureMessagesApi apiInstance = new SecureMessagesApi(defaultClient);
    String connectionToken = "abc123xyz456"; // String | Member's Connection Key
    String uid = "1234"; // String | The unique ID of a mydex member
    String conId = "1234-67890"; // String | The connection_id is a shared id between a connection and a member. It is a hyphenated combination of the member UID and the Dedicated Connection NID.
    SecureMessageReceiveRequest secureMessageReceiveRequest = new SecureMessageReceiveRequest(); // SecureMessageReceiveRequest | 
    try {
      CreateResponse result = apiInstance.postSecureMessageReceive(connectionToken, uid, conId, secureMessageReceiveRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling SecureMessagesApi#postSecureMessageReceive");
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
| **secureMessageReceiveRequest** | [**SecureMessageReceiveRequest**](SecureMessageReceiveRequest.md)|  | [optional] |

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

<a id="postSecureMessageSend"></a>
# **postSecureMessageSend**
> CreateResponse postSecureMessageSend(connectionToken, uid, conId, secureMessageSendRequest)

Supports sending a message from the member&#39;s PDS.

Creates a new sent message in the member&#39;s PDS.

### Example
```java
// Import classes:
import org.mydex.api.pdx.sdk.ApiClient;
import org.mydex.api.pdx.sdk.ApiException;
import org.mydex.api.pdx.sdk.Configuration;
import org.mydex.api.pdx.sdk.auth.*;
import org.mydex.api.pdx.sdk.models.*;
import org.mydex.api.pdx.sdk.api.SecureMessagesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.mydex.org");
    
    // Configure OAuth2 access token for authorization: oauth2
    OAuth oauth2 = (OAuth) defaultClient.getAuthentication("oauth2");
    oauth2.setAccessToken("YOUR ACCESS TOKEN");

    SecureMessagesApi apiInstance = new SecureMessagesApi(defaultClient);
    String connectionToken = "abc123xyz456"; // String | Member's Connection Key
    String uid = "1234"; // String | The unique ID of a mydex member
    String conId = "1234-67890"; // String | The connection_id is a shared id between a connection and a member. It is a hyphenated combination of the member UID and the Dedicated Connection NID.
    SecureMessageSendRequest secureMessageSendRequest = new SecureMessageSendRequest(); // SecureMessageSendRequest | 
    try {
      CreateResponse result = apiInstance.postSecureMessageSend(connectionToken, uid, conId, secureMessageSendRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling SecureMessagesApi#postSecureMessageSend");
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
| **secureMessageSendRequest** | [**SecureMessageSendRequest**](SecureMessageSendRequest.md)|  | [optional] |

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

