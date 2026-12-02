# DefaultApi

All URIs are relative to *https://api.vectali.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**convertImage**](DefaultApi.md#convertImage) | **POST** /api/v1/vectorize | Convert a PNG, JPG, GIF, BMP or WebP into SVG |
| [**convertImageWithHttpInfo**](DefaultApi.md#convertImageWithHttpInfo) | **POST** /api/v1/vectorize | Convert a PNG, JPG, GIF, BMP or WebP into SVG |
| [**getAllowance**](DefaultApi.md#getAllowance) | **GET** /api/v1/billing | Read current account allowance |
| [**getAllowanceWithHttpInfo**](DefaultApi.md#getAllowanceWithHttpInfo) | **GET** /api/v1/billing | Read current account allowance |
| [**getVector**](DefaultApi.md#getVector) | **GET** /api/v1/files/{conversion_id}/{format} | Download an owned vector as SVG, PDF, EPS or DXF |
| [**getVectorWithHttpInfo**](DefaultApi.md#getVectorWithHttpInfo) | **GET** /api/v1/files/{conversion_id}/{format} | Download an owned vector as SVG, PDF, EPS or DXF |
| [**health**](DefaultApi.md#health) | **GET** /health | Check service availability |
| [**healthWithHttpInfo**](DefaultApi.md#healthWithHttpInfo) | **GET** /health | Check service availability |



## convertImage

> Conversion convertImage(image, idempotencyKey)

Convert a PNG, JPG, GIF, BMP or WebP into SVG

Use for user-requested vectorization. Maximum 10 MiB and 4000000 pixels (4096 per side). Requires remaining monthly API allowance or granted API credits. One successful request consumes one conversion. Reuse the same Idempotency-Key and image when retrying. Processing can take up to 240 seconds. Plan-based limits are shared across API keys, browser sessions, legacy routes and MCP. Starter permits 60 requests/minute, 6 conversion/export attempts/minute and one concurrent engine job; larger plans permit 120–300 requests/minute, 12–60 engine attempts/minute and two concurrent engine jobs. See x-vectali-plan-limits and https://vectali.com/docs/api-lifecycle/#rate-limits. PDF/EPS/DXF exports share the engine budget; saved SVG downloads do not. Attempts, including invalid requests and completed retries, count toward the minute budget. RateLimit-Limit, RateLimit-Remaining, RateLimit-Reset and RateLimit-Scope identify the applicable window; Retry-After accompanies 429. Concurrency limits return concurrency_limited and X-Concurrency-Limit. Photos and tiny details may need manual cleanup.

### Example

```java
// Import classes:
import com.vectali.client.ApiClient;
import com.vectali.client.ApiException;
import com.vectali.client.Configuration;
import com.vectali.client.auth.*;
import com.vectali.client.models.*;
import com.vectali.client.api.DefaultApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.vectali.com");
        
        // Configure HTTP bearer authorization: ApiKey
        HttpBearerAuth ApiKey = (HttpBearerAuth) defaultClient.getAuthentication("ApiKey");
        ApiKey.setBearerToken("BEARER TOKEN");

        DefaultApi apiInstance = new DefaultApi(defaultClient);
        File image = new File("/path/to/file"); // File | PNG, JPG, GIF, BMP or WebP, up to 10485760 bytes and 4000000 pixels (4096 per side).
        String idempotencyKey = "idempotencyKey_example"; // String | Recommended: reuse the same key with identical image bytes when retrying. Different bytes with a completed key return 409 idempotency_conflict. Omission creates a fresh key per call.
        try {
            Conversion result = apiInstance.convertImage(image, idempotencyKey);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling DefaultApi#convertImage");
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
| **image** | **File**| PNG, JPG, GIF, BMP or WebP, up to 10485760 bytes and 4000000 pixels (4096 per side). | |
| **idempotencyKey** | **String**| Recommended: reuse the same key with identical image bytes when retrying. Different bytes with a completed key return 409 idempotency_conflict. Omission creates a fresh key per call. | [optional] |

### Return type

[**Conversion**](Conversion.md)


### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **400** | Invalid request |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **401** | Invalid or revoked credentials |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **402** | API allowance required |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **403** | Origin or account not permitted |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **409** | Conversion in progress or idempotency conflict |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **413** | Image too large |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **415** | Unsupported image format |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **422** | Image could not be processed |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **429** | Rate or concurrency limited; wait before retrying |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  * Retry-After - Seconds to wait before retrying. <br>  |
| **500** | Unexpected service error |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **502** | Engine failure |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **503** | Service temporarily unavailable |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  * Retry-After - Seconds to wait before retrying. <br>  |

## convertImageWithHttpInfo

> ApiResponse<Conversion> convertImageWithHttpInfo(image, idempotencyKey)

Convert a PNG, JPG, GIF, BMP or WebP into SVG

Use for user-requested vectorization. Maximum 10 MiB and 4000000 pixels (4096 per side). Requires remaining monthly API allowance or granted API credits. One successful request consumes one conversion. Reuse the same Idempotency-Key and image when retrying. Processing can take up to 240 seconds. Plan-based limits are shared across API keys, browser sessions, legacy routes and MCP. Starter permits 60 requests/minute, 6 conversion/export attempts/minute and one concurrent engine job; larger plans permit 120–300 requests/minute, 12–60 engine attempts/minute and two concurrent engine jobs. See x-vectali-plan-limits and https://vectali.com/docs/api-lifecycle/#rate-limits. PDF/EPS/DXF exports share the engine budget; saved SVG downloads do not. Attempts, including invalid requests and completed retries, count toward the minute budget. RateLimit-Limit, RateLimit-Remaining, RateLimit-Reset and RateLimit-Scope identify the applicable window; Retry-After accompanies 429. Concurrency limits return concurrency_limited and X-Concurrency-Limit. Photos and tiny details may need manual cleanup.

### Example

```java
// Import classes:
import com.vectali.client.ApiClient;
import com.vectali.client.ApiException;
import com.vectali.client.ApiResponse;
import com.vectali.client.Configuration;
import com.vectali.client.auth.*;
import com.vectali.client.models.*;
import com.vectali.client.api.DefaultApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.vectali.com");
        
        // Configure HTTP bearer authorization: ApiKey
        HttpBearerAuth ApiKey = (HttpBearerAuth) defaultClient.getAuthentication("ApiKey");
        ApiKey.setBearerToken("BEARER TOKEN");

        DefaultApi apiInstance = new DefaultApi(defaultClient);
        File image = new File("/path/to/file"); // File | PNG, JPG, GIF, BMP or WebP, up to 10485760 bytes and 4000000 pixels (4096 per side).
        String idempotencyKey = "idempotencyKey_example"; // String | Recommended: reuse the same key with identical image bytes when retrying. Different bytes with a completed key return 409 idempotency_conflict. Omission creates a fresh key per call.
        try {
            ApiResponse<Conversion> response = apiInstance.convertImageWithHttpInfo(image, idempotencyKey);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling DefaultApi#convertImage");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **image** | **File**| PNG, JPG, GIF, BMP or WebP, up to 10485760 bytes and 4000000 pixels (4096 per side). | |
| **idempotencyKey** | **String**| Recommended: reuse the same key with identical image bytes when retrying. Different bytes with a completed key return 409 idempotency_conflict. Omission creates a fresh key per call. | [optional] |

### Return type

ApiResponse<[**Conversion**](Conversion.md)>


### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **400** | Invalid request |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **401** | Invalid or revoked credentials |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **402** | API allowance required |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **403** | Origin or account not permitted |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **409** | Conversion in progress or idempotency conflict |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **413** | Image too large |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **415** | Unsupported image format |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **422** | Image could not be processed |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **429** | Rate or concurrency limited; wait before retrying |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  * Retry-After - Seconds to wait before retrying. <br>  |
| **500** | Unexpected service error |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **502** | Engine failure |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **503** | Service temporarily unavailable |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  * Retry-After - Seconds to wait before retrying. <br>  |


## getAllowance

> BillingSummary getAllowance()

Read current account allowance

Read monthly API allowance (apiStarter.remaining), free lifetime API trial conversions (freeApiConversions.remaining), and total non-subscription API credits (apiCredits.available, which combines free trial conversions and apiCredits.granted). Total available conversions is apiStarter.remaining + apiCredits.available; free trials and granted credits work without a subscription. No purchases or changes. Account request limits depend on the active API plan and are shared with legacy routes and MCP; see x-vectali-plan-limits.

### Example

```java
// Import classes:
import com.vectali.client.ApiClient;
import com.vectali.client.ApiException;
import com.vectali.client.Configuration;
import com.vectali.client.auth.*;
import com.vectali.client.models.*;
import com.vectali.client.api.DefaultApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.vectali.com");
        
        // Configure HTTP bearer authorization: ApiKey
        HttpBearerAuth ApiKey = (HttpBearerAuth) defaultClient.getAuthentication("ApiKey");
        ApiKey.setBearerToken("BEARER TOKEN");

        DefaultApi apiInstance = new DefaultApi(defaultClient);
        try {
            BillingSummary result = apiInstance.getAllowance();
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling DefaultApi#getAllowance");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**BillingSummary**](BillingSummary.md)


### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **401** | Invalid or revoked credentials |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **403** | Origin or account not permitted |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **429** | Rate or concurrency limited; wait before retrying |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  * Retry-After - Seconds to wait before retrying. <br>  |
| **500** | Unexpected service error |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **503** | Service temporarily unavailable |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  * Retry-After - Seconds to wait before retrying. <br>  |

## getAllowanceWithHttpInfo

> ApiResponse<BillingSummary> getAllowanceWithHttpInfo()

Read current account allowance

Read monthly API allowance (apiStarter.remaining), free lifetime API trial conversions (freeApiConversions.remaining), and total non-subscription API credits (apiCredits.available, which combines free trial conversions and apiCredits.granted). Total available conversions is apiStarter.remaining + apiCredits.available; free trials and granted credits work without a subscription. No purchases or changes. Account request limits depend on the active API plan and are shared with legacy routes and MCP; see x-vectali-plan-limits.

### Example

```java
// Import classes:
import com.vectali.client.ApiClient;
import com.vectali.client.ApiException;
import com.vectali.client.ApiResponse;
import com.vectali.client.Configuration;
import com.vectali.client.auth.*;
import com.vectali.client.models.*;
import com.vectali.client.api.DefaultApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.vectali.com");
        
        // Configure HTTP bearer authorization: ApiKey
        HttpBearerAuth ApiKey = (HttpBearerAuth) defaultClient.getAuthentication("ApiKey");
        ApiKey.setBearerToken("BEARER TOKEN");

        DefaultApi apiInstance = new DefaultApi(defaultClient);
        try {
            ApiResponse<BillingSummary> response = apiInstance.getAllowanceWithHttpInfo();
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling DefaultApi#getAllowance");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

ApiResponse<[**BillingSummary**](BillingSummary.md)>


### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **401** | Invalid or revoked credentials |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **403** | Origin or account not permitted |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **429** | Rate or concurrency limited; wait before retrying |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  * Retry-After - Seconds to wait before retrying. <br>  |
| **500** | Unexpected service error |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **503** | Service temporarily unavailable |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  * Retry-After - Seconds to wait before retrying. <br>  |


## getVector

> File getVector(conversionId, format)

Download an owned vector as SVG, PDF, EPS or DXF

Export the saved SVG after validating account ownership. Native PDF/EPS/DXF generation also shares the account engine-attempt and concurrency limits; saved SVG downloads need no engine slot. PDF preserves vector paint; EPS uses a white matte and simplifies mesh paint. DXF exports outlines in millimeters at 96 px/inch. Does not consume another conversion. Account request limits depend on the active API plan and are shared with legacy routes and MCP; see x-vectali-plan-limits.

### Example

```java
// Import classes:
import com.vectali.client.ApiClient;
import com.vectali.client.ApiException;
import com.vectali.client.Configuration;
import com.vectali.client.auth.*;
import com.vectali.client.models.*;
import com.vectali.client.api.DefaultApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.vectali.com");
        
        // Configure HTTP bearer authorization: ApiKey
        HttpBearerAuth ApiKey = (HttpBearerAuth) defaultClient.getAuthentication("ApiKey");
        ApiKey.setBearerToken("BEARER TOKEN");

        DefaultApi apiInstance = new DefaultApi(defaultClient);
        UUID conversionId = UUID.randomUUID(); // UUID | 
        String format = "svg"; // String | 
        try {
            File result = apiInstance.getVector(conversionId, format);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling DefaultApi#getVector");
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
| **conversionId** | **UUID**|  | |
| **format** | **String**|  | [enum: svg, pdf, eps, dxf] |

### Return type

[**File**](File.md)


### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: image/svg+xml, application/pdf, application/postscript, image/vnd.dxf, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Vector artwork in the requested format |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **400** | Invalid request |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **401** | Invalid or revoked credentials |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **403** | Origin or account not permitted |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **404** | No owned conversion found |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **429** | Rate or concurrency limited; wait before retrying |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  * Retry-After - Seconds to wait before retrying. <br>  |
| **500** | Unexpected service error |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **502** | Engine failure |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **503** | Service temporarily unavailable |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  * Retry-After - Seconds to wait before retrying. <br>  |

## getVectorWithHttpInfo

> ApiResponse<File> getVectorWithHttpInfo(conversionId, format)

Download an owned vector as SVG, PDF, EPS or DXF

Export the saved SVG after validating account ownership. Native PDF/EPS/DXF generation also shares the account engine-attempt and concurrency limits; saved SVG downloads need no engine slot. PDF preserves vector paint; EPS uses a white matte and simplifies mesh paint. DXF exports outlines in millimeters at 96 px/inch. Does not consume another conversion. Account request limits depend on the active API plan and are shared with legacy routes and MCP; see x-vectali-plan-limits.

### Example

```java
// Import classes:
import com.vectali.client.ApiClient;
import com.vectali.client.ApiException;
import com.vectali.client.ApiResponse;
import com.vectali.client.Configuration;
import com.vectali.client.auth.*;
import com.vectali.client.models.*;
import com.vectali.client.api.DefaultApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.vectali.com");
        
        // Configure HTTP bearer authorization: ApiKey
        HttpBearerAuth ApiKey = (HttpBearerAuth) defaultClient.getAuthentication("ApiKey");
        ApiKey.setBearerToken("BEARER TOKEN");

        DefaultApi apiInstance = new DefaultApi(defaultClient);
        UUID conversionId = UUID.randomUUID(); // UUID | 
        String format = "svg"; // String | 
        try {
            ApiResponse<File> response = apiInstance.getVectorWithHttpInfo(conversionId, format);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling DefaultApi#getVector");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **conversionId** | **UUID**|  | |
| **format** | **String**|  | [enum: svg, pdf, eps, dxf] |

### Return type

ApiResponse<[**File**](File.md)>


### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: image/svg+xml, application/pdf, application/postscript, image/vnd.dxf, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Vector artwork in the requested format |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **400** | Invalid request |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **401** | Invalid or revoked credentials |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **403** | Origin or account not permitted |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **404** | No owned conversion found |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **429** | Rate or concurrency limited; wait before retrying |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  * Retry-After - Seconds to wait before retrying. <br>  |
| **500** | Unexpected service error |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **502** | Engine failure |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **503** | Service temporarily unavailable |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  * Retry-After - Seconds to wait before retrying. <br>  |


## health

> Health200Response health()

Check service availability

Public service availability probe. Does not expose account information or run a conversion.

### Example

```java
// Import classes:
import com.vectali.client.ApiClient;
import com.vectali.client.ApiException;
import com.vectali.client.Configuration;
import com.vectali.client.models.*;
import com.vectali.client.api.DefaultApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.vectali.com");

        DefaultApi apiInstance = new DefaultApi(defaultClient);
        try {
            Health200Response result = apiInstance.health();
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling DefaultApi#health");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**Health200Response**](Health200Response.md)


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **403** | Origin or account not permitted |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |

## healthWithHttpInfo

> ApiResponse<Health200Response> healthWithHttpInfo()

Check service availability

Public service availability probe. Does not expose account information or run a conversion.

### Example

```java
// Import classes:
import com.vectali.client.ApiClient;
import com.vectali.client.ApiException;
import com.vectali.client.ApiResponse;
import com.vectali.client.Configuration;
import com.vectali.client.models.*;
import com.vectali.client.api.DefaultApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.vectali.com");

        DefaultApi apiInstance = new DefaultApi(defaultClient);
        try {
            ApiResponse<Health200Response> response = apiInstance.healthWithHttpInfo();
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling DefaultApi#health");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

ApiResponse<[**Health200Response**](Health200Response.md)>


### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |
| **403** | Origin or account not permitted |  * X-Vectali-Request-Id - Request identifier for support and logs. <br>  * RateLimit-Limit - Applicable account request/engine window limit. <br>  * RateLimit-Remaining - Remaining attempts in this window. <br>  * RateLimit-Reset - Seconds until the window resets. <br>  * RateLimit-Scope - Applicable account budget. <br>  |

