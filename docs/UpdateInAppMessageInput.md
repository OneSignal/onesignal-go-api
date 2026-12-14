# UpdateInAppMessageInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Name shown in the dashboard. | 
**DisplayDuration** | **int32** | Seconds the in-app message stays on screen. &#x60;0&#x60; keeps it until dismissed. | 
**Html** | **string** | The full HTML document to display. Stored as a new version on every update, so it is required even when unchanged. Limited to 20 distinct &#x60;data-onesignal-unique-label&#x60; values. | 
**StartTime** | **string** | When the in-app message becomes eligible to display, in ISO 8601 format. Send the stored value back to keep it. | 
**EndTime** | **NullableString** | When the in-app message stops displaying, in ISO 8601 format. Must not be before &#x60;start_time&#x60;. The key is required. Send the stored value to keep it, or &#x60;null&#x60; for no end. | 
**Triggers** | [**[]InAppMessageTriggerSet**](InAppMessageTriggerSet.md) | Trigger sets that decide when the in-app message shows. Maximum 30. The key is required. Send the stored sets to keep them, or &#x60;[]&#x60; to show on app open. | 
**RedisplayDelay** | Pointer to **NullableInt32** | Seconds between showings to the same user. Send together with &#x60;redisplay_limit&#x60;. Omit both to keep the stored pair. Send both as &#x60;null&#x60; to show the in-app message once. | [optional] 
**RedisplayLimit** | Pointer to **NullableInt32** | Maximum re-showings per user. Send together with &#x60;redisplay_delay&#x60;. &#x60;2147483647&#x60; means unlimited. | [optional] 
**IncludedSegmentIds** | Pointer to **[]string** | UUIDs of the Segments the in-app message is shown to. Every ID must be a Segment of this app. Omit to keep the stored list. Send &#x60;[]&#x60; to clear it. | [optional] 
**ExcludedSegmentIds** | Pointer to **[]string** | UUIDs of the Segments the in-app message is never shown to. Omit to keep the stored list. Send &#x60;[]&#x60; to clear it. | [optional] 

## Methods

### NewUpdateInAppMessageInput

`func NewUpdateInAppMessageInput(name string, displayDuration int32, html string, startTime string, endTime NullableString, triggers []InAppMessageTriggerSet, ) *UpdateInAppMessageInput`

NewUpdateInAppMessageInput instantiates a new UpdateInAppMessageInput object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateInAppMessageInputWithDefaults

`func NewUpdateInAppMessageInputWithDefaults() *UpdateInAppMessageInput`

