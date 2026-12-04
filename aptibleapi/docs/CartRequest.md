# CartRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | 
**MetaType** | **string** |  | 
**OrganizationId** | **string** |  | 
**Status** | **string** |  | 
**RequestedAt** | **string** |  | 
**RequestedByEmail** | Pointer to **NullableString** |  | [optional] 
**TermsVersion** | **string** |  | 
**DeliveredAt** | Pointer to **NullableString** |  | [optional] 
**Downloadable** | **bool** | Whether the report can be downloaded (the request is delivered) | 
**CreatedAt** | **string** |  | 
**UpdatedAt** | **string** |  | 
**Links** | Pointer to [**CartRequestLinks**](CartRequestLinks.md) |  | [optional] 

## Methods

### NewCartRequest

`func NewCartRequest(id int32, metaType string, organizationId string, status string, requestedAt string, termsVersion string, downloadable bool, createdAt string, updatedAt string, ) *CartRequest`

NewCartRequest instantiates a new CartRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCartRequestWithDefaults

`func NewCartRequestWithDefaults() *CartRequest`

NewCartRequestWithDefaults instantiates a new CartRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CartRequest) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CartRequest) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CartRequest) SetId(v int32)`

SetId sets Id field to given value.


### GetMetaType

`func (o *CartRequest) GetMetaType() string`

GetMetaType returns the MetaType field if non-nil, zero value otherwise.

### GetMetaTypeOk

`func (o *CartRequest) GetMetaTypeOk() (*string, bool)`

GetMetaTypeOk returns a tuple with the MetaType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetaType

`func (o *CartRequest) SetMetaType(v string)`

SetMetaType sets MetaType field to given value.


### GetOrganizationId

`func (o *CartRequest) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *CartRequest) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *CartRequest) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetStatus

`func (o *CartRequest) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *CartRequest) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *CartRequest) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetRequestedAt

`func (o *CartRequest) GetRequestedAt() string`

GetRequestedAt returns the RequestedAt field if non-nil, zero value otherwise.

### GetRequestedAtOk

`func (o *CartRequest) GetRequestedAtOk() (*string, bool)`

GetRequestedAtOk returns a tuple with the RequestedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestedAt

`func (o *CartRequest) SetRequestedAt(v string)`

SetRequestedAt sets RequestedAt field to given value.


### GetRequestedByEmail

`func (o *CartRequest) GetRequestedByEmail() string`

GetRequestedByEmail returns the RequestedByEmail field if non-nil, zero value otherwise.

### GetRequestedByEmailOk

`func (o *CartRequest) GetRequestedByEmailOk() (*string, bool)`

GetRequestedByEmailOk returns a tuple with the RequestedByEmail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestedByEmail

`func (o *CartRequest) SetRequestedByEmail(v string)`

SetRequestedByEmail sets RequestedByEmail field to given value.

### HasRequestedByEmail

`func (o *CartRequest) HasRequestedByEmail() bool`

HasRequestedByEmail returns a boolean if a field has been set.

### SetRequestedByEmailNil

`func (o *CartRequest) SetRequestedByEmailNil(b bool)`

 SetRequestedByEmailNil sets the value for RequestedByEmail to be an explicit nil

### UnsetRequestedByEmail
`func (o *CartRequest) UnsetRequestedByEmail()`

UnsetRequestedByEmail ensures that no value is present for RequestedByEmail, not even an explicit nil
### GetTermsVersion

`func (o *CartRequest) GetTermsVersion() string`

GetTermsVersion returns the TermsVersion field if non-nil, zero value otherwise.

### GetTermsVersionOk

`func (o *CartRequest) GetTermsVersionOk() (*string, bool)`

GetTermsVersionOk returns a tuple with the TermsVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTermsVersion

`func (o *CartRequest) SetTermsVersion(v string)`

SetTermsVersion sets TermsVersion field to given value.


### GetDeliveredAt

`func (o *CartRequest) GetDeliveredAt() string`

GetDeliveredAt returns the DeliveredAt field if non-nil, zero value otherwise.

### GetDeliveredAtOk

`func (o *CartRequest) GetDeliveredAtOk() (*string, bool)`

GetDeliveredAtOk returns a tuple with the DeliveredAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliveredAt

`func (o *CartRequest) SetDeliveredAt(v string)`

SetDeliveredAt sets DeliveredAt field to given value.

### HasDeliveredAt

`func (o *CartRequest) HasDeliveredAt() bool`

HasDeliveredAt returns a boolean if a field has been set.

### SetDeliveredAtNil

`func (o *CartRequest) SetDeliveredAtNil(b bool)`

 SetDeliveredAtNil sets the value for DeliveredAt to be an explicit nil

### UnsetDeliveredAt
`func (o *CartRequest) UnsetDeliveredAt()`

UnsetDeliveredAt ensures that no value is present for DeliveredAt, not even an explicit nil
### GetDownloadable

`func (o *CartRequest) GetDownloadable() bool`

GetDownloadable returns the Downloadable field if non-nil, zero value otherwise.

### GetDownloadableOk

`func (o *CartRequest) GetDownloadableOk() (*bool, bool)`

GetDownloadableOk returns a tuple with the Downloadable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownloadable

`func (o *CartRequest) SetDownloadable(v bool)`

SetDownloadable sets Downloadable field to given value.


### GetCreatedAt

`func (o *CartRequest) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *CartRequest) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *CartRequest) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *CartRequest) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *CartRequest) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *CartRequest) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.


### GetLinks

`func (o *CartRequest) GetLinks() CartRequestLinks`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *CartRequest) GetLinksOk() (*CartRequestLinks, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *CartRequest) SetLinks(v CartRequestLinks)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *CartRequest) HasLinks() bool`

HasLinks returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


