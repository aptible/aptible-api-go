# WafConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**MetaType** | Pointer to **string** |  | [optional] 
**Status** | Pointer to **string** |  | [optional] 
**EnabledRulesets** | Pointer to **[]string** |  | [optional] 
**CreatedAt** | Pointer to **string** |  | [optional] 
**DeletedAt** | Pointer to **NullableString** |  | [optional] 
**UpdatedAt** | Pointer to **string** |  | [optional] 
**Links** | Pointer to [**WafConfigLinks**](WafConfigLinks.md) |  | [optional] 

## Methods

### NewWafConfig

`func NewWafConfig() *WafConfig`

NewWafConfig instantiates a new WafConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWafConfigWithDefaults

`func NewWafConfigWithDefaults() *WafConfig`

NewWafConfigWithDefaults instantiates a new WafConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *WafConfig) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *WafConfig) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *WafConfig) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *WafConfig) HasId() bool`

HasId returns a boolean if a field has been set.

### GetMetaType

`func (o *WafConfig) GetMetaType() string`

GetMetaType returns the MetaType field if non-nil, zero value otherwise.

### GetMetaTypeOk

`func (o *WafConfig) GetMetaTypeOk() (*string, bool)`

GetMetaTypeOk returns a tuple with the MetaType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetaType

`func (o *WafConfig) SetMetaType(v string)`

SetMetaType sets MetaType field to given value.

### HasMetaType

`func (o *WafConfig) HasMetaType() bool`

HasMetaType returns a boolean if a field has been set.

### GetStatus

`func (o *WafConfig) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *WafConfig) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *WafConfig) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *WafConfig) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetEnabledRulesets

`func (o *WafConfig) GetEnabledRulesets() []string`

GetEnabledRulesets returns the EnabledRulesets field if non-nil, zero value otherwise.

### GetEnabledRulesetsOk

`func (o *WafConfig) GetEnabledRulesetsOk() (*[]string, bool)`

GetEnabledRulesetsOk returns a tuple with the EnabledRulesets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabledRulesets

`func (o *WafConfig) SetEnabledRulesets(v []string)`

SetEnabledRulesets sets EnabledRulesets field to given value.

### HasEnabledRulesets

`func (o *WafConfig) HasEnabledRulesets() bool`

HasEnabledRulesets returns a boolean if a field has been set.

### GetCreatedAt

`func (o *WafConfig) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *WafConfig) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *WafConfig) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *WafConfig) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetDeletedAt

`func (o *WafConfig) GetDeletedAt() string`

GetDeletedAt returns the DeletedAt field if non-nil, zero value otherwise.

### GetDeletedAtOk

`func (o *WafConfig) GetDeletedAtOk() (*string, bool)`

GetDeletedAtOk returns a tuple with the DeletedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeletedAt

`func (o *WafConfig) SetDeletedAt(v string)`

SetDeletedAt sets DeletedAt field to given value.

### HasDeletedAt

`func (o *WafConfig) HasDeletedAt() bool`

HasDeletedAt returns a boolean if a field has been set.

### SetDeletedAtNil

`func (o *WafConfig) SetDeletedAtNil(b bool)`

 SetDeletedAtNil sets the value for DeletedAt to be an explicit nil

### UnsetDeletedAt
`func (o *WafConfig) UnsetDeletedAt()`

UnsetDeletedAt ensures that no value is present for DeletedAt, not even an explicit nil
### GetUpdatedAt

`func (o *WafConfig) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *WafConfig) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *WafConfig) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *WafConfig) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetLinks

`func (o *WafConfig) GetLinks() WafConfigLinks`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *WafConfig) GetLinksOk() (*WafConfigLinks, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *WafConfig) SetLinks(v WafConfigLinks)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *WafConfig) HasLinks() bool`

HasLinks returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


