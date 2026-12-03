# BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**Destroy** | Pointer to **bool** | Removes the policy identified by &#x60;id&#x60;. | [optional] 
**Label** | Pointer to **string** |  | [optional] 
**DefaultForScheduledAutoscaling** | Pointer to **bool** |  | [optional] 
**Schedules** | Pointer to [**[]BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInnerSchedulesInner**](BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInnerSchedulesInner.md) |  | [optional] 
**MetricLookbackSeconds** | Pointer to **int32** |  | [optional] 
**Percentile** | Pointer to **float32** |  | [optional] 
**PostScaleUpCooldownSeconds** | Pointer to **int32** |  | [optional] 
**PostScaleDownCooldownSeconds** | Pointer to **int32** |  | [optional] 
**PostReleaseCooldownSeconds** | Pointer to **int32** |  | [optional] 
**MemCpuRatioRThreshold** | Pointer to **float32** |  | [optional] 
**MemCpuRatioCThreshold** | Pointer to **float32** |  | [optional] 
**MemScaleUpThreshold** | Pointer to **float32** |  | [optional] 
**MemScaleDownThreshold** | Pointer to **float32** |  | [optional] 
**MinimumMemory** | Pointer to **int32** |  | [optional] 
**MaximumMemory** | Pointer to **int32** |  | [optional] 
**Autoscaling** | Pointer to **string** |  | [optional] 
**MinCpuThreshold** | Pointer to **float32** |  | [optional] 
**MaxCpuThreshold** | Pointer to **float32** |  | [optional] 
**MinContainers** | Pointer to **int32** |  | [optional] 
**MaxContainers** | Pointer to **int32** |  | [optional] 
**ScaleUpStep** | Pointer to **int32** |  | [optional] 
**ScaleDownStep** | Pointer to **int32** |  | [optional] 
**UseHorizontalScale** | Pointer to **bool** |  | [optional] 
**ScalingEnabled** | Pointer to **bool** |  | [optional] 

## Methods

### NewBatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner

`func NewBatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner() *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner`

NewBatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner instantiates a new BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInnerWithDefaults

`func NewBatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInnerWithDefaults() *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner`

NewBatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInnerWithDefaults instantiates a new BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasId() bool`

HasId returns a boolean if a field has been set.

### GetDestroy

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetDestroy() bool`

GetDestroy returns the Destroy field if non-nil, zero value otherwise.

### GetDestroyOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetDestroyOk() (*bool, bool)`

GetDestroyOk returns a tuple with the Destroy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestroy

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetDestroy(v bool)`

SetDestroy sets Destroy field to given value.

### HasDestroy

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasDestroy() bool`

HasDestroy returns a boolean if a field has been set.

### GetLabel

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetLabel(v string)`

SetLabel sets Label field to given value.

### HasLabel

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasLabel() bool`

HasLabel returns a boolean if a field has been set.

### GetDefaultForScheduledAutoscaling

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetDefaultForScheduledAutoscaling() bool`

GetDefaultForScheduledAutoscaling returns the DefaultForScheduledAutoscaling field if non-nil, zero value otherwise.

### GetDefaultForScheduledAutoscalingOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetDefaultForScheduledAutoscalingOk() (*bool, bool)`

GetDefaultForScheduledAutoscalingOk returns a tuple with the DefaultForScheduledAutoscaling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultForScheduledAutoscaling

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetDefaultForScheduledAutoscaling(v bool)`

SetDefaultForScheduledAutoscaling sets DefaultForScheduledAutoscaling field to given value.

### HasDefaultForScheduledAutoscaling

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasDefaultForScheduledAutoscaling() bool`

HasDefaultForScheduledAutoscaling returns a boolean if a field has been set.

### GetSchedules

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetSchedules() []BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInnerSchedulesInner`

GetSchedules returns the Schedules field if non-nil, zero value otherwise.

### GetSchedulesOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetSchedulesOk() (*[]BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInnerSchedulesInner, bool)`

GetSchedulesOk returns a tuple with the Schedules field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchedules

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetSchedules(v []BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInnerSchedulesInner)`

SetSchedules sets Schedules field to given value.

### HasSchedules

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasSchedules() bool`

