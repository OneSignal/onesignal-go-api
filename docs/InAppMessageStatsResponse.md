# InAppMessageStatsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | Pointer to **bool** | &#x60;true&#x60; when the request succeeded. | [optional] 
**Payload** | Pointer to [**InAppMessageStatsPayload**](InAppMessageStatsPayload.md) |  | [optional] 

## Methods

### NewInAppMessageStatsResponse

`func NewInAppMessageStatsResponse() *InAppMessageStatsResponse`

NewInAppMessageStatsResponse instantiates a new InAppMessageStatsResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInAppMessageStatsResponseWithDefaults

`func NewInAppMessageStatsResponseWithDefaults() *InAppMessageStatsResponse`

NewInAppMessageStatsResponseWithDefaults instantiates a new InAppMessageStatsResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *InAppMessageStatsResponse) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *InAppMessageStatsResponse) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *InAppMessageStatsResponse) SetSuccess(v bool)`

SetSuccess sets Success field to given value.

### HasSuccess

`func (o *InAppMessageStatsResponse) HasSuccess() bool`

HasSuccess returns a boolean if a field has been set.

### GetPayload

`func (o *InAppMessageStatsResponse) GetPayload() InAppMessageStatsPayload`

GetPayload returns the Payload field if non-nil, zero value otherwise.

### GetPayloadOk

`func (o *InAppMessageStatsResponse) GetPayloadOk() (*InAppMessageStatsPayload, bool)`

GetPayloadOk returns a tuple with the Payload field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayload

`func (o *InAppMessageStatsResponse) SetPayload(v InAppMessageStatsPayload)`

SetPayload sets Payload field to given value.

### HasPayload

`func (o *InAppMessageStatsResponse) HasPayload() bool`

HasPayload returns a boolean if a field has been set.


[[Back to API list]](https://github.com/OneSignal/onesignal-go-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-go-api)


