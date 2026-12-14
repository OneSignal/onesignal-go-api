# InAppMessageTriggerCondition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | UUID of the condition. Returned in responses. Optional in requests. | [optional] 
**Kind** | **string** | &#x60;custom&#x60; compares a trigger your app sets through the SDK. &#x60;session_time&#x60; is seconds since the current session started. &#x60;min_time_since&#x60; is seconds since the last in-app message was shown. | 
**Property** | Pointer to **string** | The trigger key your app sets through the SDK. Required for &#x60;custom&#x60;. Omit for the time kinds. | [optional] 
**Operator** | **string** | How the trigger value is compared with &#x60;value&#x60;. | 
**Value** | Pointer to **interface{}** | A string for &#x60;custom&#x60;. An integer from &#x60;1&#x60; to &#x60;2147483647&#x60; for &#x60;session_time&#x60; and &#x60;min_time_since&#x60;. Not required for &#x60;custom&#x60; with &#x60;exists&#x60; or &#x60;not_exists&#x60;. | [optional] 

## Methods

### NewInAppMessageTriggerCondition

`func NewInAppMessageTriggerCondition(kind string, operator string, ) *InAppMessageTriggerCondition`

NewInAppMessageTriggerCondition instantiates a new InAppMessageTriggerCondition object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInAppMessageTriggerConditionWithDefaults

`func NewInAppMessageTriggerConditionWithDefaults() *InAppMessageTriggerCondition`

NewInAppMessageTriggerConditionWithDefaults instantiates a new InAppMessageTriggerCondition object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *InAppMessageTriggerCondition) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *InAppMessageTriggerCondition) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *InAppMessageTriggerCondition) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *InAppMessageTriggerCondition) HasId() bool`

HasId returns a boolean if a field has been set.

### GetKind

`func (o *InAppMessageTriggerCondition) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *InAppMessageTriggerCondition) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *InAppMessageTriggerCondition) SetKind(v string)`

SetKind sets Kind field to given value.


### GetProperty

`func (o *InAppMessageTriggerCondition) GetProperty() string`

GetProperty returns the Property field if non-nil, zero value otherwise.

### GetPropertyOk

`func (o *InAppMessageTriggerCondition) GetPropertyOk() (*string, bool)`

GetPropertyOk returns a tuple with the Property field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProperty

`func (o *InAppMessageTriggerCondition) SetProperty(v string)`

SetProperty sets Property field to given value.

### HasProperty

`func (o *InAppMessageTriggerCondition) HasProperty() bool`

HasProperty returns a boolean if a field has been set.

### GetOperator

`func (o *InAppMessageTriggerCondition) GetOperator() string`

GetOperator returns the Operator field if non-nil, zero value otherwise.

### GetOperatorOk

`func (o *InAppMessageTriggerCondition) GetOperatorOk() (*string, bool)`

GetOperatorOk returns a tuple with the Operator field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperator

`func (o *InAppMessageTriggerCondition) SetOperator(v string)`

SetOperator sets Operator field to given value.


### GetValue

`func (o *InAppMessageTriggerCondition) GetValue() interface{}`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *InAppMessageTriggerCondition) GetValueOk() (*interface{}, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *InAppMessageTriggerCondition) SetValue(v interface{})`

SetValue sets Value field to given value.

### HasValue

`func (o *InAppMessageTriggerCondition) HasValue() bool`

HasValue returns a boolean if a field has been set.

### SetValueNil

`func (o *InAppMessageTriggerCondition) SetValueNil(b bool)`

 SetValueNil sets the value for Value to be an explicit nil

### UnsetValue
`func (o *InAppMessageTriggerCondition) UnsetValue()`

UnsetValue ensures that no value is present for Value, not even an explicit nil

[[Back to API list]](https://github.com/OneSignal/onesignal-go-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-go-api)


