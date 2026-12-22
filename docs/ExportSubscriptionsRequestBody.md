# ExportSubscriptionsRequestBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ExtraFields** | Pointer to **[]string** | Additional columns to include in the CSV, added after the default columns. If omitted, the export contains only the default columns. Supported values: external_user_id, onesignal_id, location, country, rooted, ip, web_auth, web_p256, unsubscribed_at, notification_types, timezone_id, external_id, phone_number, test_subscription_name, as_id. | [optional] 
**LastActiveSince** | Pointer to **string** | Export all devices with a last_active timestamp greater than this time.  Unixtime in seconds. | [optional] 
**SegmentName** | Pointer to **string** | The name of a segment to filter the export. Only subscriptions that belong to this segment are included in the CSV. Cannot be sent with segment_id. | [optional] 
**SegmentId** | Pointer to **string** | The ID of a segment to filter the export, as a UUID. Only subscriptions that belong to this segment are included in the CSV. Cannot be sent with segment_name. Omit both fields to export all subscriptions in the app. | [optional] 
**IncludeUnsubscribed** | Pointer to **NullableBool** | Set to true to include unsubscribed subscriptions in the export. Defaults to false when segment_id or segment_name is provided, so segment-filtered exports only return subscribed subscriptions. Defaults to true when no segment is provided. Cannot be sent with a subscription_status filter in subscription_filters. | [optional] 
**SubscriptionFilters** | Pointer to [**[]ExportSubscriptionsFilter**](ExportSubscriptionsFilter.md) | Filters that choose which Subscriptions of the segment&#39;s users are exported. A Subscription is exported only when it matches every filter. Requires segment_id or segment_name, and user-based segmentation enabled for the app. | [optional] 

## Methods

### NewExportSubscriptionsRequestBody

`func NewExportSubscriptionsRequestBody() *ExportSubscriptionsRequestBody`

NewExportSubscriptionsRequestBody instantiates a new ExportSubscriptionsRequestBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewExportSubscriptionsRequestBodyWithDefaults

`func NewExportSubscriptionsRequestBodyWithDefaults() *ExportSubscriptionsRequestBody`

NewExportSubscriptionsRequestBodyWithDefaults instantiates a new ExportSubscriptionsRequestBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetExtraFields

`func (o *ExportSubscriptionsRequestBody) GetExtraFields() []string`

GetExtraFields returns the ExtraFields field if non-nil, zero value otherwise.

### GetExtraFieldsOk

`func (o *ExportSubscriptionsRequestBody) GetExtraFieldsOk() (*[]string, bool)`

GetExtraFieldsOk returns a tuple with the ExtraFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExtraFields

`func (o *ExportSubscriptionsRequestBody) SetExtraFields(v []string)`

SetExtraFields sets ExtraFields field to given value.

### HasExtraFields

`func (o *ExportSubscriptionsRequestBody) HasExtraFields() bool`

HasExtraFields returns a boolean if a field has been set.

### GetLastActiveSince

`func (o *ExportSubscriptionsRequestBody) GetLastActiveSince() string`

GetLastActiveSince returns the LastActiveSince field if non-nil, zero value otherwise.

### GetLastActiveSinceOk

`func (o *ExportSubscriptionsRequestBody) GetLastActiveSinceOk() (*string, bool)`

GetLastActiveSinceOk returns a tuple with the LastActiveSince field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastActiveSince

`func (o *ExportSubscriptionsRequestBody) SetLastActiveSince(v string)`

SetLastActiveSince sets LastActiveSince field to given value.

### HasLastActiveSince

`func (o *ExportSubscriptionsRequestBody) HasLastActiveSince() bool`

HasLastActiveSince returns a boolean if a field has been set.

### GetSegmentName

`func (o *ExportSubscriptionsRequestBody) GetSegmentName() string`

GetSegmentName returns the SegmentName field if non-nil, zero value otherwise.

### GetSegmentNameOk

`func (o *ExportSubscriptionsRequestBody) GetSegmentNameOk() (*string, bool)`

GetSegmentNameOk returns a tuple with the SegmentName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSegmentName

`func (o *ExportSubscriptionsRequestBody) SetSegmentName(v string)`

SetSegmentName sets SegmentName field to given value.

### HasSegmentName

`func (o *ExportSubscriptionsRequestBody) HasSegmentName() bool`

HasSegmentName returns a boolean if a field has been set.

### GetSegmentId

`func (o *ExportSubscriptionsRequestBody) GetSegmentId() string`

GetSegmentId returns the SegmentId field if non-nil, zero value otherwise.

### GetSegmentIdOk

`func (o *ExportSubscriptionsRequestBody) GetSegmentIdOk() (*string, bool)`

GetSegmentIdOk returns a tuple with the SegmentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSegmentId

`func (o *ExportSubscriptionsRequestBody) SetSegmentId(v string)`

SetSegmentId sets SegmentId field to given value.

### HasSegmentId

`func (o *ExportSubscriptionsRequestBody) HasSegmentId() bool`

HasSegmentId returns a boolean if a field has been set.

### GetIncludeUnsubscribed

`func (o *ExportSubscriptionsRequestBody) GetIncludeUnsubscribed() bool`

GetIncludeUnsubscribed returns the IncludeUnsubscribed field if non-nil, zero value otherwise.

### GetIncludeUnsubscribedOk

`func (o *ExportSubscriptionsRequestBody) GetIncludeUnsubscribedOk() (*bool, bool)`

GetIncludeUnsubscribedOk returns a tuple with the IncludeUnsubscribed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludeUnsubscribed

`func (o *ExportSubscriptionsRequestBody) SetIncludeUnsubscribed(v bool)`

SetIncludeUnsubscribed sets IncludeUnsubscribed field to given value.

### HasIncludeUnsubscribed

`func (o *ExportSubscriptionsRequestBody) HasIncludeUnsubscribed() bool`

HasIncludeUnsubscribed returns a boolean if a field has been set.

### SetIncludeUnsubscribedNil

`func (o *ExportSubscriptionsRequestBody) SetIncludeUnsubscribedNil(b bool)`

 SetIncludeUnsubscribedNil sets the value for IncludeUnsubscribed to be an explicit nil

### UnsetIncludeUnsubscribed
`func (o *ExportSubscriptionsRequestBody) UnsetIncludeUnsubscribed()`

UnsetIncludeUnsubscribed ensures that no value is present for IncludeUnsubscribed, not even an explicit nil
### GetSubscriptionFilters

`func (o *ExportSubscriptionsRequestBody) GetSubscriptionFilters() []ExportSubscriptionsFilter`

GetSubscriptionFilters returns the SubscriptionFilters field if non-nil, zero value otherwise.

### GetSubscriptionFiltersOk

`func (o *ExportSubscriptionsRequestBody) GetSubscriptionFiltersOk() (*[]ExportSubscriptionsFilter, bool)`

GetSubscriptionFiltersOk returns a tuple with the SubscriptionFilters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubscriptionFilters

`func (o *ExportSubscriptionsRequestBody) SetSubscriptionFilters(v []ExportSubscriptionsFilter)`

SetSubscriptionFilters sets SubscriptionFilters field to given value.

### HasSubscriptionFilters

`func (o *ExportSubscriptionsRequestBody) HasSubscriptionFilters() bool`

HasSubscriptionFilters returns a boolean if a field has been set.


[[Back to API list]](https://github.com/OneSignal/onesignal-go-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-go-api)


