# \CARTRequestsAPI

All URIs are relative to *https://api.aptible.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CancelCARTRequest**](CARTRequestsAPI.md#CancelCARTRequest) | **Post** /cart_requests/{id}/cancel | cancel a cart_request
[**CreateCARTRequest**](CARTRequestsAPI.md#CreateCARTRequest) | **Post** /organizations/{organization_id}/cart_requests | create cart_request
[**CreateCARTRequestDownload**](CARTRequestsAPI.md#CreateCARTRequestDownload) | **Post** /cart_requests/{id}/downloads | download a cart_request report
[**GetCARTRequest**](CARTRequestsAPI.md#GetCARTRequest) | **Get** /cart_requests/{id} | show cart_request
[**ListCARTRequests**](CARTRequestsAPI.md#ListCARTRequests) | **Get** /organizations/{organization_id}/cart_requests | list cart_requests



## CancelCARTRequest

> CartRequest CancelCARTRequest(ctx, id).Execute()

cancel a cart_request



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/aptible/aptible-api-go/aptibleapi"
)

func main() {
	id := int32(56) // int32 | id

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CARTRequestsAPI.CancelCARTRequest(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CARTRequestsAPI.CancelCARTRequest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CancelCARTRequest`: CartRequest
	fmt.Fprintf(os.Stdout, "Response from `CARTRequestsAPI.CancelCARTRequest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | id | 

### Other Parameters

Other parameters are passed through a pointer to a apiCancelCARTRequestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**CartRequest**](CartRequest.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/hal+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateCARTRequest

> CartRequest CreateCARTRequest(ctx, organizationId).CreateCARTRequestRequest(createCARTRequestRequest).Execute()

create cart_request



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/aptible/aptible-api-go/aptibleapi"
)

func main() {
	organizationId := "organizationId_example" // string | organization_id
	createCARTRequestRequest := *openapiclient.NewCreateCARTRequestRequest(false) // CreateCARTRequestRequest |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CARTRequestsAPI.CreateCARTRequest(context.Background(), organizationId).CreateCARTRequestRequest(createCARTRequestRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CARTRequestsAPI.CreateCARTRequest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateCARTRequest`: CartRequest
	fmt.Fprintf(os.Stdout, "Response from `CARTRequestsAPI.CreateCARTRequest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**organizationId** | **string** | organization_id | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCARTRequestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createCARTRequestRequest** | [**CreateCARTRequestRequest**](CreateCARTRequestRequest.md) |  | 

### Return type

[**CartRequest**](CartRequest.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/hal+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateCARTRequestDownload

> CreateCARTRequestDownload200Response CreateCARTRequestDownload(ctx, id).Execute()

download a cart_request report



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/aptible/aptible-api-go/aptibleapi"
)

func main() {
	id := int32(56) // int32 | id

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CARTRequestsAPI.CreateCARTRequestDownload(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CARTRequestsAPI.CreateCARTRequestDownload``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateCARTRequestDownload`: CreateCARTRequestDownload200Response
	fmt.Fprintf(os.Stdout, "Response from `CARTRequestsAPI.CreateCARTRequestDownload`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | id | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCARTRequestDownloadRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**CreateCARTRequestDownload200Response**](CreateCARTRequestDownload200Response.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/hal+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCARTRequest

> CartRequest GetCARTRequest(ctx, id).Execute()

show cart_request



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/aptible/aptible-api-go/aptibleapi"
)

func main() {
	id := int32(56) // int32 | id

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CARTRequestsAPI.GetCARTRequest(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CARTRequestsAPI.GetCARTRequest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCARTRequest`: CartRequest
	fmt.Fprintf(os.Stdout, "Response from `CARTRequestsAPI.GetCARTRequest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | id | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCARTRequestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**CartRequest**](CartRequest.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/hal+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListCARTRequests

> ListCARTRequests200Response ListCARTRequests(ctx, organizationId).Page(page).PerPage(perPage).Execute()

list cart_requests



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/aptible/aptible-api-go/aptibleapi"
)

func main() {
	organizationId := "organizationId_example" // string | organization_id
	page := int32(56) // int32 | Current page of paginated results (optional)
	perPage := int32(56) // int32 | Number of results to return per page (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CARTRequestsAPI.ListCARTRequests(context.Background(), organizationId).Page(page).PerPage(perPage).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CARTRequestsAPI.ListCARTRequests``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListCARTRequests`: ListCARTRequests200Response
	fmt.Fprintf(os.Stdout, "Response from `CARTRequestsAPI.ListCARTRequests`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**organizationId** | **string** | organization_id | 

### Other Parameters

Other parameters are passed through a pointer to a apiListCARTRequestsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **page** | **int32** | Current page of paginated results | 
 **perPage** | **int32** | Number of results to return per page | 

### Return type

[**ListCARTRequests200Response**](ListCARTRequests200Response.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/hal+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

