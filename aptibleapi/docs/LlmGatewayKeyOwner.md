# LlmGatewayKeyOwner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MetaType** | **string** |  | 
**Id** | **int32** |  | 
**UserId** | **string** |  | 
**Name** | **NullableString** | The user&#39;s name, or null if the user no longer exists | 
**Email** | **NullableString** | The user&#39;s email, or null if the user no longer exists | 
**AssignedByUserId** | **NullableString** | Who made the user an owner. Null for owners added when ownership was introduced. | 
**CreatedAt** | **string** |  | 

## Methods

### NewLlmGatewayKeyOwner

`func NewLlmGatewayKeyOwner(metaType string, id int32, userId string, name NullableString, email NullableString, assignedByUserId NullableString, createdAt string, ) *LlmGatewayKeyOwner`

NewLlmGatewayKeyOwner instantiates a new LlmGatewayKeyOwner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLlmGatewayKeyOwnerWithDefaults

`func NewLlmGatewayKeyOwnerWithDefaults() *LlmGatewayKeyOwner`

NewLlmGatewayKeyOwnerWithDefaults instantiates a new LlmGatewayKeyOwner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMetaType

`func (o *LlmGatewayKeyOwner) GetMetaType() string`

GetMetaType returns the MetaType field if non-nil, zero value otherwise.

### GetMetaTypeOk

`func (o *LlmGatewayKeyOwner) GetMetaTypeOk() (*string, bool)`

GetMetaTypeOk returns a tuple with the MetaType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetaType

`func (o *LlmGatewayKeyOwner) SetMetaType(v string)`

SetMetaType sets MetaType field to given value.


### GetId

`func (o *LlmGatewayKeyOwner) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *LlmGatewayKeyOwner) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *LlmGatewayKeyOwner) SetId(v int32)`

SetId sets Id field to given value.


### GetUserId

`func (o *LlmGatewayKeyOwner) GetUserId() string`

GetUserId returns the UserId field if non-nil, zero value otherwise.

### GetUserIdOk

`func (o *LlmGatewayKeyOwner) GetUserIdOk() (*string, bool)`

GetUserIdOk returns a tuple with the UserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserId

`func (o *LlmGatewayKeyOwner) SetUserId(v string)`

SetUserId sets UserId field to given value.


### GetName

`func (o *LlmGatewayKeyOwner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *LlmGatewayKeyOwner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *LlmGatewayKeyOwner) SetName(v string)`

SetName sets Name field to given value.


### SetNameNil

`func (o *LlmGatewayKeyOwner) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *LlmGatewayKeyOwner) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetEmail

`func (o *LlmGatewayKeyOwner) GetEmail() string`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *LlmGatewayKeyOwner) GetEmailOk() (*string, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *LlmGatewayKeyOwner) SetEmail(v string)`

SetEmail sets Email field to given value.


### SetEmailNil

`func (o *LlmGatewayKeyOwner) SetEmailNil(b bool)`

 SetEmailNil sets the value for Email to be an explicit nil

### UnsetEmail
`func (o *LlmGatewayKeyOwner) UnsetEmail()`

UnsetEmail ensures that no value is present for Email, not even an explicit nil
### GetAssignedByUserId

`func (o *LlmGatewayKeyOwner) GetAssignedByUserId() string`

GetAssignedByUserId returns the AssignedByUserId field if non-nil, zero value otherwise.

### GetAssignedByUserIdOk

`func (o *LlmGatewayKeyOwner) GetAssignedByUserIdOk() (*string, bool)`

GetAssignedByUserIdOk returns a tuple with the AssignedByUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedByUserId

`func (o *LlmGatewayKeyOwner) SetAssignedByUserId(v string)`

SetAssignedByUserId sets AssignedByUserId field to given value.


### SetAssignedByUserIdNil

`func (o *LlmGatewayKeyOwner) SetAssignedByUserIdNil(b bool)`

 SetAssignedByUserIdNil sets the value for AssignedByUserId to be an explicit nil

### UnsetAssignedByUserId
`func (o *LlmGatewayKeyOwner) UnsetAssignedByUserId()`

UnsetAssignedByUserId ensures that no value is present for AssignedByUserId, not even an explicit nil
### GetCreatedAt

`func (o *LlmGatewayKeyOwner) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *LlmGatewayKeyOwner) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *LlmGatewayKeyOwner) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


