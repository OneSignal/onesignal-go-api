# CreateInAppMessageInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Name shown in the dashboard. | 
**DisplayDuration** | **int32** | Seconds the in-app message stays on screen. &#x60;0&#x60; keeps it until dismissed. | 
**Html** | **string** | The full HTML document to display. Limited to 20 distinct &#x60;data-onesignal-unique-label&#x60; values. | 
**StartTime** | Pointer to **string** | When the in-app message becomes eligible to display, in ISO 8601 format. Defaults to now. | [optional] 
**EndTime** | Pointer to **NullableString** | When the in-app message stops displaying, in ISO 8601 format. Must not be before &#x60;start_time&#x60;. Defaults to no end. | [optional] 
**Triggers** | Pointer to [**[]InAppMessageTriggerSet**](InAppMessageTriggerSet.md) | Trigger sets that decide when the in-app message shows. Maximum 30. Omit or send &#x60;[]&#x60; to show on app open. | [optional] 
**RedisplayDelay** | Pointer to **int32** | Seconds between showings to the same user. Send together with &#x60;redisplay_limit&#x60;. | [optional] 
**RedisplayLimit** | Pointer to **int32** | Maximum re-showings per user. Send together with &#x60;redisplay_delay&#x60;. &#x60;2147483647&#x60; means unlimited. | [optional] 
**IncludedSegmentIds** | Pointer to **[]string** | UUIDs of the Segments the in-app message is shown to. Every ID must be a Segment of this app. | [optional] 
**ExcludedSegmentIds** | Pointer to **[]string** | UUIDs of the Segments the in-app message is never shown to. | [optional] 

## Methods

### NewCreateInAppMessageInput

`func NewCreateInAppMessageInput(name string, displayDuration int32, html string, ) *CreateInAppMessageInput`

NewCreateInAppMessageInput instantiates a new CreateInAppMessageInput object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateInAppMessageInputWithDefaults

`func NewCreateInAppMessageInputWithDefaults() *CreateInAppMessageInput`

