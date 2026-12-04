# CreateOperationRequest1

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** |  | 
**GitRef** | Pointer to **string** |  | [optional] 
**DiskSize** | Pointer to **int32** |  | [optional] 
**ContainerCount** | Pointer to **int32** |  | [optional] 
**ContainerSize** | Pointer to **int32** |  | [optional] 
**Command** | Pointer to **string** |  | [optional] 
**Env** | Pointer to **map[string]string** |  | [optional] 
**Handle** | Pointer to **string** |  | [optional] 
**Certificate** | Pointer to **string** |  | [optional] 
**PrivateKey** | Pointer to **string** |  | [optional] 
**DestinationRegion** | Pointer to **string** |  | [optional] 
**Interactive** | Pointer to **bool** |  | [optional] 
**DestinationAccount** | Pointer to **string** |  | [optional] 
**DestinationAccountId** | Pointer to **int32** |  | [optional] 
**DeployImageId** | Pointer to **int32** |  | [optional] 
**WafStatusRequest** | Pointer to **string** |  | [optional] 
**WafEnabledRulesets** | Pointer to **[]string** |  | [optional] 
**DockerRef** | Pointer to **string** |  | [optional] 
**Automated** | Pointer to **bool** |  | [optional] 
**KeyArn** | Pointer to **string** |  | [optional] 
**InstanceProfile** | Pointer to **string** |  | [optional] 
**ProvisionedIops** | Pointer to **int32** |  | [optional] 
**Daily** | Pointer to **int32** |  | [optional] 
**Monthly** | Pointer to **int32** |  | [optional] 
**Yearly** | Pointer to **int32** |  | [optional] 
**PitrDays** | Pointer to **int32** |  | [optional] 
**MakeCopy** | Pointer to **bool** |  | [optional] 
**KeepFinal** | Pointer to **bool** |  | [optional] 
**EnableBackups** | Pointer to **bool** |  | [optional] 
**EnablePitr** | Pointer to **bool** |  | [optional] 
**Settings** | Pointer to **map[string]string** | Non-sensitive settings for the operation | [optional] 
**SensitiveSettings** | Pointer to **map[string]string** | Sensitive settings for the operation (encrypted) | [optional] 

## Methods

### NewCreateOperationRequest1

`func NewCreateOperationRequest1(type_ string, ) *CreateOperationRequest1`

NewCreateOperationRequest1 instantiates a new CreateOperationRequest1 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateOperationRequest1WithDefaults

`func NewCreateOperationRequest1WithDefaults() *CreateOperationRequest1`

