# BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**Label** | Pointer to **string** |  | [optional] 
**DefaultForScheduledAutoscaling** | Pointer to **bool** |  | [optional] 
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

### NewBatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy

`func NewBatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy() *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy`

NewBatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy instantiates a new BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBatchUpdateServiceSizingPoliciesRequestDefaultServicePolicyWithDefaults

`func NewBatchUpdateServiceSizingPoliciesRequestDefaultServicePolicyWithDefaults() *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy`

NewBatchUpdateServiceSizingPoliciesRequestDefaultServicePolicyWithDefaults instantiates a new BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasId() bool`

HasId returns a boolean if a field has been set.

### GetLabel

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetLabel(v string)`

SetLabel sets Label field to given value.

### HasLabel

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasLabel() bool`

HasLabel returns a boolean if a field has been set.

### GetDefaultForScheduledAutoscaling

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetDefaultForScheduledAutoscaling() bool`

GetDefaultForScheduledAutoscaling returns the DefaultForScheduledAutoscaling field if non-nil, zero value otherwise.

### GetDefaultForScheduledAutoscalingOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetDefaultForScheduledAutoscalingOk() (*bool, bool)`

GetDefaultForScheduledAutoscalingOk returns a tuple with the DefaultForScheduledAutoscaling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultForScheduledAutoscaling

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetDefaultForScheduledAutoscaling(v bool)`

SetDefaultForScheduledAutoscaling sets DefaultForScheduledAutoscaling field to given value.

### HasDefaultForScheduledAutoscaling

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasDefaultForScheduledAutoscaling() bool`

HasDefaultForScheduledAutoscaling returns a boolean if a field has been set.

### GetMetricLookbackSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetMetricLookbackSeconds() int32`

GetMetricLookbackSeconds returns the MetricLookbackSeconds field if non-nil, zero value otherwise.

### GetMetricLookbackSecondsOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetMetricLookbackSecondsOk() (*int32, bool)`

GetMetricLookbackSecondsOk returns a tuple with the MetricLookbackSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetricLookbackSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetMetricLookbackSeconds(v int32)`

SetMetricLookbackSeconds sets MetricLookbackSeconds field to given value.

### HasMetricLookbackSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasMetricLookbackSeconds() bool`

HasMetricLookbackSeconds returns a boolean if a field has been set.

### GetPercentile

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetPercentile() float32`

GetPercentile returns the Percentile field if non-nil, zero value otherwise.

### GetPercentileOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetPercentileOk() (*float32, bool)`

GetPercentileOk returns a tuple with the Percentile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPercentile

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetPercentile(v float32)`

SetPercentile sets Percentile field to given value.

### HasPercentile

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasPercentile() bool`

HasPercentile returns a boolean if a field has been set.

### GetPostScaleUpCooldownSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetPostScaleUpCooldownSeconds() int32`

GetPostScaleUpCooldownSeconds returns the PostScaleUpCooldownSeconds field if non-nil, zero value otherwise.

### GetPostScaleUpCooldownSecondsOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetPostScaleUpCooldownSecondsOk() (*int32, bool)`

GetPostScaleUpCooldownSecondsOk returns a tuple with the PostScaleUpCooldownSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPostScaleUpCooldownSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetPostScaleUpCooldownSeconds(v int32)`

SetPostScaleUpCooldownSeconds sets PostScaleUpCooldownSeconds field to given value.

### HasPostScaleUpCooldownSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasPostScaleUpCooldownSeconds() bool`

HasPostScaleUpCooldownSeconds returns a boolean if a field has been set.

### GetPostScaleDownCooldownSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetPostScaleDownCooldownSeconds() int32`

GetPostScaleDownCooldownSeconds returns the PostScaleDownCooldownSeconds field if non-nil, zero value otherwise.

### GetPostScaleDownCooldownSecondsOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetPostScaleDownCooldownSecondsOk() (*int32, bool)`

GetPostScaleDownCooldownSecondsOk returns a tuple with the PostScaleDownCooldownSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPostScaleDownCooldownSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetPostScaleDownCooldownSeconds(v int32)`

SetPostScaleDownCooldownSeconds sets PostScaleDownCooldownSeconds field to given value.

### HasPostScaleDownCooldownSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasPostScaleDownCooldownSeconds() bool`

HasPostScaleDownCooldownSeconds returns a boolean if a field has been set.

### GetPostReleaseCooldownSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetPostReleaseCooldownSeconds() int32`

GetPostReleaseCooldownSeconds returns the PostReleaseCooldownSeconds field if non-nil, zero value otherwise.

### GetPostReleaseCooldownSecondsOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetPostReleaseCooldownSecondsOk() (*int32, bool)`

