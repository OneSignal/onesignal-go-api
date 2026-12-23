# Button

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Text** | Pointer to **string** |  | [optional] 
**Icon** | Pointer to **string** |  | [optional] 
**IconType** | Pointer to **string** | iOS 15+ only. Whether icon names a template image bundled in your app (custom) or an SF Symbol (system). Use custom or system. Defaults to custom when icon is set. | [optional] 

## Methods

### NewButton

`func NewButton(id string, ) *Button`

NewButton instantiates a new Button object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewButtonWithDefaults

`func NewButtonWithDefaults() *Button`

NewButtonWithDefaults instantiates a new Button object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *Button) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *Button) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *Button) SetId(v string)`

SetId sets Id field to given value.


### GetText

`func (o *Button) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *Button) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *Button) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *Button) HasText() bool`

HasText returns a boolean if a field has been set.

### GetIcon

`func (o *Button) GetIcon() string`

GetIcon returns the Icon field if non-nil, zero value otherwise.

### GetIconOk

`func (o *Button) GetIconOk() (*string, bool)`

GetIconOk returns a tuple with the Icon field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIcon

`func (o *Button) SetIcon(v string)`

SetIcon sets Icon field to given value.

### HasIcon

`func (o *Button) HasIcon() bool`

HasIcon returns a boolean if a field has been set.

### GetIconType

`func (o *Button) GetIconType() string`

GetIconType returns the IconType field if non-nil, zero value otherwise.

### GetIconTypeOk

`func (o *Button) GetIconTypeOk() (*string, bool)`

GetIconTypeOk returns a tuple with the IconType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIconType

`func (o *Button) SetIconType(v string)`

SetIconType sets IconType field to given value.

### HasIconType

`func (o *Button) HasIconType() bool`

HasIconType returns a boolean if a field has been set.


[[Back to API list]](https://github.com/OneSignal/onesignal-go-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-go-api)