HasSchedules returns a boolean if a field has been set.

### GetMetricLookbackSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetMetricLookbackSeconds() int32`

GetMetricLookbackSeconds returns the MetricLookbackSeconds field if non-nil, zero value otherwise.

### GetMetricLookbackSecondsOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetMetricLookbackSecondsOk() (*int32, bool)`

GetMetricLookbackSecondsOk returns a tuple with the MetricLookbackSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetricLookbackSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetMetricLookbackSeconds(v int32)`

SetMetricLookbackSeconds sets MetricLookbackSeconds field to given value.

### HasMetricLookbackSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasMetricLookbackSeconds() bool`

HasMetricLookbackSeconds returns a boolean if a field has been set.

### GetPercentile

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetPercentile() float32`

GetPercentile returns the Percentile field if non-nil, zero value otherwise.

### GetPercentileOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetPercentileOk() (*float32, bool)`

GetPercentileOk returns a tuple with the Percentile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPercentile

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetPercentile(v float32)`

SetPercentile sets Percentile field to given value.

### HasPercentile

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasPercentile() bool`

HasPercentile returns a boolean if a field has been set.

### GetPostScaleUpCooldownSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetPostScaleUpCooldownSeconds() int32`

GetPostScaleUpCooldownSeconds returns the PostScaleUpCooldownSeconds field if non-nil, zero value otherwise.

### GetPostScaleUpCooldownSecondsOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetPostScaleUpCooldownSecondsOk() (*int32, bool)`

GetPostScaleUpCooldownSecondsOk returns a tuple with the PostScaleUpCooldownSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPostScaleUpCooldownSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetPostScaleUpCooldownSeconds(v int32)`

SetPostScaleUpCooldownSeconds sets PostScaleUpCooldownSeconds field to given value.

### HasPostScaleUpCooldownSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasPostScaleUpCooldownSeconds() bool`

HasPostScaleUpCooldownSeconds returns a boolean if a field has been set.

### GetPostScaleDownCooldownSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetPostScaleDownCooldownSeconds() int32`

GetPostScaleDownCooldownSeconds returns the PostScaleDownCooldownSeconds field if non-nil, zero value otherwise.

### GetPostScaleDownCooldownSecondsOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetPostScaleDownCooldownSecondsOk() (*int32, bool)`

GetPostScaleDownCooldownSecondsOk returns a tuple with the PostScaleDownCooldownSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPostScaleDownCooldownSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetPostScaleDownCooldownSeconds(v int32)`

SetPostScaleDownCooldownSeconds sets PostScaleDownCooldownSeconds field to given value.

### HasPostScaleDownCooldownSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasPostScaleDownCooldownSeconds() bool`

HasPostScaleDownCooldownSeconds returns a boolean if a field has been set.

### GetPostReleaseCooldownSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetPostReleaseCooldownSeconds() int32`

GetPostReleaseCooldownSeconds returns the PostReleaseCooldownSeconds field if non-nil, zero value otherwise.

### GetPostReleaseCooldownSecondsOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetPostReleaseCooldownSecondsOk() (*int32, bool)`

GetPostReleaseCooldownSecondsOk returns a tuple with the PostReleaseCooldownSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPostReleaseCooldownSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetPostReleaseCooldownSeconds(v int32)`

SetPostReleaseCooldownSeconds sets PostReleaseCooldownSeconds field to given value.

### HasPostReleaseCooldownSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasPostReleaseCooldownSeconds() bool`

HasPostReleaseCooldownSeconds returns a boolean if a field has been set.

### GetMemCpuRatioRThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetMemCpuRatioRThreshold() float32`

GetMemCpuRatioRThreshold returns the MemCpuRatioRThreshold field if non-nil, zero value otherwise.

### GetMemCpuRatioRThresholdOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetMemCpuRatioRThresholdOk() (*float32, bool)`

GetMemCpuRatioRThresholdOk returns a tuple with the MemCpuRatioRThreshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemCpuRatioRThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetMemCpuRatioRThreshold(v float32)`

SetMemCpuRatioRThreshold sets MemCpuRatioRThreshold field to given value.

### HasMemCpuRatioRThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasMemCpuRatioRThreshold() bool`

