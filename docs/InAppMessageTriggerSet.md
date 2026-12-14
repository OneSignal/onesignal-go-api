# InAppMessageTriggerSet

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | UUID of the trigger set. Returned in responses. Optional in requests. | [optional] 
**Conditions** | [**[]InAppMessageTriggerCondition**](InAppMessageTriggerCondition.md) | Conditions that must all hold for the set to fire. Maximum 30. | 

## Methods

### NewInAppMessageTriggerSet

`func NewInAppMessageTriggerSet(conditions []InAppMessageTriggerCondition, ) *InAppMessageTriggerSet`

NewInAppMessageTriggerSet instantiates a new InAppMessageTriggerSet object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInAppMessageTriggerSetWithDefaults

`func NewInAppMessageTriggerSetWithDefaults() *InAppMessageTriggerSet`

NewInAppMessageTriggerSetWithDefaults instantiates a new InAppMessageTriggerSet object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *InAppMessageTriggerSet) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *InAppMessageTriggerSet) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *InAppMessageTriggerSet) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *InAppMessageTriggerSet) HasId() bool`

HasId returns a boolean if a field has been set.

### GetConditions

`func (o *InAppMessageTriggerSet) GetConditions() []InAppMessageTriggerCondition`

GetConditions returns the Conditions field if non-nil, zero value otherwise.

### GetConditionsOk

`func (o *InAppMessageTriggerSet) GetConditionsOk() (*[]InAppMessageTriggerCondition, bool)`

GetConditionsOk returns a tuple with the Conditions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConditions

`func (o *InAppMessageTriggerSet) SetConditions(v []InAppMessageTriggerCondition)`

SetConditions sets Conditions field to given value.



[[Back to API list]](https://github.com/OneSignal/onesignal-go-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-go-api)


