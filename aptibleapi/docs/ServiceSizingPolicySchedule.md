# ServiceSizingPolicySchedule

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | 
**MetaType** | Pointer to **string** |  | [optional] 
**ServiceSizingPolicyId** | **int32** |  | 
**Type** | **string** |  | 
**StartDay** | **NullableInt32** | Day of the week, 0 (Sunday) through 6. Null for &#x60;daily&#x60; schedules. | 
**StartTime** | **string** | Time of day as &#x60;HH:MM&#x60;. | 
**EndDay** | **NullableInt32** | Day of the week, 0 (Sunday) through 6. Null for &#x60;daily&#x60; schedules. | 
**EndTime** | **string** | Time of day as &#x60;HH:MM&#x60;. | 
**CreatedAt** | **string** |  | 
**UpdatedAt** | **string** |  | 
**Links** | Pointer to **map[string]interface{}** |  | [optional] 

## Methods

### NewServiceSizingPolicySchedule

`func NewServiceSizingPolicySchedule(id int32, serviceSizingPolicyId int32, type_ string, startDay NullableInt32, startTime string, endDay NullableInt32, endTime string, createdAt string, updatedAt string, ) *ServiceSizingPolicySchedule`

NewServiceSizingPolicySchedule instantiates a new ServiceSizingPolicySchedule object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServiceSizingPolicyScheduleWithDefaults

`func NewServiceSizingPolicyScheduleWithDefaults() *ServiceSizingPolicySchedule`

NewServiceSizingPolicyScheduleWithDefaults instantiates a new ServiceSizingPolicySchedule object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ServiceSizingPolicySchedule) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ServiceSizingPolicySchedule) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ServiceSizingPolicySchedule) SetId(v int32)`

SetId sets Id field to given value.


### GetMetaType

`func (o *ServiceSizingPolicySchedule) GetMetaType() string`

GetMetaType returns the MetaType field if non-nil, zero value otherwise.

### GetMetaTypeOk

`func (o *ServiceSizingPolicySchedule) GetMetaTypeOk() (*string, bool)`

GetMetaTypeOk returns a tuple with the MetaType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetaType

`func (o *ServiceSizingPolicySchedule) SetMetaType(v string)`

SetMetaType sets MetaType field to given value.

### HasMetaType

`func (o *ServiceSizingPolicySchedule) HasMetaType() bool`

HasMetaType returns a boolean if a field has been set.

### GetServiceSizingPolicyId

`func (o *ServiceSizingPolicySchedule) GetServiceSizingPolicyId() int32`

GetServiceSizingPolicyId returns the ServiceSizingPolicyId field if non-nil, zero value otherwise.

### GetServiceSizingPolicyIdOk

`func (o *ServiceSizingPolicySchedule) GetServiceSizingPolicyIdOk() (*int32, bool)`

GetServiceSizingPolicyIdOk returns a tuple with the ServiceSizingPolicyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceSizingPolicyId

`func (o *ServiceSizingPolicySchedule) SetServiceSizingPolicyId(v int32)`

SetServiceSizingPolicyId sets ServiceSizingPolicyId field to given value.


### GetType

`func (o *ServiceSizingPolicySchedule) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ServiceSizingPolicySchedule) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ServiceSizingPolicySchedule) SetType(v string)`

SetType sets Type field to given value.


### GetStartDay

`func (o *ServiceSizingPolicySchedule) GetStartDay() int32`

GetStartDay returns the StartDay field if non-nil, zero value otherwise.

### GetStartDayOk

`func (o *ServiceSizingPolicySchedule) GetStartDayOk() (*int32, bool)`

GetStartDayOk returns a tuple with the StartDay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartDay

`func (o *ServiceSizingPolicySchedule) SetStartDay(v int32)`

SetStartDay sets StartDay field to given value.


### SetStartDayNil

`func (o *ServiceSizingPolicySchedule) SetStartDayNil(b bool)`

 SetStartDayNil sets the value for StartDay to be an explicit nil

### UnsetStartDay
`func (o *ServiceSizingPolicySchedule) UnsetStartDay()`

UnsetStartDay ensures that no value is present for StartDay, not even an explicit nil
### GetStartTime

`func (o *ServiceSizingPolicySchedule) GetStartTime() string`

GetStartTime returns the StartTime field if non-nil, zero value otherwise.

### GetStartTimeOk

`func (o *ServiceSizingPolicySchedule) GetStartTimeOk() (*string, bool)`

GetStartTimeOk returns a tuple with the StartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartTime

`func (o *ServiceSizingPolicySchedule) SetStartTime(v string)`

SetStartTime sets StartTime field to given value.


### GetEndDay

`func (o *ServiceSizingPolicySchedule) GetEndDay() int32`

GetEndDay returns the EndDay field if non-nil, zero value otherwise.

### GetEndDayOk

`func (o *ServiceSizingPolicySchedule) GetEndDayOk() (*int32, bool)`

GetEndDayOk returns a tuple with the EndDay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndDay

`func (o *ServiceSizingPolicySchedule) SetEndDay(v int32)`

SetEndDay sets EndDay field to given value.


### SetEndDayNil

`func (o *ServiceSizingPolicySchedule) SetEndDayNil(b bool)`

 SetEndDayNil sets the value for EndDay to be an explicit nil

### UnsetEndDay
`func (o *ServiceSizingPolicySchedule) UnsetEndDay()`

UnsetEndDay ensures that no value is present for EndDay, not even an explicit nil
### GetEndTime

`func (o *ServiceSizingPolicySchedule) GetEndTime() string`

GetEndTime returns the EndTime field if non-nil, zero value otherwise.

### GetEndTimeOk

`func (o *ServiceSizingPolicySchedule) GetEndTimeOk() (*string, bool)`

GetEndTimeOk returns a tuple with the EndTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndTime

`func (o *ServiceSizingPolicySchedule) SetEndTime(v string)`

SetEndTime sets EndTime field to given value.


### GetCreatedAt

`func (o *ServiceSizingPolicySchedule) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ServiceSizingPolicySchedule) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ServiceSizingPolicySchedule) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *ServiceSizingPolicySchedule) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ServiceSizingPolicySchedule) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ServiceSizingPolicySchedule) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.


### GetLinks

`func (o *ServiceSizingPolicySchedule) GetLinks() map[string]interface{}`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *ServiceSizingPolicySchedule) GetLinksOk() (*map[string]interface{}, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *ServiceSizingPolicySchedule) SetLinks(v map[string]interface{})`

SetLinks sets Links field to given value.

### HasLinks

`func (o *ServiceSizingPolicySchedule) HasLinks() bool`

HasLinks returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


