# UpdateLlmGatewayKeyOwnersRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OwnerIds** | **[]string** | The key&#39;s new owners, each of whom must be a member of the organization | 

## Methods

### NewUpdateLlmGatewayKeyOwnersRequest

`func NewUpdateLlmGatewayKeyOwnersRequest(ownerIds []string, ) *UpdateLlmGatewayKeyOwnersRequest`

NewUpdateLlmGatewayKeyOwnersRequest instantiates a new UpdateLlmGatewayKeyOwnersRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateLlmGatewayKeyOwnersRequestWithDefaults

`func NewUpdateLlmGatewayKeyOwnersRequestWithDefaults() *UpdateLlmGatewayKeyOwnersRequest`

NewUpdateLlmGatewayKeyOwnersRequestWithDefaults instantiates a new UpdateLlmGatewayKeyOwnersRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOwnerIds

`func (o *UpdateLlmGatewayKeyOwnersRequest) GetOwnerIds() []string`

GetOwnerIds returns the OwnerIds field if non-nil, zero value otherwise.

### GetOwnerIdsOk

`func (o *UpdateLlmGatewayKeyOwnersRequest) GetOwnerIdsOk() (*[]string, bool)`

GetOwnerIdsOk returns a tuple with the OwnerIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwnerIds

`func (o *UpdateLlmGatewayKeyOwnersRequest) SetOwnerIds(v []string)`

SetOwnerIds sets OwnerIds field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