HasMemCpuRatioRThreshold returns a boolean if a field has been set.

### GetMemCpuRatioCThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetMemCpuRatioCThreshold() float32`

GetMemCpuRatioCThreshold returns the MemCpuRatioCThreshold field if non-nil, zero value otherwise.

### GetMemCpuRatioCThresholdOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetMemCpuRatioCThresholdOk() (*float32, bool)`

GetMemCpuRatioCThresholdOk returns a tuple with the MemCpuRatioCThreshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemCpuRatioCThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetMemCpuRatioCThreshold(v float32)`

SetMemCpuRatioCThreshold sets MemCpuRatioCThreshold field to given value.

### HasMemCpuRatioCThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasMemCpuRatioCThreshold() bool`

HasMemCpuRatioCThreshold returns a boolean if a field has been set.

### GetMemScaleUpThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetMemScaleUpThreshold() float32`

GetMemScaleUpThreshold returns the MemScaleUpThreshold field if non-nil, zero value otherwise.

### GetMemScaleUpThresholdOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetMemScaleUpThresholdOk() (*float32, bool)`

GetMemScaleUpThresholdOk returns a tuple with the MemScaleUpThreshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemScaleUpThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetMemScaleUpThreshold(v float32)`

SetMemScaleUpThreshold sets MemScaleUpThreshold field to given value.

### HasMemScaleUpThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasMemScaleUpThreshold() bool`

HasMemScaleUpThreshold returns a boolean if a field has been set.

### GetMemScaleDownThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetMemScaleDownThreshold() float32`

GetMemScaleDownThreshold returns the MemScaleDownThreshold field if non-nil, zero value otherwise.

### GetMemScaleDownThresholdOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetMemScaleDownThresholdOk() (*float32, bool)`

GetMemScaleDownThresholdOk returns a tuple with the MemScaleDownThreshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemScaleDownThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetMemScaleDownThreshold(v float32)`

SetMemScaleDownThreshold sets MemScaleDownThreshold field to given value.

### HasMemScaleDownThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasMemScaleDownThreshold() bool`

HasMemScaleDownThreshold returns a boolean if a field has been set.

### GetMinimumMemory

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetMinimumMemory() int32`

GetMinimumMemory returns the MinimumMemory field if non-nil, zero value otherwise.

### GetMinimumMemoryOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetMinimumMemoryOk() (*int32, bool)`

GetMinimumMemoryOk returns a tuple with the MinimumMemory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinimumMemory

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetMinimumMemory(v int32)`

SetMinimumMemory sets MinimumMemory field to given value.

### HasMinimumMemory

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasMinimumMemory() bool`

HasMinimumMemory returns a boolean if a field has been set.

### GetMaximumMemory

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetMaximumMemory() int32`

GetMaximumMemory returns the MaximumMemory field if non-nil, zero value otherwise.

### GetMaximumMemoryOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetMaximumMemoryOk() (*int32, bool)`

GetMaximumMemoryOk returns a tuple with the MaximumMemory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaximumMemory

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetMaximumMemory(v int32)`

SetMaximumMemory sets MaximumMemory field to given value.

### HasMaximumMemory

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasMaximumMemory() bool`

HasMaximumMemory returns a boolean if a field has been set.

### GetAutoscaling

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetAutoscaling() string`

GetAutoscaling returns the Autoscaling field if non-nil, zero value otherwise.

### GetAutoscalingOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetAutoscalingOk() (*string, bool)`

GetAutoscalingOk returns a tuple with the Autoscaling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoscaling

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetAutoscaling(v string)`

SetAutoscaling sets Autoscaling field to given value.

### HasAutoscaling

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasAutoscaling() bool`

HasAutoscaling returns a boolean if a field has been set.

### GetMinCpuThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetMinCpuThreshold() float32`

GetMinCpuThreshold returns the MinCpuThreshold field if non-nil, zero value otherwise.

### GetMinCpuThresholdOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetMinCpuThresholdOk() (*float32, bool)`

