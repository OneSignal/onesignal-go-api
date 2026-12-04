# JourneyEarlyExitRulesOnSegment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IncludedSegmentIds** | Pointer to **[]string** | The user exits the Journey when they belong to any included segment and no excluded segments. | [optional] 
**ExcludedSegmentIds** | Pointer to **[]string** | If the user belongs to any excluded segment, this rule does not trigger an exit. The response omits this field when the list is empty. | [optional] 

## Methods

### NewJourneyEarlyExitRulesOnSegment

`func NewJourneyEarlyExitRulesOnSegment() *JourneyEarlyExitRulesOnSegment`

NewJourneyEarlyExitRulesOnSegment instantiates a new JourneyEarlyExitRulesOnSegment object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewJourneyEarlyExitRulesOnSegmentWithDefaults

`func NewJourneyEarlyExitRulesOnSegmentWithDefaults() *JourneyEarlyExitRulesOnSegment`

NewJourneyEarlyExitRulesOnSegmentWithDefaults instantiates a new JourneyEarlyExitRulesOnSegment object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIncludedSegmentIds

`func (o *JourneyEarlyExitRulesOnSegment) GetIncludedSegmentIds() []string`

GetIncludedSegmentIds returns the IncludedSegmentIds field if non-nil, zero value otherwise.

### GetIncludedSegmentIdsOk

`func (o *JourneyEarlyExitRulesOnSegment) GetIncludedSegmentIdsOk() (*[]string, bool)`

GetIncludedSegmentIdsOk returns a tuple with the IncludedSegmentIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludedSegmentIds

`func (o *JourneyEarlyExitRulesOnSegment) SetIncludedSegmentIds(v []string)`

SetIncludedSegmentIds sets IncludedSegmentIds field to given value.

### HasIncludedSegmentIds

`func (o *JourneyEarlyExitRulesOnSegment) HasIncludedSegmentIds() bool`

HasIncludedSegmentIds returns a boolean if a field has been set.

### GetExcludedSegmentIds

`func (o *JourneyEarlyExitRulesOnSegment) GetExcludedSegmentIds() []string`

GetExcludedSegmentIds returns the ExcludedSegmentIds field if non-nil, zero value otherwise.

### GetExcludedSegmentIdsOk

`func (o *JourneyEarlyExitRulesOnSegment) GetExcludedSegmentIdsOk() (*[]string, bool)`

GetExcludedSegmentIdsOk returns a tuple with the ExcludedSegmentIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludedSegmentIds

`func (o *JourneyEarlyExitRulesOnSegment) SetExcludedSegmentIds(v []string)`

SetExcludedSegmentIds sets ExcludedSegmentIds field to given value.

### HasExcludedSegmentIds

`func (o *JourneyEarlyExitRulesOnSegment) HasExcludedSegmentIds() bool`

HasExcludedSegmentIds returns a boolean if a field has been set.


[[Back to API list]](https://github.com/OneSignal/onesignal-go-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-go-api)


