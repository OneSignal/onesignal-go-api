# InAppMessageListItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | UUID of the in-app message. | [optional] 
**AppId** | Pointer to **string** | UUID of the app that owns the in-app message. | [optional] 
**Name** | Pointer to **string** | Name shown in the dashboard. | [optional] 
**Status** | Pointer to **string** | &#x60;scheduled&#x60; (enabled, before &#x60;start_time&#x60;), &#x60;active&#x60;, &#x60;complete&#x60; (past &#x60;end_time&#x60;), or &#x60;disabled&#x60; (paused or saved as a draft). | [optional] 
**Enabled** | Pointer to **bool** | &#x60;false&#x60; while the in-app message is paused or saved as a draft. | [optional] 
**IsActive** | Pointer to **bool** | &#x60;true&#x60; when the in-app message is enabled and inside its schedule. | [optional] 
**StartTime** | Pointer to **string** | When the in-app message becomes eligible to display. | [optional] 
**EndTime** | Pointer to **NullableString** | When the in-app message stops displaying. &#x60;null&#x60; means no end. | [optional] 
**CreatedAt** | Pointer to **string** | When the in-app message was created. | [optional] 
**CreatedSource** | Pointer to **string** | &#x60;api&#x60; for in-app messages created through this API, otherwise &#x60;dashboard&#x60;. | [optional] 
**LabelIds** | Pointer to **[]string** | Dashboard labels on the in-app message. Can be &#x60;null&#x60;. Read-only. | [optional] 

## Methods

### NewInAppMessageListItem

`func NewInAppMessageListItem() *InAppMessageListItem`

NewInAppMessageListItem instantiates a new InAppMessageListItem object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInAppMessageListItemWithDefaults

`func NewInAppMessageListItemWithDefaults() *InAppMessageListItem`

NewInAppMessageListItemWithDefaults instantiates a new InAppMessageListItem object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *InAppMessageListItem) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *InAppMessageListItem) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *InAppMessageListItem) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *InAppMessageListItem) HasId() bool`

HasId returns a boolean if a field has been set.

### GetAppId

`func (o *InAppMessageListItem) GetAppId() string`

GetAppId returns the AppId field if non-nil, zero value otherwise.

### GetAppIdOk

`func (o *InAppMessageListItem) GetAppIdOk() (*string, bool)`

GetAppIdOk returns a tuple with the AppId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppId

`func (o *InAppMessageListItem) SetAppId(v string)`

SetAppId sets AppId field to given value.

### HasAppId

`func (o *InAppMessageListItem) HasAppId() bool`

HasAppId returns a boolean if a field has been set.

### GetName

`func (o *InAppMessageListItem) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InAppMessageListItem) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InAppMessageListItem) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *InAppMessageListItem) HasName() bool`

HasName returns a boolean if a field has been set.

### GetStatus

`func (o *InAppMessageListItem) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *InAppMessageListItem) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *InAppMessageListItem) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *InAppMessageListItem) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetEnabled

`func (o *InAppMessageListItem) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *InAppMessageListItem) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *InAppMessageListItem) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *InAppMessageListItem) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetIsActive

`func (o *InAppMessageListItem) GetIsActive() bool`

GetIsActive returns the IsActive field if non-nil, zero value otherwise.

### GetIsActiveOk

`func (o *InAppMessageListItem) GetIsActiveOk() (*bool, bool)`

GetIsActiveOk returns a tuple with the IsActive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsActive

`func (o *InAppMessageListItem) SetIsActive(v bool)`

SetIsActive sets IsActive field to given value.

### HasIsActive

`func (o *InAppMessageListItem) HasIsActive() bool`

HasIsActive returns a boolean if a field has been set.

### GetStartTime

`func (o *InAppMessageListItem) GetStartTime() string`

GetStartTime returns the StartTime field if non-nil, zero value otherwise.

### GetStartTimeOk

`func (o *InAppMessageListItem) GetStartTimeOk() (*string, bool)`

GetStartTimeOk returns a tuple with the StartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartTime

`func (o *InAppMessageListItem) SetStartTime(v string)`

SetStartTime sets StartTime field to given value.

### HasStartTime

`func (o *InAppMessageListItem) HasStartTime() bool`

HasStartTime returns a boolean if a field has been set.

### GetEndTime

`func (o *InAppMessageListItem) GetEndTime() string`

GetEndTime returns the EndTime field if non-nil, zero value otherwise.

### GetEndTimeOk

`func (o *InAppMessageListItem) GetEndTimeOk() (*string, bool)`

GetEndTimeOk returns a tuple with the EndTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndTime

`func (o *InAppMessageListItem) SetEndTime(v string)`

SetEndTime sets EndTime field to given value.

### HasEndTime

`func (o *InAppMessageListItem) HasEndTime() bool`

HasEndTime returns a boolean if a field has been set.

### SetEndTimeNil

`func (o *InAppMessageListItem) SetEndTimeNil(b bool)`

 SetEndTimeNil sets the value for EndTime to be an explicit nil

### UnsetEndTime
`func (o *InAppMessageListItem) UnsetEndTime()`

UnsetEndTime ensures that no value is present for EndTime, not even an explicit nil
### GetCreatedAt

`func (o *InAppMessageListItem) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *InAppMessageListItem) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *InAppMessageListItem) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *InAppMessageListItem) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetCreatedSource

`func (o *InAppMessageListItem) GetCreatedSource() string`

GetCreatedSource returns the CreatedSource field if non-nil, zero value otherwise.

### GetCreatedSourceOk

`func (o *InAppMessageListItem) GetCreatedSourceOk() (*string, bool)`

GetCreatedSourceOk returns a tuple with the CreatedSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedSource

`func (o *InAppMessageListItem) SetCreatedSource(v string)`

SetCreatedSource sets CreatedSource field to given value.

### HasCreatedSource

`func (o *InAppMessageListItem) HasCreatedSource() bool`

HasCreatedSource returns a boolean if a field has been set.

### GetLabelIds

`func (o *InAppMessageListItem) GetLabelIds() []string`

GetLabelIds returns the LabelIds field if non-nil, zero value otherwise.

### GetLabelIdsOk

`func (o *InAppMessageListItem) GetLabelIdsOk() (*[]string, bool)`

GetLabelIdsOk returns a tuple with the LabelIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabelIds

`func (o *InAppMessageListItem) SetLabelIds(v []string)`

SetLabelIds sets LabelIds field to given value.

### HasLabelIds

`func (o *InAppMessageListItem) HasLabelIds() bool`

HasLabelIds returns a boolean if a field has been set.

### SetLabelIdsNil

`func (o *InAppMessageListItem) SetLabelIdsNil(b bool)`

 SetLabelIdsNil sets the value for LabelIds to be an explicit nil

### UnsetLabelIds
`func (o *InAppMessageListItem) UnsetLabelIds()`

UnsetLabelIds ensures that no value is present for LabelIds, not even an explicit nil

[[Back to API list]](https://github.com/OneSignal/onesignal-go-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-go-api)