GetMinCpuThresholdOk returns a tuple with the MinCpuThreshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinCpuThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetMinCpuThreshold(v float32)`

SetMinCpuThreshold sets MinCpuThreshold field to given value.

### HasMinCpuThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasMinCpuThreshold() bool`

HasMinCpuThreshold returns a boolean if a field has been set.

### GetMaxCpuThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetMaxCpuThreshold() float32`

GetMaxCpuThreshold returns the MaxCpuThreshold field if non-nil, zero value otherwise.

### GetMaxCpuThresholdOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetMaxCpuThresholdOk() (*float32, bool)`

GetMaxCpuThresholdOk returns a tuple with the MaxCpuThreshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxCpuThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetMaxCpuThreshold(v float32)`

SetMaxCpuThreshold sets MaxCpuThreshold field to given value.

### HasMaxCpuThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasMaxCpuThreshold() bool`

HasMaxCpuThreshold returns a boolean if a field has been set.

### GetMinContainers

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetMinContainers() int32`

GetMinContainers returns the MinContainers field if non-nil, zero value otherwise.

### GetMinContainersOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetMinContainersOk() (*int32, bool)`

GetMinContainersOk returns a tuple with the MinContainers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinContainers

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetMinContainers(v int32)`

SetMinContainers sets MinContainers field to given value.

### HasMinContainers

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasMinContainers() bool`

HasMinContainers returns a boolean if a field has been set.

### GetMaxContainers

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetMaxContainers() int32`

GetMaxContainers returns the MaxContainers field if non-nil, zero value otherwise.

### GetMaxContainersOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetMaxContainersOk() (*int32, bool)`

GetMaxContainersOk returns a tuple with the MaxContainers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxContainers

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetMaxContainers(v int32)`

SetMaxContainers sets MaxContainers field to given value.

### HasMaxContainers

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasMaxContainers() bool`

HasMaxContainers returns a boolean if a field has been set.

### GetScaleUpStep

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetScaleUpStep() int32`

GetScaleUpStep returns the ScaleUpStep field if non-nil, zero value otherwise.

### GetScaleUpStepOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetScaleUpStepOk() (*int32, bool)`

GetScaleUpStepOk returns a tuple with the ScaleUpStep field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScaleUpStep

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetScaleUpStep(v int32)`

SetScaleUpStep sets ScaleUpStep field to given value.

### HasScaleUpStep

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasScaleUpStep() bool`

HasScaleUpStep returns a boolean if a field has been set.

### GetScaleDownStep

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetScaleDownStep() int32`

GetScaleDownStep returns the ScaleDownStep field if non-nil, zero value otherwise.

### GetScaleDownStepOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetScaleDownStepOk() (*int32, bool)`

GetScaleDownStepOk returns a tuple with the ScaleDownStep field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScaleDownStep

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetScaleDownStep(v int32)`

SetScaleDownStep sets ScaleDownStep field to given value.

### HasScaleDownStep

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasScaleDownStep() bool`

HasScaleDownStep returns a boolean if a field has been set.

### GetUseHorizontalScale

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetUseHorizontalScale() bool`

GetUseHorizontalScale returns the UseHorizontalScale field if non-nil, zero value otherwise.

### GetUseHorizontalScaleOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetUseHorizontalScaleOk() (*bool, bool)`

GetUseHorizontalScaleOk returns a tuple with the UseHorizontalScale field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseHorizontalScale

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetUseHorizontalScale(v bool)`

SetUseHorizontalScale sets UseHorizontalScale field to given value.

### HasUseHorizontalScale

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasUseHorizontalScale() bool`

HasUseHorizontalScale returns a boolean if a field has been set.

### GetScalingEnabled

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetScalingEnabled() bool`

GetScalingEnabled returns the ScalingEnabled field if non-nil, zero value otherwise.

### GetScalingEnabledOk

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) GetScalingEnabledOk() (*bool, bool)`

GetScalingEnabledOk returns a tuple with the ScalingEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScalingEnabled

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) SetScalingEnabled(v bool)`

SetScalingEnabled sets ScalingEnabled field to given value.

### HasScalingEnabled

`func (o *BatchUpdateServiceSizingPoliciesRequestScheduledServicePoliciesInner) HasScalingEnabled() bool`

HasScalingEnabled returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