GetPostReleaseCooldownSecondsOk returns a tuple with the PostReleaseCooldownSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPostReleaseCooldownSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetPostReleaseCooldownSeconds(v int32)`

SetPostReleaseCooldownSeconds sets PostReleaseCooldownSeconds field to given value.

### HasPostReleaseCooldownSeconds

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasPostReleaseCooldownSeconds() bool`

HasPostReleaseCooldownSeconds returns a boolean if a field has been set.

### GetMemCpuRatioRThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetMemCpuRatioRThreshold() float32`

GetMemCpuRatioRThreshold returns the MemCpuRatioRThreshold field if non-nil, zero value otherwise.

### GetMemCpuRatioRThresholdOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetMemCpuRatioRThresholdOk() (*float32, bool)`

GetMemCpuRatioRThresholdOk returns a tuple with the MemCpuRatioRThreshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemCpuRatioRThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetMemCpuRatioRThreshold(v float32)`

SetMemCpuRatioRThreshold sets MemCpuRatioRThreshold field to given value.

### HasMemCpuRatioRThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasMemCpuRatioRThreshold() bool`

HasMemCpuRatioRThreshold returns a boolean if a field has been set.

### GetMemCpuRatioCThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetMemCpuRatioCThreshold() float32`

GetMemCpuRatioCThreshold returns the MemCpuRatioCThreshold field if non-nil, zero value otherwise.

### GetMemCpuRatioCThresholdOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetMemCpuRatioCThresholdOk() (*float32, bool)`

GetMemCpuRatioCThresholdOk returns a tuple with the MemCpuRatioCThreshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemCpuRatioCThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetMemCpuRatioCThreshold(v float32)`

SetMemCpuRatioCThreshold sets MemCpuRatioCThreshold field to given value.

### HasMemCpuRatioCThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasMemCpuRatioCThreshold() bool`

HasMemCpuRatioCThreshold returns a boolean if a field has been set.

### GetMemScaleUpThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetMemScaleUpThreshold() float32`

GetMemScaleUpThreshold returns the MemScaleUpThreshold field if non-nil, zero value otherwise.

### GetMemScaleUpThresholdOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetMemScaleUpThresholdOk() (*float32, bool)`

GetMemScaleUpThresholdOk returns a tuple with the MemScaleUpThreshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemScaleUpThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetMemScaleUpThreshold(v float32)`

SetMemScaleUpThreshold sets MemScaleUpThreshold field to given value.

### HasMemScaleUpThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasMemScaleUpThreshold() bool`

HasMemScaleUpThreshold returns a boolean if a field has been set.

### GetMemScaleDownThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetMemScaleDownThreshold() float32`

GetMemScaleDownThreshold returns the MemScaleDownThreshold field if non-nil, zero value otherwise.

### GetMemScaleDownThresholdOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetMemScaleDownThresholdOk() (*float32, bool)`

GetMemScaleDownThresholdOk returns a tuple with the MemScaleDownThreshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemScaleDownThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetMemScaleDownThreshold(v float32)`

SetMemScaleDownThreshold sets MemScaleDownThreshold field to given value.

### HasMemScaleDownThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasMemScaleDownThreshold() bool`

HasMemScaleDownThreshold returns a boolean if a field has been set.

### GetMinimumMemory

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetMinimumMemory() int32`

GetMinimumMemory returns the MinimumMemory field if non-nil, zero value otherwise.

### GetMinimumMemoryOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetMinimumMemoryOk() (*int32, bool)`

GetMinimumMemoryOk returns a tuple with the MinimumMemory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinimumMemory

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetMinimumMemory(v int32)`

SetMinimumMemory sets MinimumMemory field to given value.

### HasMinimumMemory

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasMinimumMemory() bool`

HasMinimumMemory returns a boolean if a field has been set.

### GetMaximumMemory

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetMaximumMemory() int32`

GetMaximumMemory returns the MaximumMemory field if non-nil, zero value otherwise.

### GetMaximumMemoryOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetMaximumMemoryOk() (*int32, bool)`

GetMaximumMemoryOk returns a tuple with the MaximumMemory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaximumMemory

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetMaximumMemory(v int32)`

SetMaximumMemory sets MaximumMemory field to given value.

### HasMaximumMemory

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasMaximumMemory() bool`

HasMaximumMemory returns a boolean if a field has been set.

### GetAutoscaling

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetAutoscaling() string`

GetAutoscaling returns the Autoscaling field if non-nil, zero value otherwise.

### GetAutoscalingOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetAutoscalingOk() (*string, bool)`

GetAutoscalingOk returns a tuple with the Autoscaling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoscaling

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetAutoscaling(v string)`

SetAutoscaling sets Autoscaling field to given value.

### HasAutoscaling

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasAutoscaling() bool`

