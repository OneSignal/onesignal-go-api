# InAppMessageDetail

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
**DisplayDuration** | Pointer to **int32** | Seconds the in-app message stays on screen. &#x60;0&#x60; keeps it until dismissed. | [optional] 
**RedisplayDelay** | Pointer to **NullableInt32** | Seconds between showings to the same user. &#x60;null&#x60; with a &#x60;null&#x60; &#x60;redisplay_limit&#x60; means the in-app message shows once. | [optional] 
**RedisplayLimit** | Pointer to **NullableInt32** | Maximum re-showings per user. &#x60;2147483647&#x60; means unlimited. | [optional] 
**IncludedSegmentIds** | Pointer to **[]string** | UUIDs of the Segments the in-app message is shown to. | [optional] 
**ExcludedSegmentIds** | Pointer to **[]string** | UUIDs of the Segments the in-app message is never shown to. | [optional] 
**Triggers** | Pointer to [**[]InAppMessageTriggerSet**](InAppMessageTriggerSet.md) | Trigger sets. The in-app message shows when any set fires. An empty array means the in-app message shows on app open. | [optional] 
**Html** | Pointer to **NullableString** | The in-app message&#39;s HTML. For an in-app message with language variants, the HTML of its default language. For an in-app message built with the Block Editor, the rendered HTML of its default language. | [optional] 

## Methods

### NewInAppMessageDetail

`func NewInAppMessageDetail() *InAppMessageDetail`

NewInAppMessageDetail instantiates a new InAppMessageDetail object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInAppMessageDetailWithDefaults

`func NewInAppMessageDetailWithDefaults() *InAppMessageDetail`

NewInAppMessageDetailWithDefaults instantiates a new InAppMessageDetail object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *InAppMessageDetail) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *InAppMessageDetail) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *InAppMessageDetail) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *InAppMessageDetail) HasId() bool`

HasId returns a boolean if a field has been set.

### GetAppId

`func (o *InAppMessageDetail) GetAppId() string`

GetAppId returns the AppId field if non-nil, zero value otherwise.

### GetAppIdOk

`func (o *InAppMessageDetail) GetAppIdOk() (*string, bool)`

GetAppIdOk returns a tuple with the AppId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppId

`func (o *InAppMessageDetail) SetAppId(v string)`

SetAppId sets AppId field to given value.

### HasAppId

`func (o *InAppMessageDetail) HasAppId() bool`

HasAppId returns a boolean if a field has been set.

### GetName

`func (o *InAppMessageDetail) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *InAppMessageDetail) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *InAppMessageDetail) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *InAppMessageDetail) HasName() bool`

HasName returns a boolean if a field has been set.

### GetStatus

`func (o *InAppMessageDetail) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *InAppMessageDetail) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *InAppMessageDetail) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *InAppMessageDetail) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetEnabled

`func (o *InAppMessageDetail) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *InAppMessageDetail) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *InAppMessageDetail) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *InAppMessageDetail) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetIsActive

`func (o *InAppMessageDetail) GetIsActive() bool`

GetIsActive returns the IsActive field if non-nil, zero value otherwise.

### GetIsActiveOk

`func (o *InAppMessageDetail) GetIsActiveOk() (*bool, bool)`

GetIsActiveOk returns a tuple with the IsActive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsActive

`func (o *InAppMessageDetail) SetIsActive(v bool)`

SetIsActive sets IsActive field to given value.

### HasIsActive

`func (o *InAppMessageDetail) HasIsActive() bool`

HasIsActive returns a boolean if a field has been set.

### GetStartTime

`func (o *InAppMessageDetail) GetStartTime() string`

GetStartTime returns the StartTime field if non-nil, zero value otherwise.

### GetStartTimeOk

`func (o *InAppMessageDetail) GetStartTimeOk() (*string, bool)`

GetStartTimeOk returns a tuple with the StartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartTime

`func (o *InAppMessageDetail) SetStartTime(v string)`

SetStartTime sets StartTime field to given value.

### HasStartTime

`func (o *InAppMessageDetail) HasStartTime() bool`

HasStartTime returns a boolean if a field has been set.

### GetEndTime

`func (o *InAppMessageDetail) GetEndTime() string`

GetEndTime returns the EndTime field if non-nil, zero value otherwise.

### GetEndTimeOk

`func (o *InAppMessageDetail) GetEndTimeOk() (*string, bool)`

GetEndTimeOk returns a tuple with the EndTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndTime

`func (o *InAppMessageDetail) SetEndTime(v string)`

SetEndTime sets EndTime field to given value.

### HasEndTime

`func (o *InAppMessageDetail) HasEndTime() bool`

HasEndTime returns a boolean if a field has been set.

### SetEndTimeNil

`func (o *InAppMessageDetail) SetEndTimeNil(b bool)`

 SetEndTimeNil sets the value for EndTime to be an explicit nil

### UnsetEndTime
`func (o *InAppMessageDetail) UnsetEndTime()`

UnsetEndTime ensures that no value is present for EndTime, not even an explicit nil
### GetCreatedAt

`func (o *InAppMessageDetail) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *InAppMessageDetail) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *InAppMessageDetail) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *InAppMessageDetail) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetCreatedSource

`func (o *InAppMessageDetail) GetCreatedSource() string`

GetCreatedSource returns the CreatedSource field if non-nil, zero value otherwise.

### GetCreatedSourceOk

`func (o *InAppMessageDetail) GetCreatedSourceOk() (*string, bool)`

GetCreatedSourceOk returns a tuple with the CreatedSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedSource

`func (o *InAppMessageDetail) SetCreatedSource(v string)`

SetCreatedSource sets CreatedSource field to given value.

### HasCreatedSource

`func (o *InAppMessageDetail) HasCreatedSource() bool`

HasCreatedSource returns a boolean if a field has been set.

### GetLabelIds

`func (o *InAppMessageDetail) GetLabelIds() []string`

GetLabelIds returns the LabelIds field if non-nil, zero value otherwise.

### GetLabelIdsOk

`func (o *InAppMessageDetail) GetLabelIdsOk() (*[]string, bool)`

GetLabelIdsOk returns a tuple with the LabelIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabelIds

`func (o *InAppMessageDetail) SetLabelIds(v []string)`

SetLabelIds sets LabelIds field to given value.

### HasLabelIds

`func (o *InAppMessageDetail) HasLabelIds() bool`

HasLabelIds returns a boolean if a field has been set.

### SetLabelIdsNil

`func (o *InAppMessageDetail) SetLabelIdsNil(b bool)`

 SetLabelIdsNil sets the value for LabelIds to be an explicit nil

### UnsetLabelIds
`func (o *InAppMessageDetail) UnsetLabelIds()`

UnsetLabelIds ensures that no value is present for LabelIds, not even an explicit nil
### GetDisplayDuration

`func (o *InAppMessageDetail) GetDisplayDuration() int32`

GetDisplayDuration returns the DisplayDuration field if non-nil, zero value otherwise.

### GetDisplayDurationOk

`func (o *InAppMessageDetail) GetDisplayDurationOk() (*int32, bool)`

GetDisplayDurationOk returns a tuple with the DisplayDuration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplayDuration

`func (o *InAppMessageDetail) SetDisplayDuration(v int32)`

SetDisplayDuration sets DisplayDuration field to given value.

### HasDisplayDuration

`func (o *InAppMessageDetail) HasDisplayDuration() bool`

HasDisplayDuration returns a boolean if a field has been set.

### GetRedisplayDelay

`func (o *InAppMessageDetail) GetRedisplayDelay() int32`

GetRedisplayDelay returns the RedisplayDelay field if non-nil, zero value otherwise.

### GetRedisplayDelayOk

`func (o *InAppMessageDetail) GetRedisplayDelayOk() (*int32, bool)`

GetRedisplayDelayOk returns a tuple with the RedisplayDelay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedisplayDelay

`func (o *InAppMessageDetail) SetRedisplayDelay(v int32)`

SetRedisplayDelay sets RedisplayDelay field to given value.

### HasRedisplayDelay

`func (o *InAppMessageDetail) HasRedisplayDelay() bool`

HasRedisplayDelay returns a boolean if a field has been set.

### SetRedisplayDelayNil

`func (o *InAppMessageDetail) SetRedisplayDelayNil(b bool)`

 SetRedisplayDelayNil sets the value for RedisplayDelay to be an explicit nil

### UnsetRedisplayDelay
`func (o *InAppMessageDetail) UnsetRedisplayDelay()`

UnsetRedisplayDelay ensures that no value is present for RedisplayDelay, not even an explicit nil
### GetRedisplayLimit

