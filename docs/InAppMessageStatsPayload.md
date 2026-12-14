# InAppMessageStatsPayload

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Stats** | Pointer to [**[]InAppMessageStatsRow**](InAppMessageStatsRow.md) | One row per group. Exactly one row when &#x60;group_by&#x60; is omitted. | [optional] 

## Methods

### NewInAppMessageStatsPayload

`func NewInAppMessageStatsPayload() *InAppMessageStatsPayload`

NewInAppMessageStatsPayload instantiates a new InAppMessageStatsPayload object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInAppMessageStatsPayloadWithDefaults

`func NewInAppMessageStatsPayloadWithDefaults() *InAppMessageStatsPayload`

NewInAppMessageStatsPayloadWithDefaults instantiates a new InAppMessageStatsPayload object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStats

`func (o *InAppMessageStatsPayload) GetStats() []InAppMessageStatsRow`

GetStats returns the Stats field if non-nil, zero value otherwise.

### GetStatsOk

`func (o *InAppMessageStatsPayload) GetStatsOk() (*[]InAppMessageStatsRow, bool)`

GetStatsOk returns a tuple with the Stats field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStats

`func (o *InAppMessageStatsPayload) SetStats(v []InAppMessageStatsRow)`

SetStats sets Stats field to given value.

### HasStats

`func (o *InAppMessageStatsPayload) HasStats() bool`

HasStats returns a boolean if a field has been set.


[[Back to API list]](https://github.com/OneSignal/onesignal-go-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-go-api)


