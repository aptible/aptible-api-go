# ListCARTRequests200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | **bool** | Whether the organization may request reviews | 
**Embedded** | [**ListCARTRequests200ResponseEmbedded**](ListCARTRequests200ResponseEmbedded.md) |  | 
**Links** | **map[string]interface{}** |  | 
**TotalCount** | **int32** |  | 
**PerPage** | **int32** |  | 
**CurrentPage** | **int32** |  | 

## Methods

### NewListCARTRequests200Response

`func NewListCARTRequests200Response(enabled bool, embedded ListCARTRequests200ResponseEmbedded, links map[string]interface{}, totalCount int32, perPage int32, currentPage int32, ) *ListCARTRequests200Response`

NewListCARTRequests200Response instantiates a new ListCARTRequests200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListCARTRequests200ResponseWithDefaults

`func NewListCARTRequests200ResponseWithDefaults() *ListCARTRequests200Response`

NewListCARTRequests200ResponseWithDefaults instantiates a new ListCARTRequests200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *ListCARTRequests200Response) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *ListCARTRequests200Response) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *ListCARTRequests200Response) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetEmbedded

`func (o *ListCARTRequests200Response) GetEmbedded() ListCARTRequests200ResponseEmbedded`

GetEmbedded returns the Embedded field if non-nil, zero value otherwise.

### GetEmbeddedOk

`func (o *ListCARTRequests200Response) GetEmbeddedOk() (*ListCARTRequests200ResponseEmbedded, bool)`

GetEmbeddedOk returns a tuple with the Embedded field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmbedded

`func (o *ListCARTRequests200Response) SetEmbedded(v ListCARTRequests200ResponseEmbedded)`

SetEmbedded sets Embedded field to given value.


### GetLinks

`func (o *ListCARTRequests200Response) GetLinks() map[string]interface{}`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *ListCARTRequests200Response) GetLinksOk() (*map[string]interface{}, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *ListCARTRequests200Response) SetLinks(v map[string]interface{})`

SetLinks sets Links field to given value.


### GetTotalCount

`func (o *ListCARTRequests200Response) GetTotalCount() int32`

GetTotalCount returns the TotalCount field if non-nil, zero value otherwise.

### GetTotalCountOk

`func (o *ListCARTRequests200Response) GetTotalCountOk() (*int32, bool)`

GetTotalCountOk returns a tuple with the TotalCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalCount

`func (o *ListCARTRequests200Response) SetTotalCount(v int32)`

SetTotalCount sets TotalCount field to given value.


### GetPerPage

`func (o *ListCARTRequests200Response) GetPerPage() int32`

GetPerPage returns the PerPage field if non-nil, zero value otherwise.

### GetPerPageOk

`func (o *ListCARTRequests200Response) GetPerPageOk() (*int32, bool)`

GetPerPageOk returns a tuple with the PerPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPerPage

`func (o *ListCARTRequests200Response) SetPerPage(v int32)`

SetPerPage sets PerPage field to given value.


### GetCurrentPage

`func (o *ListCARTRequests200Response) GetCurrentPage() int32`

GetCurrentPage returns the CurrentPage field if non-nil, zero value otherwise.

### GetCurrentPageOk

`func (o *ListCARTRequests200Response) GetCurrentPageOk() (*int32, bool)`

GetCurrentPageOk returns a tuple with the CurrentPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentPage

`func (o *ListCARTRequests200Response) SetCurrentPage(v int32)`

SetCurrentPage sets CurrentPage field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


