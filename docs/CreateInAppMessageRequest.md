# CreateInAppMessageRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IsDraft** | **bool** | &#x60;true&#x60; saves the in-app message as a paused draft. &#x60;false&#x60; publishes it. | 
**InAppMessage** | [**CreateInAppMessageInput**](CreateInAppMessageInput.md) |  | 

## Methods

### NewCreateInAppMessageRequest

`func NewCreateInAppMessageRequest(isDraft bool, inAppMessage CreateInAppMessageInput, ) *CreateInAppMessageRequest`

NewCreateInAppMessageRequest instantiates a new CreateInAppMessageRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateInAppMessageRequestWithDefaults

`func NewCreateInAppMessageRequestWithDefaults() *CreateInAppMessageRequest`

NewCreateInAppMessageRequestWithDefaults instantiates a new CreateInAppMessageRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIsDraft

`func (o *CreateInAppMessageRequest) GetIsDraft() bool`

GetIsDraft returns the IsDraft field if non-nil, zero value otherwise.

### GetIsDraftOk

`func (o *CreateInAppMessageRequest) GetIsDraftOk() (*bool, bool)`

GetIsDraftOk returns a tuple with the IsDraft field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsDraft

`func (o *CreateInAppMessageRequest) SetIsDraft(v bool)`

SetIsDraft sets IsDraft field to given value.


### GetInAppMessage

`func (o *CreateInAppMessageRequest) GetInAppMessage() CreateInAppMessageInput`

GetInAppMessage returns the InAppMessage field if non-nil, zero value otherwise.

### GetInAppMessageOk

`func (o *CreateInAppMessageRequest) GetInAppMessageOk() (*CreateInAppMessageInput, bool)`

GetInAppMessageOk returns a tuple with the InAppMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInAppMessage

`func (o *CreateInAppMessageRequest) SetInAppMessage(v CreateInAppMessageInput)`

SetInAppMessage sets InAppMessage field to given value.



[[Back to API list]](https://github.com/OneSignal/onesignal-go-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-go-api)


