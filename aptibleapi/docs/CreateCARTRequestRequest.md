# CreateCARTRequestRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TermsAccepted** | **bool** | Must be true | 
**TermsVersion** | Pointer to **string** | The version of the terms the client showed. Optional; the request records the current version, and any other version is refused with 422 | [optional] 

## Methods

### NewCreateCARTRequestRequest

`func NewCreateCARTRequestRequest(termsAccepted bool, ) *CreateCARTRequestRequest`

NewCreateCARTRequestRequest instantiates a new CreateCARTRequestRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateCARTRequestRequestWithDefaults

`func NewCreateCARTRequestRequestWithDefaults() *CreateCARTRequestRequest`

NewCreateCARTRequestRequestWithDefaults instantiates a new CreateCARTRequestRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTermsAccepted

`func (o *CreateCARTRequestRequest) GetTermsAccepted() bool`

GetTermsAccepted returns the TermsAccepted field if non-nil, zero value otherwise.

### GetTermsAcceptedOk

`func (o *CreateCARTRequestRequest) GetTermsAcceptedOk() (*bool, bool)`

GetTermsAcceptedOk returns a tuple with the TermsAccepted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTermsAccepted

`func (o *CreateCARTRequestRequest) SetTermsAccepted(v bool)`

SetTermsAccepted sets TermsAccepted field to given value.


### GetTermsVersion

`func (o *CreateCARTRequestRequest) GetTermsVersion() string`

GetTermsVersion returns the TermsVersion field if non-nil, zero value otherwise.

### GetTermsVersionOk

`func (o *CreateCARTRequestRequest) GetTermsVersionOk() (*string, bool)`

GetTermsVersionOk returns a tuple with the TermsVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTermsVersion

`func (o *CreateCARTRequestRequest) SetTermsVersion(v string)`

SetTermsVersion sets TermsVersion field to given value.

### HasTermsVersion

`func (o *CreateCARTRequestRequest) HasTermsVersion() bool`

HasTermsVersion returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


