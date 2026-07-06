# CalendarApi

All URIs are relative to *https://api.mydex.org*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**deleteCalendarEvent**](CalendarApi.md#deleteCalendarEvent) | **DELETE** /calendar/delete-event | Supports deleting a calendar-event. |
| [**getCalendarAppointments**](CalendarApi.md#getCalendarAppointments) | **GET** /calendar/get-appointments | Retrieve appointments for a given context |
| [**getCalendarEvents**](CalendarApi.md#getCalendarEvents) | **GET** /calendar/get-events | Retrieve calendar events |
| [**postCalendarAppointment**](CalendarApi.md#postCalendarAppointment) | **POST** /calendar/add-appointment | Supports adding a calendar-appointment. |
| [**postCalendarEvent**](CalendarApi.md#postCalendarEvent) | **POST** /calendar/add-event | Supports adding a calendar-event. |
| [**putCalendarEvent**](CalendarApi.md#putCalendarEvent) | **PUT** /calendar/update-event | Supports updating a calendar-event. |


<a id="deleteCalendarEvent"></a>
# **deleteCalendarEvent**
> DeleteResponse deleteCalendarEvent(connectionToken, uid, conId, calendarEventDeleteRequestBody)

Supports deleting a calendar-event.

Deletes an event in the user&#39;s calendar.

### Example
```java
// Import classes:
import org.mydex.api.pdx.sdk.ApiClient;
import org.mydex.api.pdx.sdk.ApiException;
import org.mydex.api.pdx.sdk.Configuration;
import org.mydex.api.pdx.sdk.auth.*;
import org.mydex.api.pdx.sdk.models.*;
import org.mydex.api.pdx.sdk.api.CalendarApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.mydex.org");
    
    // Configure OAuth2 access token for authorization: oauth2
    OAuth oauth2 = (OAuth) defaultClient.getAuthentication("oauth2");
    oauth2.setAccessToken("YOUR ACCESS TOKEN");

    CalendarApi apiInstance = new CalendarApi(defaultClient);
    String connectionToken = "abc123xyz456"; // String | Member's Connection Key
    String uid = "1234"; // String | The unique ID of a mydex member
    String conId = "1234-67890"; // String | The connection_id is a shared id between a connection and a member. It is a hyphenated combination of the member UID and the Dedicated Connection NID.
    CalendarEventDeleteRequestBody calendarEventDeleteRequestBody = new CalendarEventDeleteRequestBody(); // CalendarEventDeleteRequestBody | 
    try {
      DeleteResponse result = apiInstance.deleteCalendarEvent(connectionToken, uid, conId, calendarEventDeleteRequestBody);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling CalendarApi#deleteCalendarEvent");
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
| **calendarEventDeleteRequestBody** | [**CalendarEventDeleteRequestBody**](CalendarEventDeleteRequestBody.md)|  | [optional] |

### Return type

[**DeleteResponse**](DeleteResponse.md)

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

<a id="getCalendarAppointments"></a>
# **getCalendarAppointments**
> GetAppointmentsResponse getCalendarAppointments(connectionToken, uid, conId, context, contextId)

Retrieve appointments for a given context

Returns a list of appointments filtered by context and context_id.

### Example
```java
// Import classes:
import org.mydex.api.pdx.sdk.ApiClient;
import org.mydex.api.pdx.sdk.ApiException;
import org.mydex.api.pdx.sdk.Configuration;
import org.mydex.api.pdx.sdk.auth.*;
import org.mydex.api.pdx.sdk.models.*;
import org.mydex.api.pdx.sdk.api.CalendarApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.mydex.org");
    
    // Configure OAuth2 access token for authorization: oauth2
    OAuth oauth2 = (OAuth) defaultClient.getAuthentication("oauth2");
    oauth2.setAccessToken("YOUR ACCESS TOKEN");

    CalendarApi apiInstance = new CalendarApi(defaultClient);
    String connectionToken = "abc123xyz456"; // String | Member's Connection Key
    String uid = "1234"; // String | The unique ID of a mydex member
    String conId = "1234-67890"; // String | The connection_id is a shared id between a connection and a member. It is a hyphenated combination of the member UID and the Dedicated Connection NID.
    String context = "referral"; // String | The context this belongs to
    Integer contextId = 123; // Integer | The specific ID of the context record
    try {
      GetAppointmentsResponse result = apiInstance.getCalendarAppointments(connectionToken, uid, conId, context, contextId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling CalendarApi#getCalendarAppointments");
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
| **context** | **String**| The context this belongs to | |
| **contextId** | **Integer**| The specific ID of the context record | |

### Return type

[**GetAppointmentsResponse**](GetAppointmentsResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Bad Request |  -  |
| **401** | Unauthorized |  -  |

<a id="getCalendarEvents"></a>
# **getCalendarEvents**
> GetEventsResponse getCalendarEvents(connectionToken, uid, conId)

Retrieve calendar events

Returns a list of calendar events.

### Example
```java
// Import classes:
import org.mydex.api.pdx.sdk.ApiClient;
import org.mydex.api.pdx.sdk.ApiException;
import org.mydex.api.pdx.sdk.Configuration;
import org.mydex.api.pdx.sdk.auth.*;
import org.mydex.api.pdx.sdk.models.*;
import org.mydex.api.pdx.sdk.api.CalendarApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.mydex.org");
    
    // Configure OAuth2 access token for authorization: oauth2
    OAuth oauth2 = (OAuth) defaultClient.getAuthentication("oauth2");
    oauth2.setAccessToken("YOUR ACCESS TOKEN");

    CalendarApi apiInstance = new CalendarApi(defaultClient);
    String connectionToken = "abc123xyz456"; // String | Member's Connection Key
    String uid = "1234"; // String | The unique ID of a mydex member
    String conId = "1234-67890"; // String | The connection_id is a shared id between a connection and a member. It is a hyphenated combination of the member UID and the Dedicated Connection NID.
    try {
      GetEventsResponse result = apiInstance.getCalendarEvents(connectionToken, uid, conId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling CalendarApi#getCalendarEvents");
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

[**GetEventsResponse**](GetEventsResponse.md)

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

<a id="postCalendarAppointment"></a>
# **postCalendarAppointment**
> CreateResponse postCalendarAppointment(connectionToken, uid, conId, calendarAppointmentCreateRequestBody)

Supports adding a calendar-appointment.

Creates a new appointment in the user&#39;s calendar. An appointment must be made within a specified context e.g. a &#39;Referral&#39;

### Example
```java
// Import classes:
import org.mydex.api.pdx.sdk.ApiClient;
import org.mydex.api.pdx.sdk.ApiException;
import org.mydex.api.pdx.sdk.Configuration;
import org.mydex.api.pdx.sdk.auth.*;
import org.mydex.api.pdx.sdk.models.*;
import org.mydex.api.pdx.sdk.api.CalendarApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.mydex.org");
    
    // Configure OAuth2 access token for authorization: oauth2
    OAuth oauth2 = (OAuth) defaultClient.getAuthentication("oauth2");
    oauth2.setAccessToken("YOUR ACCESS TOKEN");

    CalendarApi apiInstance = new CalendarApi(defaultClient);
    String connectionToken = "abc123xyz456"; // String | Member's Connection Key
    String uid = "1234"; // String | The unique ID of a mydex member
    String conId = "1234-67890"; // String | The connection_id is a shared id between a connection and a member. It is a hyphenated combination of the member UID and the Dedicated Connection NID.
    CalendarAppointmentCreateRequestBody calendarAppointmentCreateRequestBody = new CalendarAppointmentCreateRequestBody(); // CalendarAppointmentCreateRequestBody | 
    try {
      CreateResponse result = apiInstance.postCalendarAppointment(connectionToken, uid, conId, calendarAppointmentCreateRequestBody);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling CalendarApi#postCalendarAppointment");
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
| **calendarAppointmentCreateRequestBody** | [**CalendarAppointmentCreateRequestBody**](CalendarAppointmentCreateRequestBody.md)|  | [optional] |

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

<a id="postCalendarEvent"></a>
# **postCalendarEvent**
> CreateResponse postCalendarEvent(connectionToken, uid, conId, calendarEventCreateRequestBody)

Supports adding a calendar-event.

Creates a new event in the user&#39;s calendar.

### Example
```java
// Import classes:
import org.mydex.api.pdx.sdk.ApiClient;
import org.mydex.api.pdx.sdk.ApiException;
import org.mydex.api.pdx.sdk.Configuration;
import org.mydex.api.pdx.sdk.auth.*;
import org.mydex.api.pdx.sdk.models.*;
import org.mydex.api.pdx.sdk.api.CalendarApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.mydex.org");
    
    // Configure OAuth2 access token for authorization: oauth2
    OAuth oauth2 = (OAuth) defaultClient.getAuthentication("oauth2");
    oauth2.setAccessToken("YOUR ACCESS TOKEN");

    CalendarApi apiInstance = new CalendarApi(defaultClient);
    String connectionToken = "abc123xyz456"; // String | Member's Connection Key
    String uid = "1234"; // String | The unique ID of a mydex member
    String conId = "1234-67890"; // String | The connection_id is a shared id between a connection and a member. It is a hyphenated combination of the member UID and the Dedicated Connection NID.
    CalendarEventCreateRequestBody calendarEventCreateRequestBody = new CalendarEventCreateRequestBody(); // CalendarEventCreateRequestBody | 
    try {
      CreateResponse result = apiInstance.postCalendarEvent(connectionToken, uid, conId, calendarEventCreateRequestBody);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling CalendarApi#postCalendarEvent");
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
| **calendarEventCreateRequestBody** | [**CalendarEventCreateRequestBody**](CalendarEventCreateRequestBody.md)|  | [optional] |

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

<a id="putCalendarEvent"></a>
# **putCalendarEvent**
> UpdateResponse putCalendarEvent(connectionToken, uid, conId, calendarEventUpdateRequestBody)

Supports updating a calendar-event.

Updates an event in the user&#39;s calendar. For example, updating the &#39;status&#39; from &#39;INVITED&#39; to &#39;CONFIRMED&#39; when a user accepts the invitation to an appointment.

### Example
```java
// Import classes:
import org.mydex.api.pdx.sdk.ApiClient;
import org.mydex.api.pdx.sdk.ApiException;
import org.mydex.api.pdx.sdk.Configuration;
import org.mydex.api.pdx.sdk.auth.*;
import org.mydex.api.pdx.sdk.models.*;
import org.mydex.api.pdx.sdk.api.CalendarApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://api.mydex.org");
    
    // Configure OAuth2 access token for authorization: oauth2
    OAuth oauth2 = (OAuth) defaultClient.getAuthentication("oauth2");
    oauth2.setAccessToken("YOUR ACCESS TOKEN");

    CalendarApi apiInstance = new CalendarApi(defaultClient);
    String connectionToken = "abc123xyz456"; // String | Member's Connection Key
    String uid = "1234"; // String | The unique ID of a mydex member
    String conId = "1234-67890"; // String | The connection_id is a shared id between a connection and a member. It is a hyphenated combination of the member UID and the Dedicated Connection NID.
    CalendarEventUpdateRequestBody calendarEventUpdateRequestBody = new CalendarEventUpdateRequestBody(); // CalendarEventUpdateRequestBody | 
    try {
      UpdateResponse result = apiInstance.putCalendarEvent(connectionToken, uid, conId, calendarEventUpdateRequestBody);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling CalendarApi#putCalendarEvent");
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
| **calendarEventUpdateRequestBody** | [**CalendarEventUpdateRequestBody**](CalendarEventUpdateRequestBody.md)|  | [optional] |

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

