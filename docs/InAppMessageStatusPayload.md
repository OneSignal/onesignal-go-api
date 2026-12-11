# InAppMessageStatusPayload

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | Pointer to **string** | The in-app message&#39;s new status: &#x60;disabled&#x60; after pausing. &#x60;active&#x60;, &#x60;scheduled&#x60;, or &#x60;complete&#x60; after resuming, depending on its schedule. | [optional] 

## Methods

### NewInAppMessageStatusPayload

`func NewInAppMessageStatusPayload() *InAppMessageStatusPayload`

NewInAppMessageStatusPayload instantiates a new InAppMessageStatusPayload object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInAppMessageStatusPayloadWithDefaults

`func NewInAppMessageStatusPayloadWithDefaults() *InAppMessageStatusPayload`

NewInAppMessageStatusPayloadWithDefaults instantiates a new InAppMessageStatusPayload object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStatus

`func (o *InAppMessageStatusPayload) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *InAppMessageStatusPayload) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *InAppMessageStatusPayload) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *InAppMessageStatusPayload) HasStatus() bool`

HasStatus returns a boolean if a field has been set.


[[Back to API list]](https://github.com/OneSignal/onesignal-go-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-go-api)


