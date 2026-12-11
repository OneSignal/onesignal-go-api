# InAppMessageStatsRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PageName** | Pointer to **string** | Present when &#x60;page_name&#x60; is in &#x60;group_by&#x60;. | [optional] 
**ElementName** | Pointer to **string** | Present when &#x60;element_name&#x60; is in &#x60;group_by&#x60;. | [optional] 
**Impressions** | Pointer to **int32** | Impressions of the in-app message, or for a carousel, of the pages the row covers. | [optional] 
**Clicks** | Pointer to **int32** | Clicks on the row&#39;s elements, counted per &#x60;click_type&#x60;. | [optional] 

## Methods

### NewInAppMessageStatsRow

`func NewInAppMessageStatsRow() *InAppMessageStatsRow`

NewInAppMessageStatsRow instantiates a new InAppMessageStatsRow object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInAppMessageStatsRowWithDefaults

`func NewInAppMessageStatsRowWithDefaults() *InAppMessageStatsRow`

NewInAppMessageStatsRowWithDefaults instantiates a new InAppMessageStatsRow object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPageName

`func (o *InAppMessageStatsRow) GetPageName() string`

GetPageName returns the PageName field if non-nil, zero value otherwise.

### GetPageNameOk

`func (o *InAppMessageStatsRow) GetPageNameOk() (*string, bool)`

GetPageNameOk returns a tuple with the PageName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPageName

`func (o *InAppMessageStatsRow) SetPageName(v string)`

SetPageName sets PageName field to given value.

### HasPageName

`func (o *InAppMessageStatsRow) HasPageName() bool`

HasPageName returns a boolean if a field has been set.

### GetElementName

`func (o *InAppMessageStatsRow) GetElementName() string`

GetElementName returns the ElementName field if non-nil, zero value otherwise.

### GetElementNameOk

`func (o *InAppMessageStatsRow) GetElementNameOk() (*string, bool)`

GetElementNameOk returns a tuple with the ElementName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetElementName

`func (o *InAppMessageStatsRow) SetElementName(v string)`

SetElementName sets ElementName field to given value.

### HasElementName

`func (o *InAppMessageStatsRow) HasElementName() bool`

HasElementName returns a boolean if a field has been set.

### GetImpressions

`func (o *InAppMessageStatsRow) GetImpressions() int32`

GetImpressions returns the Impressions field if non-nil, zero value otherwise.

### GetImpressionsOk

`func (o *InAppMessageStatsRow) GetImpressionsOk() (*int32, bool)`

GetImpressionsOk returns a tuple with the Impressions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImpressions

`func (o *InAppMessageStatsRow) SetImpressions(v int32)`

SetImpressions sets Impressions field to given value.

### HasImpressions

`func (o *InAppMessageStatsRow) HasImpressions() bool`

HasImpressions returns a boolean if a field has been set.

### GetClicks

`func (o *InAppMessageStatsRow) GetClicks() int32`

GetClicks returns the Clicks field if non-nil, zero value otherwise.

### GetClicksOk

`func (o *InAppMessageStatsRow) GetClicksOk() (*int32, bool)`

GetClicksOk returns a tuple with the Clicks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClicks

`func (o *InAppMessageStatsRow) SetClicks(v int32)`

SetClicks sets Clicks field to given value.

### HasClicks

`func (o *InAppMessageStatsRow) HasClicks() bool`

HasClicks returns a boolean if a field has been set.


[[Back to API list]](https://github.com/OneSignal/onesignal-go-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-go-api)