HasAutoscaling returns a boolean if a field has been set.

### GetMinCpuThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetMinCpuThreshold() float32`

GetMinCpuThreshold returns the MinCpuThreshold field if non-nil, zero value otherwise.

### GetMinCpuThresholdOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetMinCpuThresholdOk() (*float32, bool)`

GetMinCpuThresholdOk returns a tuple with the MinCpuThreshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinCpuThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetMinCpuThreshold(v float32)`

SetMinCpuThreshold sets MinCpuThreshold field to given value.

### HasMinCpuThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasMinCpuThreshold() bool`

HasMinCpuThreshold returns a boolean if a field has been set.

### GetMaxCpuThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetMaxCpuThreshold() float32`

GetMaxCpuThreshold returns the MaxCpuThreshold field if non-nil, zero value otherwise.

### GetMaxCpuThresholdOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetMaxCpuThresholdOk() (*float32, bool)`

GetMaxCpuThresholdOk returns a tuple with the MaxCpuThreshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxCpuThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetMaxCpuThreshold(v float32)`

SetMaxCpuThreshold sets MaxCpuThreshold field to given value.

### HasMaxCpuThreshold

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasMaxCpuThreshold() bool`

HasMaxCpuThreshold returns a boolean if a field has been set.

### GetMinContainers

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetMinContainers() int32`

GetMinContainers returns the MinContainers field if non-nil, zero value otherwise.

### GetMinContainersOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetMinContainersOk() (*int32, bool)`

GetMinContainersOk returns a tuple with the MinContainers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinContainers

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetMinContainers(v int32)`

SetMinContainers sets MinContainers field to given value.

### HasMinContainers

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasMinContainers() bool`

HasMinContainers returns a boolean if a field has been set.

### GetMaxContainers

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetMaxContainers() int32`

GetMaxContainers returns the MaxContainers field if non-nil, zero value otherwise.

### GetMaxContainersOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetMaxContainersOk() (*int32, bool)`

GetMaxContainersOk returns a tuple with the MaxContainers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxContainers

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetMaxContainers(v int32)`

SetMaxContainers sets MaxContainers field to given value.

### HasMaxContainers

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasMaxContainers() bool`

HasMaxContainers returns a boolean if a field has been set.

### GetScaleUpStep

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetScaleUpStep() int32`

GetScaleUpStep returns the ScaleUpStep field if non-nil, zero value otherwise.

### GetScaleUpStepOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetScaleUpStepOk() (*int32, bool)`

GetScaleUpStepOk returns a tuple with the ScaleUpStep field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScaleUpStep

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetScaleUpStep(v int32)`

SetScaleUpStep sets ScaleUpStep field to given value.

### HasScaleUpStep

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasScaleUpStep() bool`

HasScaleUpStep returns a boolean if a field has been set.

### GetScaleDownStep

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetScaleDownStep() int32`

GetScaleDownStep returns the ScaleDownStep field if non-nil, zero value otherwise.

### GetScaleDownStepOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetScaleDownStepOk() (*int32, bool)`

GetScaleDownStepOk returns a tuple with the ScaleDownStep field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScaleDownStep

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetScaleDownStep(v int32)`

SetScaleDownStep sets ScaleDownStep field to given value.

### HasScaleDownStep

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasScaleDownStep() bool`

HasScaleDownStep returns a boolean if a field has been set.

### GetUseHorizontalScale

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetUseHorizontalScale() bool`

GetUseHorizontalScale returns the UseHorizontalScale field if non-nil, zero value otherwise.

### GetUseHorizontalScaleOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetUseHorizontalScaleOk() (*bool, bool)`

GetUseHorizontalScaleOk returns a tuple with the UseHorizontalScale field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseHorizontalScale

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetUseHorizontalScale(v bool)`

SetUseHorizontalScale sets UseHorizontalScale field to given value.

### HasUseHorizontalScale

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasUseHorizontalScale() bool`

HasUseHorizontalScale returns a boolean if a field has been set.

### GetScalingEnabled

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetScalingEnabled() bool`

GetScalingEnabled returns the ScalingEnabled field if non-nil, zero value otherwise.

### GetScalingEnabledOk

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) GetScalingEnabledOk() (*bool, bool)`

GetScalingEnabledOk returns a tuple with the ScalingEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScalingEnabled

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) SetScalingEnabled(v bool)`

SetScalingEnabled sets ScalingEnabled field to given value.

### HasScalingEnabled

`func (o *BatchUpdateServiceSizingPoliciesRequestDefaultServicePolicy) HasScalingEnabled() bool`

HasScalingEnabled returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


