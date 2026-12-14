# InAppMessageListPayload

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | Pointer to [**[]InAppMessageListItem**](InAppMessageListItem.md) | Summary objects, newest first. | [optional] 
**Limit** | Pointer to **int32** | Page size applied to this response. | [optional] 
**Offset** | Pointer to **int32** | Number of in-app messages skipped. | [optional] 
**TotalCount** | Pointer to **int32** | Total in-app messages in the app that this API can return. | [optional] 

## Methods

### NewInAppMessageListPayload

`func NewInAppMessageListPayload() *InAppMessageListPayload`

NewInAppMessageListPayload instantiates a new InAppMessageListPayload object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInAppMessageListPayloadWithDefaults

`func NewInAppMessageListPayloadWithDefaults() *InAppMessageListPayload`

NewInAppMessageListPayloadWithDefaults instantiates a new InAppMessageListPayload object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *InAppMessageListPayload) GetItems() []InAppMessageListItem`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *InAppMessageListPayload) GetItemsOk() (*[]InAppMessageListItem, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *InAppMessageListPayload) SetItems(v []InAppMessageListItem)`

SetItems sets Items field to given value.

### HasItems

`func (o *InAppMessageListPayload) HasItems() bool`

HasItems returns a boolean if a field has been set.

### GetLimit

`func (o *InAppMessageListPayload) GetLimit() int32`

GetLimit returns the Limit field if non-nil, zero value otherwise.

### GetLimitOk

`func (o *InAppMessageListPayload) GetLimitOk() (*int32, bool)`

GetLimitOk returns a tuple with the Limit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLimit

`func (o *InAppMessageListPayload) SetLimit(v int32)`

SetLimit sets Limit field to given value.

### HasLimit

`func (o *InAppMessageListPayload) HasLimit() bool`

HasLimit returns a boolean if a field has been set.

### GetOffset

`func (o *InAppMessageListPayload) GetOffset() int32`

GetOffset returns the Offset field if non-nil, zero value otherwise.

### GetOffsetOk

`func (o *InAppMessageListPayload) GetOffsetOk() (*int32, bool)`

GetOffsetOk returns a tuple with the Offset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOffset

`func (o *InAppMessageListPayload) SetOffset(v int32)`

SetOffset sets Offset field to given value.

### HasOffset

`func (o *InAppMessageListPayload) HasOffset() bool`

HasOffset returns a boolean if a field has been set.

### GetTotalCount

`func (o *InAppMessageListPayload) GetTotalCount() int32`

GetTotalCount returns the TotalCount field if non-nil, zero value otherwise.

### GetTotalCountOk

`func (o *InAppMessageListPayload) GetTotalCountOk() (*int32, bool)`

GetTotalCountOk returns a tuple with the TotalCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalCount

`func (o *InAppMessageListPayload) SetTotalCount(v int32)`

SetTotalCount sets TotalCount field to given value.

### HasTotalCount

`func (o *InAppMessageListPayload) HasTotalCount() bool`

HasTotalCount returns a boolean if a field has been set.


[[Back to API list]](https://github.com/OneSignal/onesignal-go-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-go-api)