NewUpdateInAppMessageInputWithDefaults instantiates a new UpdateInAppMessageInput object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *UpdateInAppMessageInput) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UpdateInAppMessageInput) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UpdateInAppMessageInput) SetName(v string)`

SetName sets Name field to given value.


### GetDisplayDuration

`func (o *UpdateInAppMessageInput) GetDisplayDuration() int32`

GetDisplayDuration returns the DisplayDuration field if non-nil, zero value otherwise.

### GetDisplayDurationOk

`func (o *UpdateInAppMessageInput) GetDisplayDurationOk() (*int32, bool)`

GetDisplayDurationOk returns a tuple with the DisplayDuration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplayDuration

`func (o *UpdateInAppMessageInput) SetDisplayDuration(v int32)`

SetDisplayDuration sets DisplayDuration field to given value.


### GetHtml

`func (o *UpdateInAppMessageInput) GetHtml() string`

GetHtml returns the Html field if non-nil, zero value otherwise.

### GetHtmlOk

`func (o *UpdateInAppMessageInput) GetHtmlOk() (*string, bool)`

GetHtmlOk returns a tuple with the Html field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHtml

`func (o *UpdateInAppMessageInput) SetHtml(v string)`

SetHtml sets Html field to given value.


### GetStartTime

`func (o *UpdateInAppMessageInput) GetStartTime() string`

GetStartTime returns the StartTime field if non-nil, zero value otherwise.

### GetStartTimeOk

`func (o *UpdateInAppMessageInput) GetStartTimeOk() (*string, bool)`

GetStartTimeOk returns a tuple with the StartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartTime

`func (o *UpdateInAppMessageInput) SetStartTime(v string)`

SetStartTime sets StartTime field to given value.


### GetEndTime

`func (o *UpdateInAppMessageInput) GetEndTime() string`

GetEndTime returns the EndTime field if non-nil, zero value otherwise.

### GetEndTimeOk

`func (o *UpdateInAppMessageInput) GetEndTimeOk() (*string, bool)`

GetEndTimeOk returns a tuple with the EndTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndTime

`func (o *UpdateInAppMessageInput) SetEndTime(v string)`

SetEndTime sets EndTime field to given value.


### SetEndTimeNil

`func (o *UpdateInAppMessageInput) SetEndTimeNil(b bool)`

 SetEndTimeNil sets the value for EndTime to be an explicit nil

### UnsetEndTime
`func (o *UpdateInAppMessageInput) UnsetEndTime()`

UnsetEndTime ensures that no value is present for EndTime, not even an explicit nil
### GetTriggers

`func (o *UpdateInAppMessageInput) GetTriggers() []InAppMessageTriggerSet`

GetTriggers returns the Triggers field if non-nil, zero value otherwise.

### GetTriggersOk

`func (o *UpdateInAppMessageInput) GetTriggersOk() (*[]InAppMessageTriggerSet, bool)`

GetTriggersOk returns a tuple with the Triggers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTriggers

`func (o *UpdateInAppMessageInput) SetTriggers(v []InAppMessageTriggerSet)`

SetTriggers sets Triggers field to given value.


### GetRedisplayDelay

`func (o *UpdateInAppMessageInput) GetRedisplayDelay() int32`

GetRedisplayDelay returns the RedisplayDelay field if non-nil, zero value otherwise.

### GetRedisplayDelayOk

`func (o *UpdateInAppMessageInput) GetRedisplayDelayOk() (*int32, bool)`

GetRedisplayDelayOk returns a tuple with the RedisplayDelay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedisplayDelay

`func (o *UpdateInAppMessageInput) SetRedisplayDelay(v int32)`

SetRedisplayDelay sets RedisplayDelay field to given value.

### HasRedisplayDelay

`func (o *UpdateInAppMessageInput) HasRedisplayDelay() bool`

HasRedisplayDelay returns a boolean if a field has been set.

### SetRedisplayDelayNil

`func (o *UpdateInAppMessageInput) SetRedisplayDelayNil(b bool)`

 SetRedisplayDelayNil sets the value for RedisplayDelay to be an explicit nil

### UnsetRedisplayDelay
`func (o *UpdateInAppMessageInput) UnsetRedisplayDelay()`

UnsetRedisplayDelay ensures that no value is present for RedisplayDelay, not even an explicit nil
### GetRedisplayLimit

`func (o *UpdateInAppMessageInput) GetRedisplayLimit() int32`

GetRedisplayLimit returns the RedisplayLimit field if non-nil, zero value otherwise.

### GetRedisplayLimitOk

`func (o *UpdateInAppMessageInput) GetRedisplayLimitOk() (*int32, bool)`

GetRedisplayLimitOk returns a tuple with the RedisplayLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedisplayLimit

`func (o *UpdateInAppMessageInput) SetRedisplayLimit(v int32)`

SetRedisplayLimit sets RedisplayLimit field to given value.

### HasRedisplayLimit

`func (o *UpdateInAppMessageInput) HasRedisplayLimit() bool`

HasRedisplayLimit returns a boolean if a field has been set.

### SetRedisplayLimitNil

`func (o *UpdateInAppMessageInput) SetRedisplayLimitNil(b bool)`

 SetRedisplayLimitNil sets the value for RedisplayLimit to be an explicit nil

### UnsetRedisplayLimit
`func (o *UpdateInAppMessageInput) UnsetRedisplayLimit()`

UnsetRedisplayLimit ensures that no value is present for RedisplayLimit, not even an explicit nil
### GetIncludedSegmentIds

`func (o *UpdateInAppMessageInput) GetIncludedSegmentIds() []string`

GetIncludedSegmentIds returns the IncludedSegmentIds field if non-nil, zero value otherwise.

### GetIncludedSegmentIdsOk

`func (o *UpdateInAppMessageInput) GetIncludedSegmentIdsOk() (*[]string, bool)`

GetIncludedSegmentIdsOk returns a tuple with the IncludedSegmentIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludedSegmentIds

`func (o *UpdateInAppMessageInput) SetIncludedSegmentIds(v []string)`

SetIncludedSegmentIds sets IncludedSegmentIds field to given value.

### HasIncludedSegmentIds

`func (o *UpdateInAppMessageInput) HasIncludedSegmentIds() bool`

HasIncludedSegmentIds returns a boolean if a field has been set.

### GetExcludedSegmentIds

`func (o *UpdateInAppMessageInput) GetExcludedSegmentIds() []string`

GetExcludedSegmentIds returns the ExcludedSegmentIds field if non-nil, zero value otherwise.

### GetExcludedSegmentIdsOk

`func (o *UpdateInAppMessageInput) GetExcludedSegmentIdsOk() (*[]string, bool)`

GetExcludedSegmentIdsOk returns a tuple with the ExcludedSegmentIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludedSegmentIds

`func (o *UpdateInAppMessageInput) SetExcludedSegmentIds(v []string)`

SetExcludedSegmentIds sets ExcludedSegmentIds field to given value.

### HasExcludedSegmentIds

`func (o *UpdateInAppMessageInput) HasExcludedSegmentIds() bool`

HasExcludedSegmentIds returns a boolean if a field has been set.


[[Back to API list]](https://github.com/OneSignal/onesignal-go-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-go-api)


