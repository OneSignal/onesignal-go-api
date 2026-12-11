# SetInAppMessageEnabledRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | **bool** | &#x60;true&#x60; resumes delivery. &#x60;false&#x60; pauses it. | 

## Methods

### NewSetInAppMessageEnabledRequest

`func NewSetInAppMessageEnabledRequest(enabled bool, ) *SetInAppMessageEnabledRequest`

NewSetInAppMessageEnabledRequest instantiates a new SetInAppMessageEnabledRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSetInAppMessageEnabledRequestWithDefaults

`func NewSetInAppMessageEnabledRequestWithDefaults() *SetInAppMessageEnabledRequest`

NewSetInAppMessageEnabledRequestWithDefaults instantiates a new SetInAppMessageEnabledRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *SetInAppMessageEnabledRequest) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *SetInAppMessageEnabledRequest) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *SetInAppMessageEnabledRequest) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.



[[Back to API list]](https://github.com/OneSignal/onesignal-go-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-go-api)