NewCreateOperationRequest1WithDefaults instantiates a new CreateOperationRequest1 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *CreateOperationRequest1) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *CreateOperationRequest1) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *CreateOperationRequest1) SetType(v string)`

SetType sets Type field to given value.


### GetGitRef

`func (o *CreateOperationRequest1) GetGitRef() string`

GetGitRef returns the GitRef field if non-nil, zero value otherwise.

### GetGitRefOk

`func (o *CreateOperationRequest1) GetGitRefOk() (*string, bool)`

GetGitRefOk returns a tuple with the GitRef field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGitRef

`func (o *CreateOperationRequest1) SetGitRef(v string)`

SetGitRef sets GitRef field to given value.

### HasGitRef

`func (o *CreateOperationRequest1) HasGitRef() bool`

HasGitRef returns a boolean if a field has been set.

### GetDiskSize

`func (o *CreateOperationRequest1) GetDiskSize() int32`

GetDiskSize returns the DiskSize field if non-nil, zero value otherwise.

### GetDiskSizeOk

`func (o *CreateOperationRequest1) GetDiskSizeOk() (*int32, bool)`

GetDiskSizeOk returns a tuple with the DiskSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiskSize

`func (o *CreateOperationRequest1) SetDiskSize(v int32)`

SetDiskSize sets DiskSize field to given value.

### HasDiskSize

`func (o *CreateOperationRequest1) HasDiskSize() bool`

HasDiskSize returns a boolean if a field has been set.

### GetContainerCount

`func (o *CreateOperationRequest1) GetContainerCount() int32`

GetContainerCount returns the ContainerCount field if non-nil, zero value otherwise.

### GetContainerCountOk

`func (o *CreateOperationRequest1) GetContainerCountOk() (*int32, bool)`

GetContainerCountOk returns a tuple with the ContainerCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContainerCount

`func (o *CreateOperationRequest1) SetContainerCount(v int32)`

SetContainerCount sets ContainerCount field to given value.

### HasContainerCount

`func (o *CreateOperationRequest1) HasContainerCount() bool`

HasContainerCount returns a boolean if a field has been set.

### GetContainerSize

`func (o *CreateOperationRequest1) GetContainerSize() int32`

GetContainerSize returns the ContainerSize field if non-nil, zero value otherwise.

### GetContainerSizeOk

`func (o *CreateOperationRequest1) GetContainerSizeOk() (*int32, bool)`

GetContainerSizeOk returns a tuple with the ContainerSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContainerSize

`func (o *CreateOperationRequest1) SetContainerSize(v int32)`

SetContainerSize sets ContainerSize field to given value.

### HasContainerSize

`func (o *CreateOperationRequest1) HasContainerSize() bool`

HasContainerSize returns a boolean if a field has been set.

### GetCommand

`func (o *CreateOperationRequest1) GetCommand() string`

GetCommand returns the Command field if non-nil, zero value otherwise.

### GetCommandOk

`func (o *CreateOperationRequest1) GetCommandOk() (*string, bool)`

GetCommandOk returns a tuple with the Command field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommand

`func (o *CreateOperationRequest1) SetCommand(v string)`

SetCommand sets Command field to given value.

### HasCommand

`func (o *CreateOperationRequest1) HasCommand() bool`

HasCommand returns a boolean if a field has been set.

### GetEnv

`func (o *CreateOperationRequest1) GetEnv() map[string]string`

GetEnv returns the Env field if non-nil, zero value otherwise.

### GetEnvOk

`func (o *CreateOperationRequest1) GetEnvOk() (*map[string]string, bool)`

GetEnvOk returns a tuple with the Env field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnv

`func (o *CreateOperationRequest1) SetEnv(v map[string]string)`

SetEnv sets Env field to given value.

### HasEnv

`func (o *CreateOperationRequest1) HasEnv() bool`

HasEnv returns a boolean if a field has been set.

### GetHandle

`func (o *CreateOperationRequest1) GetHandle() string`

GetHandle returns the Handle field if non-nil, zero value otherwise.

### GetHandleOk

`func (o *CreateOperationRequest1) GetHandleOk() (*string, bool)`

GetHandleOk returns a tuple with the Handle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHandle

`func (o *CreateOperationRequest1) SetHandle(v string)`

SetHandle sets Handle field to given value.

### HasHandle

`func (o *CreateOperationRequest1) HasHandle() bool`

HasHandle returns a boolean if a field has been set.

### GetCertificate

`func (o *CreateOperationRequest1) GetCertificate() string`

GetCertificate returns the Certificate field if non-nil, zero value otherwise.

### GetCertificateOk

`func (o *CreateOperationRequest1) GetCertificateOk() (*string, bool)`

GetCertificateOk returns a tuple with the Certificate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCertificate

`func (o *CreateOperationRequest1) SetCertificate(v string)`

SetCertificate sets Certificate field to given value.

### HasCertificate

`func (o *CreateOperationRequest1) HasCertificate() bool`

HasCertificate returns a boolean if a field has been set.

### GetPrivateKey

`func (o *CreateOperationRequest1) GetPrivateKey() string`

GetPrivateKey returns the PrivateKey field if non-nil, zero value otherwise.

### GetPrivateKeyOk

`func (o *CreateOperationRequest1) GetPrivateKeyOk() (*string, bool)`

GetPrivateKeyOk returns a tuple with the PrivateKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivateKey

`func (o *CreateOperationRequest1) SetPrivateKey(v string)`

SetPrivateKey sets PrivateKey field to given value.

### HasPrivateKey

`func (o *CreateOperationRequest1) HasPrivateKey() bool`

HasPrivateKey returns a boolean if a field has been set.

### GetDestinationRegion

`func (o *CreateOperationRequest1) GetDestinationRegion() string`

GetDestinationRegion returns the DestinationRegion field if non-nil, zero value otherwise.

### GetDestinationRegionOk

`func (o *CreateOperationRequest1) GetDestinationRegionOk() (*string, bool)`

GetDestinationRegionOk returns a tuple with the DestinationRegion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationRegion

`func (o *CreateOperationRequest1) SetDestinationRegion(v string)`

SetDestinationRegion sets DestinationRegion field to given value.

### HasDestinationRegion

`func (o *CreateOperationRequest1) HasDestinationRegion() bool`

HasDestinationRegion returns a boolean if a field has been set.

### GetInteractive

`func (o *CreateOperationRequest1) GetInteractive() bool`

GetInteractive returns the Interactive field if non-nil, zero value otherwise.

### GetInteractiveOk

`func (o *CreateOperationRequest1) GetInteractiveOk() (*bool, bool)`

GetInteractiveOk returns a tuple with the Interactive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInteractive

`func (o *CreateOperationRequest1) SetInteractive(v bool)`

SetInteractive sets Interactive field to given value.

### HasInteractive

`func (o *CreateOperationRequest1) HasInteractive() bool`

HasInteractive returns a boolean if a field has been set.

### GetDestinationAccount

`func (o *CreateOperationRequest1) GetDestinationAccount() string`

GetDestinationAccount returns the DestinationAccount field if non-nil, zero value otherwise.

### GetDestinationAccountOk

`func (o *CreateOperationRequest1) GetDestinationAccountOk() (*string, bool)`

GetDestinationAccountOk returns a tuple with the DestinationAccount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationAccount

`func (o *CreateOperationRequest1) SetDestinationAccount(v string)`

SetDestinationAccount sets DestinationAccount field to given value.

### HasDestinationAccount

`func (o *CreateOperationRequest1) HasDestinationAccount() bool`

HasDestinationAccount returns a boolean if a field has been set.

### GetDestinationAccountId

`func (o *CreateOperationRequest1) GetDestinationAccountId() int32`

GetDestinationAccountId returns the DestinationAccountId field if non-nil, zero value otherwise.

### GetDestinationAccountIdOk

`func (o *CreateOperationRequest1) GetDestinationAccountIdOk() (*int32, bool)`

GetDestinationAccountIdOk returns a tuple with the DestinationAccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationAccountId

`func (o *CreateOperationRequest1) SetDestinationAccountId(v int32)`

SetDestinationAccountId sets DestinationAccountId field to given value.

### HasDestinationAccountId

`func (o *CreateOperationRequest1) HasDestinationAccountId() bool`

HasDestinationAccountId returns a boolean if a field has been set.

### GetDeployImageId

`func (o *CreateOperationRequest1) GetDeployImageId() int32`

GetDeployImageId returns the DeployImageId field if non-nil, zero value otherwise.

### GetDeployImageIdOk

`func (o *CreateOperationRequest1) GetDeployImageIdOk() (*int32, bool)`

GetDeployImageIdOk returns a tuple with the DeployImageId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeployImageId

`func (o *CreateOperationRequest1) SetDeployImageId(v int32)`

SetDeployImageId sets DeployImageId field to given value.

### HasDeployImageId

`func (o *CreateOperationRequest1) HasDeployImageId() bool`

HasDeployImageId returns a boolean if a field has been set.

### GetWafStatusRequest

`func (o *CreateOperationRequest1) GetWafStatusRequest() string`

GetWafStatusRequest returns the WafStatusRequest field if non-nil, zero value otherwise.

### GetWafStatusRequestOk

`func (o *CreateOperationRequest1) GetWafStatusRequestOk() (*string, bool)`

GetWafStatusRequestOk returns a tuple with the WafStatusRequest field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWafStatusRequest

`func (o *CreateOperationRequest1) SetWafStatusRequest(v string)`

SetWafStatusRequest sets WafStatusRequest field to given value.

### HasWafStatusRequest

`func (o *CreateOperationRequest1) HasWafStatusRequest() bool`

HasWafStatusRequest returns a boolean if a field has been set.

### GetWafEnabledRulesets

`func (o *CreateOperationRequest1) GetWafEnabledRulesets() []string`

GetWafEnabledRulesets returns the WafEnabledRulesets field if non-nil, zero value otherwise.

### GetWafEnabledRulesetsOk

`func (o *CreateOperationRequest1) GetWafEnabledRulesetsOk() (*[]string, bool)`

GetWafEnabledRulesetsOk returns a tuple with the WafEnabledRulesets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWafEnabledRulesets

`func (o *CreateOperationRequest1) SetWafEnabledRulesets(v []string)`

SetWafEnabledRulesets sets WafEnabledRulesets field to given value.

### HasWafEnabledRulesets

`func (o *CreateOperationRequest1) HasWafEnabledRulesets() bool`

HasWafEnabledRulesets returns a boolean if a field has been set.

### GetDockerRef

`func (o *CreateOperationRequest1) GetDockerRef() string`

GetDockerRef returns the DockerRef field if non-nil, zero value otherwise.

### GetDockerRefOk

`func (o *CreateOperationRequest1) GetDockerRefOk() (*string, bool)`

GetDockerRefOk returns a tuple with the DockerRef field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDockerRef

`func (o *CreateOperationRequest1) SetDockerRef(v string)`

SetDockerRef sets DockerRef field to given value.

### HasDockerRef

`func (o *CreateOperationRequest1) HasDockerRef() bool`

HasDockerRef returns a boolean if a field has been set.

### GetAutomated

`func (o *CreateOperationRequest1) GetAutomated() bool`

GetAutomated returns the Automated field if non-nil, zero value otherwise.

### GetAutomatedOk

`func (o *CreateOperationRequest1) GetAutomatedOk() (*bool, bool)`

GetAutomatedOk returns a tuple with the Automated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutomated

`func (o *CreateOperationRequest1) SetAutomated(v bool)`

SetAutomated sets Automated field to given value.

### HasAutomated

`func (o *CreateOperationRequest1) HasAutomated() bool`

HasAutomated returns a boolean if a field has been set.

### GetKeyArn

`func (o *CreateOperationRequest1) GetKeyArn() string`

GetKeyArn returns the KeyArn field if non-nil, zero value otherwise.

### GetKeyArnOk

`func (o *CreateOperationRequest1) GetKeyArnOk() (*string, bool)`

GetKeyArnOk returns a tuple with the KeyArn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeyArn

`func (o *CreateOperationRequest1) SetKeyArn(v string)`

SetKeyArn sets KeyArn field to given value.

### HasKeyArn

`func (o *CreateOperationRequest1) HasKeyArn() bool`

HasKeyArn returns a boolean if a field has been set.

### GetInstanceProfile

`func (o *CreateOperationRequest1) GetInstanceProfile() string`

GetInstanceProfile returns the InstanceProfile field if non-nil, zero value otherwise.

### GetInstanceProfileOk

`func (o *CreateOperationRequest1) GetInstanceProfileOk() (*string, bool)`

GetInstanceProfileOk returns a tuple with the InstanceProfile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceProfile

`func (o *CreateOperationRequest1) SetInstanceProfile(v string)`

SetInstanceProfile sets InstanceProfile field to given value.

### HasInstanceProfile

`func (o *CreateOperationRequest1) HasInstanceProfile() bool`

HasInstanceProfile returns a boolean if a field has been set.

### GetProvisionedIops

`func (o *CreateOperationRequest1) GetProvisionedIops() int32`

GetProvisionedIops returns the ProvisionedIops field if non-nil, zero value otherwise.

### GetProvisionedIopsOk

`func (o *CreateOperationRequest1) GetProvisionedIopsOk() (*int32, bool)`

GetProvisionedIopsOk returns a tuple with the ProvisionedIops field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProvisionedIops

`func (o *CreateOperationRequest1) SetProvisionedIops(v int32)`

SetProvisionedIops sets ProvisionedIops field to given value.

### HasProvisionedIops

`func (o *CreateOperationRequest1) HasProvisionedIops() bool`

HasProvisionedIops returns a boolean if a field has been set.

### GetDaily

`func (o *CreateOperationRequest1) GetDaily() int32`

GetDaily returns the Daily field if non-nil, zero value otherwise.

### GetDailyOk

`func (o *CreateOperationRequest1) GetDailyOk() (*int32, bool)`

GetDailyOk returns a tuple with the Daily field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDaily

`func (o *CreateOperationRequest1) SetDaily(v int32)`

SetDaily sets Daily field to given value.

### HasDaily

`func (o *CreateOperationRequest1) HasDaily() bool`

HasDaily returns a boolean if a field has been set.

### GetMonthly

`func (o *CreateOperationRequest1) GetMonthly() int32`

GetMonthly returns the Monthly field if non-nil, zero value otherwise.

### GetMonthlyOk

`func (o *CreateOperationRequest1) GetMonthlyOk() (*int32, bool)`

GetMonthlyOk returns a tuple with the Monthly field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMonthly

`func (o *CreateOperationRequest1) SetMonthly(v int32)`

SetMonthly sets Monthly field to given value.

### HasMonthly

`func (o *CreateOperationRequest1) HasMonthly() bool`

HasMonthly returns a boolean if a field has been set.

### GetYearly

`func (o *CreateOperationRequest1) GetYearly() int32`

GetYearly returns the Yearly field if non-nil, zero value otherwise.

### GetYearlyOk

`func (o *CreateOperationRequest1) GetYearlyOk() (*int32, bool)`

GetYearlyOk returns a tuple with the Yearly field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetYearly

`func (o *CreateOperationRequest1) SetYearly(v int32)`

SetYearly sets Yearly field to given value.

### HasYearly

`func (o *CreateOperationRequest1) HasYearly() bool`

HasYearly returns a boolean if a field has been set.

### GetPitrDays

`func (o *CreateOperationRequest1) GetPitrDays() int32`

GetPitrDays returns the PitrDays field if non-nil, zero value otherwise.

### GetPitrDaysOk

`func (o *CreateOperationRequest1) GetPitrDaysOk() (*int32, bool)`

GetPitrDaysOk returns a tuple with the PitrDays field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPitrDays

`func (o *CreateOperationRequest1) SetPitrDays(v int32)`

SetPitrDays sets PitrDays field to given value.

### HasPitrDays

`func (o *CreateOperationRequest1) HasPitrDays() bool`

HasPitrDays returns a boolean if a field has been set.

### GetMakeCopy

`func (o *CreateOperationRequest1) GetMakeCopy() bool`

GetMakeCopy returns the MakeCopy field if non-nil, zero value otherwise.

### GetMakeCopyOk

`func (o *CreateOperationRequest1) GetMakeCopyOk() (*bool, bool)`

GetMakeCopyOk returns a tuple with the MakeCopy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMakeCopy

`func (o *CreateOperationRequest1) SetMakeCopy(v bool)`

SetMakeCopy sets MakeCopy field to given value.

### HasMakeCopy

`func (o *CreateOperationRequest1) HasMakeCopy() bool`

HasMakeCopy returns a boolean if a field has been set.

### GetKeepFinal

`func (o *CreateOperationRequest1) GetKeepFinal() bool`

GetKeepFinal returns the KeepFinal field if non-nil, zero value otherwise.

### GetKeepFinalOk

`func (o *CreateOperationRequest1) GetKeepFinalOk() (*bool, bool)`

GetKeepFinalOk returns a tuple with the KeepFinal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeepFinal

`func (o *CreateOperationRequest1) SetKeepFinal(v bool)`

SetKeepFinal sets KeepFinal field to given value.

### HasKeepFinal

`func (o *CreateOperationRequest1) HasKeepFinal() bool`

HasKeepFinal returns a boolean if a field has been set.

### GetEnableBackups

`func (o *CreateOperationRequest1) GetEnableBackups() bool`

GetEnableBackups returns the EnableBackups field if non-nil, zero value otherwise.

### GetEnableBackupsOk

`func (o *CreateOperationRequest1) GetEnableBackupsOk() (*bool, bool)`

GetEnableBackupsOk returns a tuple with the EnableBackups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnableBackups

`func (o *CreateOperationRequest1) SetEnableBackups(v bool)`

SetEnableBackups sets EnableBackups field to given value.

### HasEnableBackups

`func (o *CreateOperationRequest1) HasEnableBackups() bool`

HasEnableBackups returns a boolean if a field has been set.

### GetEnablePitr

`func (o *CreateOperationRequest1) GetEnablePitr() bool`

GetEnablePitr returns the EnablePitr field if non-nil, zero value otherwise.

### GetEnablePitrOk

`func (o *CreateOperationRequest1) GetEnablePitrOk() (*bool, bool)`

GetEnablePitrOk returns a tuple with the EnablePitr field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnablePitr

`func (o *CreateOperationRequest1) SetEnablePitr(v bool)`

SetEnablePitr sets EnablePitr field to given value.

### HasEnablePitr

`func (o *CreateOperationRequest1) HasEnablePitr() bool`

HasEnablePitr returns a boolean if a field has been set.

### GetSettings

`func (o *CreateOperationRequest1) GetSettings() map[string]string`

GetSettings returns the Settings field if non-nil, zero value otherwise.

### GetSettingsOk

`func (o *CreateOperationRequest1) GetSettingsOk() (*map[string]string, bool)`

GetSettingsOk returns a tuple with the Settings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSettings

`func (o *CreateOperationRequest1) SetSettings(v map[string]string)`

SetSettings sets Settings field to given value.

### HasSettings

`func (o *CreateOperationRequest1) HasSettings() bool`

HasSettings returns a boolean if a field has been set.

### GetSensitiveSettings

`func (o *CreateOperationRequest1) GetSensitiveSettings() map[string]string`

GetSensitiveSettings returns the SensitiveSettings field if non-nil, zero value otherwise.

### GetSensitiveSettingsOk

`func (o *CreateOperationRequest1) GetSensitiveSettingsOk() (*map[string]string, bool)`

GetSensitiveSettingsOk returns a tuple with the SensitiveSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSensitiveSettings

`func (o *CreateOperationRequest1) SetSensitiveSettings(v map[string]string)`

SetSensitiveSettings sets SensitiveSettings field to given value.

### HasSensitiveSettings

`func (o *CreateOperationRequest1) HasSensitiveSettings() bool`

HasSensitiveSettings returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


