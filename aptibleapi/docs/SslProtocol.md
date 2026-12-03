# SslProtocol

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MetaType** | **string** |  | 
**Value** | **string** |  | 
**ElbSupported** | **bool** |  | 

## Methods

### NewSslProtocol

`func NewSslProtocol(metaType string, value string, elbSupported bool, ) *SslProtocol`

NewSslProtocol instantiates a new SslProtocol object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSslProtocolWithDefaults

`func NewSslProtocolWithDefaults() *SslProtocol`

NewSslProtocolWithDefaults instantiates a new SslProtocol object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMetaType

`func (o *SslProtocol) GetMetaType() string`

GetMetaType returns the MetaType field if non-nil, zero value otherwise.

### GetMetaTypeOk

`func (o *SslProtocol) GetMetaTypeOk() (*string, bool)`

GetMetaTypeOk returns a tuple with the MetaType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetaType

`func (o *SslProtocol) SetMetaType(v string)`

SetMetaType sets MetaType field to given value.


### GetValue

`func (o *SslProtocol) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *SslProtocol) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *SslProtocol) SetValue(v string)`

SetValue sets Value field to given value.


### GetElbSupported

`func (o *SslProtocol) GetElbSupported() bool`

GetElbSupported returns the ElbSupported field if non-nil, zero value otherwise.

### GetElbSupportedOk

`func (o *SslProtocol) GetElbSupportedOk() (*bool, bool)`

GetElbSupportedOk returns a tuple with the ElbSupported field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetElbSupported

`func (o *SslProtocol) SetElbSupported(v bool)`

SetElbSupported sets ElbSupported field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


