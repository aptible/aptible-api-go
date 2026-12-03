# BatchUpdateServiceSizingPoliciesRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DefaultServicePolicy** | [**BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy**](BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy.md) |  | 
**ScheduledServicePolicies** | Pointer to [**[]BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner**](BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner.md) |  | [optional] 

## Methods

### NewBatchUpdateServiceSizingPoliciesRequest

`func NewBatchUpdateServiceSizingPoliciesRequest(defaultServicePolicy BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy, ) *BatchUpdateServiceSizingPoliciesRequest`

NewBatchUpdateServiceSizingPoliciesRequest instantiates a new BatchUpdateServiceSizingPoliciesRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBatchUpdateServiceSizingPoliciesRequestWithDefaults

`func NewBatchUpdateServiceSizingPoliciesRequestWithDefaults() *BatchUpdateServiceSizingPoliciesRequest`

NewBatchUpdateServiceSizingPoliciesRequestWithDefaults instantiates a new BatchUpdateServiceSizingPoliciesRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDefaultServicePolicy

`func (o *BatchUpdateServiceSizingPoliciesRequest) GetDefaultServicePolicy() BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy`

GetDefaultServicePolicy returns the DefaultServicePolicy field if non-nil, zero value otherwise.

### GetDefaultServicePolicyOk

`func (o *BatchUpdateServiceSizingPoliciesRequest) GetDefaultServicePolicyOk() (*BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy, bool)`

GetDefaultServicePolicyOk returns a tuple with the DefaultServicePolicy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultServicePolicy

`func (o *BatchUpdateServiceSizingPoliciesRequest) SetDefaultServicePolicy(v BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy)`

SetDefaultServicePolicy sets DefaultServicePolicy field to given value.


### GetScheduledServicePolicies

`func (o *BatchUpdateServiceSizingPoliciesRequest) GetScheduledServicePolicies() []BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner`

GetScheduledServicePolicies returns the ScheduledServicePolicies field if non-nil, zero value otherwise.

### GetScheduledServicePoliciesOk

`func (o *BatchUpdateServiceSizingPoliciesRequest) GetScheduledServicePoliciesOk() (*[]BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner, bool)`

GetScheduledServicePoliciesOk returns a tuple with the ScheduledServicePolicies field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduledServicePolicies

`func (o *BatchUpdateServiceSizingPoliciesRequest) SetScheduledServicePolicies(v []BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner)`

SetScheduledServicePolicies sets ScheduledServicePolicies field to given value.

### HasScheduledServicePolicies

`func (o *BatchUpdateServiceSizingPoliciesRequest) HasScheduledServicePolicies() bool`

HasScheduledServicePolicies returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