`func (o *InAppMessageDetail) GetRedisplayLimit() int32`

GetRedisplayLimit returns the RedisplayLimit field if non-nil, zero value otherwise.

### GetRedisplayLimitOk

`func (o *InAppMessageDetail) GetRedisplayLimitOk() (*int32, bool)`

GetRedisplayLimitOk returns a tuple with the RedisplayLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedisplayLimit

`func (o *InAppMessageDetail) SetRedisplayLimit(v int32)`

SetRedisplayLimit sets RedisplayLimit field to given value.

### HasRedisplayLimit

`func (o *InAppMessageDetail) HasRedisplayLimit() bool`

HasRedisplayLimit returns a boolean if a field has been set.

### SetRedisplayLimitNil

`func (o *InAppMessageDetail) SetRedisplayLimitNil(b bool)`

 SetRedisplayLimitNil sets the value for RedisplayLimit to be an explicit nil

### UnsetRedisplayLimit
`func (o *InAppMessageDetail) UnsetRedisplayLimit()`

UnsetRedisplayLimit ensures that no value is present for RedisplayLimit, not even an explicit nil
### GetIncludedSegmentIds

`func (o *InAppMessageDetail) GetIncludedSegmentIds() []string`

GetIncludedSegmentIds returns the IncludedSegmentIds field if non-nil, zero value otherwise.

### GetIncludedSegmentIdsOk

`func (o *InAppMessageDetail) GetIncludedSegmentIdsOk() (*[]string, bool)`

GetIncludedSegmentIdsOk returns a tuple with the IncludedSegmentIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludedSegmentIds

`func (o *InAppMessageDetail) SetIncludedSegmentIds(v []string)`

SetIncludedSegmentIds sets IncludedSegmentIds field to given value.

### HasIncludedSegmentIds

`func (o *InAppMessageDetail) HasIncludedSegmentIds() bool`

HasIncludedSegmentIds returns a boolean if a field has been set.

### GetExcludedSegmentIds

`func (o *InAppMessageDetail) GetExcludedSegmentIds() []string`

GetExcludedSegmentIds returns the ExcludedSegmentIds field if non-nil, zero value otherwise.

### GetExcludedSegmentIdsOk

`func (o *InAppMessageDetail) GetExcludedSegmentIdsOk() (*[]string, bool)`

GetExcludedSegmentIdsOk returns a tuple with the ExcludedSegmentIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludedSegmentIds

`func (o *InAppMessageDetail) SetExcludedSegmentIds(v []string)`

SetExcludedSegmentIds sets ExcludedSegmentIds field to given value.

### HasExcludedSegmentIds

`func (o *InAppMessageDetail) HasExcludedSegmentIds() bool`

HasExcludedSegmentIds returns a boolean if a field has been set.

### GetTriggers

`func (o *InAppMessageDetail) GetTriggers() []InAppMessageTriggerSet`

GetTriggers returns the Triggers field if non-nil, zero value otherwise.

### GetTriggersOk

`func (o *InAppMessageDetail) GetTriggersOk() (*[]InAppMessageTriggerSet, bool)`

GetTriggersOk returns a tuple with the Triggers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTriggers

`func (o *InAppMessageDetail) SetTriggers(v []InAppMessageTriggerSet)`

SetTriggers sets Triggers field to given value.

### HasTriggers

`func (o *InAppMessageDetail) HasTriggers() bool`

HasTriggers returns a boolean if a field has been set.

### GetHtml

`func (o *InAppMessageDetail) GetHtml() string`

GetHtml returns the Html field if non-nil, zero value otherwise.

### GetHtmlOk

`func (o *InAppMessageDetail) GetHtmlOk() (*string, bool)`

GetHtmlOk returns a tuple with the Html field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHtml

`func (o *InAppMessageDetail) SetHtml(v string)`

SetHtml sets Html field to given value.

### HasHtml

`func (o *InAppMessageDetail) HasHtml() bool`

HasHtml returns a boolean if a field has been set.

### SetHtmlNil

`func (o *InAppMessageDetail) SetHtmlNil(b bool)`

 SetHtmlNil sets the value for Html to be an explicit nil

### UnsetHtml
`func (o *InAppMessageDetail) UnsetHtml()`

UnsetHtml ensures that no value is present for Html, not even an explicit nil

[[Back to API list]](https://github.com/OneSignal/onesignal-go-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-go-api)