NewCreateInAppMessageInputWithDefaults instantiates a new CreateInAppMessageInput object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *CreateInAppMessageInput) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateInAppMessageInput) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateInAppMessageInput) SetName(v string)`

SetName sets Name field to given value.


### GetDisplayDuration

`func (o *CreateInAppMessageInput) GetDisplayDuration() int32`

GetDisplayDuration returns the DisplayDuration field if non-nil, zero value otherwise.

### GetDisplayDurationOk

`func (o *CreateInAppMessageInput) GetDisplayDurationOk() (*int32, bool)`

GetDisplayDurationOk returns a tuple with the DisplayDuration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplayDuration

`func (o *CreateInAppMessageInput) SetDisplayDuration(v int32)`

SetDisplayDuration sets DisplayDuration field to given value.


### GetHtml

`func (o *CreateInAppMessageInput) GetHtml() string`

GetHtml returns the Html field if non-nil, zero value otherwise.

### GetHtmlOk

`func (o *CreateInAppMessageInput) GetHtmlOk() (*string, bool)`

GetHtmlOk returns a tuple with the Html field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHtml

`func (o *CreateInAppMessageInput) SetHtml(v string)`

SetHtml sets Html field to given value.


### GetStartTime

`func (o *CreateInAppMessageInput) GetStartTime() string`

GetStartTime returns the StartTime field if non-nil, zero value otherwise.

### GetStartTimeOk

`func (o *CreateInAppMessageInput) GetStartTimeOk() (*string, bool)`

GetStartTimeOk returns a tuple with the StartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartTime

`func (o *CreateInAppMessageInput) SetStartTime(v string)`

SetStartTime sets StartTime field to given value.

### HasStartTime

`func (o *CreateInAppMessageInput) HasStartTime() bool`

HasStartTime returns a boolean if a field has been set.

### GetEndTime

`func (o *CreateInAppMessageInput) GetEndTime() string`

GetEndTime returns the EndTime field if non-nil, zero value otherwise.

### GetEndTimeOk

`func (o *CreateInAppMessageInput) GetEndTimeOk() (*string, bool)`

GetEndTimeOk returns a tuple with the EndTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndTime

`func (o *CreateInAppMessageInput) SetEndTime(v string)`

SetEndTime sets EndTime field to given value.

### HasEndTime

`func (o *CreateInAppMessageInput) HasEndTime() bool`

HasEndTime returns a boolean if a field has been set.

### SetEndTimeNil

`func (o *CreateInAppMessageInput) SetEndTimeNil(b bool)`

 SetEndTimeNil sets the value for EndTime to be an explicit nil

### UnsetEndTime
`func (o *CreateInAppMessageInput) UnsetEndTime()`

UnsetEndTime ensures that no value is present for EndTime, not even an explicit nil
### GetTriggers

`func (o *CreateInAppMessageInput) GetTriggers() []InAppMessageTriggerSet`

GetTriggers returns the Triggers field if non-nil, zero value otherwise.

### GetTriggersOk

`func (o *CreateInAppMessageInput) GetTriggersOk() (*[]InAppMessageTriggerSet, bool)`

GetTriggersOk returns a tuple with the Triggers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTriggers

`func (o *CreateInAppMessageInput) SetTriggers(v []InAppMessageTriggerSet)`

SetTriggers sets Triggers field to given value.

### HasTriggers

`func (o *CreateInAppMessageInput) HasTriggers() bool`

HasTriggers returns a boolean if a field has been set.

### GetRedisplayDelay

`func (o *CreateInAppMessageInput) GetRedisplayDelay() int32`

GetRedisplayDelay returns the RedisplayDelay field if non-nil, zero value otherwise.

### GetRedisplayDelayOk

`func (o *CreateInAppMessageInput) GetRedisplayDelayOk() (*int32, bool)`

GetRedisplayDelayOk returns a tuple with the RedisplayDelay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedisplayDelay

`func (o *CreateInAppMessageInput) SetRedisplayDelay(v int32)`

SetRedisplayDelay sets RedisplayDelay field to given value.

### HasRedisplayDelay

`func (o *CreateInAppMessageInput) HasRedisplayDelay() bool`

HasRedisplayDelay returns a boolean if a field has been set.

### GetRedisplayLimit

`func (o *CreateInAppMessageInput) GetRedisplayLimit() int32`

GetRedisplayLimit returns the RedisplayLimit field if non-nil, zero value otherwise.

### GetRedisplayLimitOk

`func (o *CreateInAppMessageInput) GetRedisplayLimitOk() (*int32, bool)`

GetRedisplayLimitOk returns a tuple with the RedisplayLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedisplayLimit

`func (o *CreateInAppMessageInput) SetRedisplayLimit(v int32)`

SetRedisplayLimit sets RedisplayLimit field to given value.

### HasRedisplayLimit

`func (o *CreateInAppMessageInput) HasRedisplayLimit() bool`

HasRedisplayLimit returns a boolean if a field has been set.

### GetIncludedSegmentIds

`func (o *CreateInAppMessageInput) GetIncludedSegmentIds() []string`

GetIncludedSegmentIds returns the IncludedSegmentIds field if non-nil, zero value otherwise.

### GetIncludedSegmentIdsOk

`func (o *CreateInAppMessageInput) GetIncludedSegmentIdsOk() (*[]string, bool)`

GetIncludedSegmentIdsOk returns a tuple with the IncludedSegmentIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludedSegmentIds

`func (o *CreateInAppMessageInput) SetIncludedSegmentIds(v []string)`

SetIncludedSegmentIds sets IncludedSegmentIds field to given value.

### HasIncludedSegmentIds

`func (o *CreateInAppMessageInput) HasIncludedSegmentIds() bool`

HasIncludedSegmentIds returns a boolean if a field has been set.

### GetExcludedSegmentIds

`func (o *CreateInAppMessageInput) GetExcludedSegmentIds() []string`

GetExcludedSegmentIds returns the ExcludedSegmentIds field if non-nil, zero value otherwise.

### GetExcludedSegmentIdsOk

`func (o *CreateInAppMessageInput) GetExcludedSegmentIdsOk() (*[]string, bool)`

GetExcludedSegmentIdsOk returns a tuple with the ExcludedSegmentIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludedSegmentIds

`func (o *CreateInAppMessageInput) SetExcludedSegmentIds(v []string)`

SetExcludedSegmentIds sets ExcludedSegmentIds field to given value.

### HasExcludedSegmentIds

`func (o *CreateInAppMessageInput) HasExcludedSegmentIds() bool`

HasExcludedSegmentIds returns a boolean if a field has been set.


[[Back to API list]](https://github.com/OneSignal/onesignal-go-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-go-api)


