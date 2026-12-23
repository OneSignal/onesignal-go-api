# ExportSubscriptionsFilter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Field** | **string** | The Subscription property to filter on. device_type selects one platform, such as iOS push or email. channel selects one messaging channel: push, email, or SMS. subscription_status selects only subscribed or only unsubscribed Subscriptions. last_active selects Subscriptions last active before or after a timestamp. | 
**Relation** | **string** | The comparison operator. Use &#x3D; for every field except last_active, which takes lt (before) or gt (after). | 
**Value** | **string** | The value to compare against. A subscription type such as iOSPush for device_type. push, email, or sms for channel. subscribed or unsubscribed for subscription_status. A Unix timestamp in seconds for last_active, sent as a string such as 1794614400, not as an integer. | 

## Methods

### NewExportSubscriptionsFilter

`func NewExportSubscriptionsFilter(field string, relation string, value string, ) *ExportSubscriptionsFilter`

NewExportSubscriptionsFilter instantiates a new ExportSubscriptionsFilter object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewExportSubscriptionsFilterWithDefaults

`func NewExportSubscriptionsFilterWithDefaults() *ExportSubscriptionsFilter`

NewExportSubscriptionsFilterWithDefaults instantiates a new ExportSubscriptionsFilter object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetField

`func (o *ExportSubscriptionsFilter) GetField() string`

GetField returns the Field field if non-nil, zero value otherwise.

### GetFieldOk

`func (o *ExportSubscriptionsFilter) GetFieldOk() (*string, bool)`

GetFieldOk returns a tuple with the Field field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetField

`func (o *ExportSubscriptionsFilter) SetField(v string)`

SetField sets Field field to given value.


### GetRelation

`func (o *ExportSubscriptionsFilter) GetRelation() string`

GetRelation returns the Relation field if non-nil, zero value otherwise.

### GetRelationOk

`func (o *ExportSubscriptionsFilter) GetRelationOk() (*string, bool)`

GetRelationOk returns a tuple with the Relation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRelation

`func (o *ExportSubscriptionsFilter) SetRelation(v string)`

SetRelation sets Relation field to given value.


### GetValue

`func (o *ExportSubscriptionsFilter) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *ExportSubscriptionsFilter) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *ExportSubscriptionsFilter) SetValue(v string)`

SetValue sets Value field to given value.



[[Back to API list]](https://github.com/OneSignal/onesignal-go-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-go-api)


