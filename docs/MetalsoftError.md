# MetalsoftError

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**StatusCode** | **float32** | HttpStatus code | 
**ErrorCode** | **string** | A unique error code for identifying the type of error | 
**ErrorArgs** | Pointer to **[]string** | The arguments for constructing the message in case of template. | [optional] 
**Message** | [**MetalsoftErrorMessage**](MetalsoftErrorMessage.md) |  | 
**SuggestedAction** | Pointer to **string** | An optional suggestion to the user to help him with resolving the situation | [optional] 
**TraceId** | **string** | Unique identifier for tracing this request across services, essential for distributed tracing. | 
**Retryable** | Pointer to **bool** | Indicates if the error is transient and retryable | [optional] 
**RetryTimeout** | Pointer to **float32** | Suggested wait time in seconds before retrying, applicable only of retryable&#x3D;&#x3D;&#x3D;true | [optional] 
**Timestamp** | **string** | Time of the event in ISO 8601 format | 

## Methods

### NewMetalsoftError

`func NewMetalsoftError(statusCode float32, errorCode string, message MetalsoftErrorMessage, traceId string, timestamp string, ) *MetalsoftError`

NewMetalsoftError instantiates a new MetalsoftError object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMetalsoftErrorWithDefaults

`func NewMetalsoftErrorWithDefaults() *MetalsoftError`

NewMetalsoftErrorWithDefaults instantiates a new MetalsoftError object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStatusCode

`func (o *MetalsoftError) GetStatusCode() float32`

GetStatusCode returns the StatusCode field if non-nil, zero value otherwise.

### GetStatusCodeOk

`func (o *MetalsoftError) GetStatusCodeOk() (*float32, bool)`

GetStatusCodeOk returns a tuple with the StatusCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusCode

`func (o *MetalsoftError) SetStatusCode(v float32)`

SetStatusCode sets StatusCode field to given value.


### GetErrorCode

`func (o *MetalsoftError) GetErrorCode() string`

GetErrorCode returns the ErrorCode field if non-nil, zero value otherwise.

### GetErrorCodeOk

`func (o *MetalsoftError) GetErrorCodeOk() (*string, bool)`

GetErrorCodeOk returns a tuple with the ErrorCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrorCode

`func (o *MetalsoftError) SetErrorCode(v string)`

SetErrorCode sets ErrorCode field to given value.


### GetErrorArgs

`func (o *MetalsoftError) GetErrorArgs() []string`

GetErrorArgs returns the ErrorArgs field if non-nil, zero value otherwise.

### GetErrorArgsOk

`func (o *MetalsoftError) GetErrorArgsOk() (*[]string, bool)`

GetErrorArgsOk returns a tuple with the ErrorArgs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrorArgs

`func (o *MetalsoftError) SetErrorArgs(v []string)`

SetErrorArgs sets ErrorArgs field to given value.

### HasErrorArgs

`func (o *MetalsoftError) HasErrorArgs() bool`

HasErrorArgs returns a boolean if a field has been set.

### GetMessage

`func (o *MetalsoftError) GetMessage() MetalsoftErrorMessage`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *MetalsoftError) GetMessageOk() (*MetalsoftErrorMessage, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *MetalsoftError) SetMessage(v MetalsoftErrorMessage)`

SetMessage sets Message field to given value.


### GetSuggestedAction

`func (o *MetalsoftError) GetSuggestedAction() string`

GetSuggestedAction returns the SuggestedAction field if non-nil, zero value otherwise.

### GetSuggestedActionOk

`func (o *MetalsoftError) GetSuggestedActionOk() (*string, bool)`

GetSuggestedActionOk returns a tuple with the SuggestedAction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuggestedAction

`func (o *MetalsoftError) SetSuggestedAction(v string)`

SetSuggestedAction sets SuggestedAction field to given value.

### HasSuggestedAction

`func (o *MetalsoftError) HasSuggestedAction() bool`

HasSuggestedAction returns a boolean if a field has been set.

### GetTraceId

`func (o *MetalsoftError) GetTraceId() string`

GetTraceId returns the TraceId field if non-nil, zero value otherwise.

### GetTraceIdOk

`func (o *MetalsoftError) GetTraceIdOk() (*string, bool)`

GetTraceIdOk returns a tuple with the TraceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTraceId

`func (o *MetalsoftError) SetTraceId(v string)`

SetTraceId sets TraceId field to given value.


### GetRetryable

`func (o *MetalsoftError) GetRetryable() bool`

GetRetryable returns the Retryable field if non-nil, zero value otherwise.

### GetRetryableOk

`func (o *MetalsoftError) GetRetryableOk() (*bool, bool)`

GetRetryableOk returns a tuple with the Retryable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetryable

`func (o *MetalsoftError) SetRetryable(v bool)`

SetRetryable sets Retryable field to given value.

### HasRetryable

`func (o *MetalsoftError) HasRetryable() bool`

HasRetryable returns a boolean if a field has been set.

### GetRetryTimeout

`func (o *MetalsoftError) GetRetryTimeout() float32`

GetRetryTimeout returns the RetryTimeout field if non-nil, zero value otherwise.

### GetRetryTimeoutOk

`func (o *MetalsoftError) GetRetryTimeoutOk() (*float32, bool)`

GetRetryTimeoutOk returns a tuple with the RetryTimeout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetryTimeout

`func (o *MetalsoftError) SetRetryTimeout(v float32)`

SetRetryTimeout sets RetryTimeout field to given value.

### HasRetryTimeout

`func (o *MetalsoftError) HasRetryTimeout() bool`

HasRetryTimeout returns a boolean if a field has been set.

### GetTimestamp

`func (o *MetalsoftError) GetTimestamp() string`

GetTimestamp returns the Timestamp field if non-nil, zero value otherwise.

### GetTimestampOk

`func (o *MetalsoftError) GetTimestampOk() (*string, bool)`

GetTimestampOk returns a tuple with the Timestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimestamp

`func (o *MetalsoftError) SetTimestamp(v string)`

SetTimestamp sets Timestamp field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


