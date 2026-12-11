# UpdateInAppMessageRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IsDraft** | **bool** | &#x60;true&#x60; saves the in-app message paused, and pauses it if it was live. &#x60;false&#x60; publishes it, including an in-app message that was paused before this update. | 
**InAppMessage** | [**UpdateInAppMessageInput**](UpdateInAppMessageInput.md) |  | 

## Methods

### NewUpdateInAppMessageRequest

`func NewUpdateInAppMessageRequest(isDraft bool, inAppMessage UpdateInAppMessageInput, ) *UpdateInAppMessageRequest`

NewUpdateInAppMessageRequest instantiates a new UpdateInAppMessageRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateInAppMessageRequestWithDefaults

`func NewUpdateInAppMessageRequestWithDefaults() *UpdateInAppMessageRequest`

NewUpdateInAppMessageRequestWithDefaults instantiates a new UpdateInAppMessageRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIsDraft

`func (o *UpdateInAppMessageRequest) GetIsDraft() bool`

GetIsDraft returns the IsDraft field if non-nil, zero value otherwise.

### GetIsDraftOk

`func (o *UpdateInAppMessageRequest) GetIsDraftOk() (*bool, bool)`

GetIsDraftOk returns a tuple with the IsDraft field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsDraft

`func (o *UpdateInAppMessageRequest) SetIsDraft(v bool)`

SetIsDraft sets IsDraft field to given value.


### GetInAppMessage

`func (o *UpdateInAppMessageRequest) GetInAppMessage() UpdateInAppMessageInput`

GetInAppMessage returns the InAppMessage field if non-nil, zero value otherwise.

### GetInAppMessageOk

`func (o *UpdateInAppMessageRequest) GetInAppMessageOk() (*UpdateInAppMessageInput, bool)`

GetInAppMessageOk returns a tuple with the InAppMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInAppMessage

`func (o *UpdateInAppMessageRequest) SetInAppMessage(v UpdateInAppMessageInput)`

SetInAppMessage sets InAppMessage field to given value.



[[Back to API list]](https://github.com/OneSignal/onesignal-go-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-go-api)


