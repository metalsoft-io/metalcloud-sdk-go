# Saml

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EntryPoint** | **string** | SAML Identity Provider SSO endpoint URL | 
**Issuer** | **string** | Service provider entity ID / issuer sent in SAML requests | 
**CallbackUrl** | **string** | Assertion Consumer Service (ACS) URL where the IdP posts the SAML response | 
**IdpCert** | **string** | Identity provider X.509 signing certificate in PEM format. Several, one after the other, while the identity provider rolls its signing key over. | 
**IdpIssuer** | Pointer to **string** | Identity provider entity ID. When set, the Issuer of every SAML response and assertion must equal it; when empty, the Issuer is not checked. | [optional] 
**SpCert** | Pointer to **string** | Service provider X.509 certificate in PEM format (auto-generated if not set) | [optional] 
**SpPrivateKey** | Pointer to **string** | Service provider private key in PEM format (auto-generated if not set) | [optional] 
**NameIdFormat** | Pointer to **string** | NameID format requested in the AuthnRequest NameIDPolicy. Empty: the request names no format. MetalSoft does not identify users by NameID. | [optional] [default to "urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress"]
**AuthnContext** | Pointer to **[]string** | AuthnContextClassRef values requested in the AuthnRequest. Empty: no RequestedAuthnContext is sent, for identity providers that answer a requested context they do not use with NoAuthnContext. | [optional] [default to {"urn:oasis:names:tc:SAML:2.0:ac:classes:PasswordProtectedTransport"}]
**AuthnContextComparison** | Pointer to **string** | Comparison the identity provider applies to the requested authentication contexts. | [optional] [default to "exact"]
**AcceptedClockSkewSeconds** | Pointer to **int32** | Seconds by which the identity provider&#39;s clock may differ from ours when an assertion&#39;s NotBefore and NotOnOrAfter are checked. | [optional] [default to 60]
**RequireEncryptedAssertions** | Pointer to **bool** | Refuse any SAML response whose assertion is not encrypted to the service provider certificate. | [optional] [default to false]
**LogoutURL** | **string** | Single Logout Service (SLS) URL | 
**ProfileMapping** | [**SamlProfileMapping**](SamlProfileMapping.md) | Mapping of SAML assertion attributes to user profile fields | 
**GroupsMapping** | [**[]GroupMapping**](GroupMapping.md) | Mapping of SAML group attribute values to application roles | 

## Methods

### NewSaml

`func NewSaml(entryPoint string, issuer string, callbackUrl string, idpCert string, logoutURL string, profileMapping SamlProfileMapping, groupsMapping []GroupMapping, ) *Saml`

NewSaml instantiates a new Saml object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSamlWithDefaults

`func NewSamlWithDefaults() *Saml`

NewSamlWithDefaults instantiates a new Saml object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEntryPoint

`func (o *Saml) GetEntryPoint() string`

GetEntryPoint returns the EntryPoint field if non-nil, zero value otherwise.

### GetEntryPointOk

`func (o *Saml) GetEntryPointOk() (*string, bool)`

GetEntryPointOk returns a tuple with the EntryPoint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntryPoint

`func (o *Saml) SetEntryPoint(v string)`

SetEntryPoint sets EntryPoint field to given value.


### GetIssuer

`func (o *Saml) GetIssuer() string`

GetIssuer returns the Issuer field if non-nil, zero value otherwise.

### GetIssuerOk

`func (o *Saml) GetIssuerOk() (*string, bool)`

GetIssuerOk returns a tuple with the Issuer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssuer

`func (o *Saml) SetIssuer(v string)`

SetIssuer sets Issuer field to given value.


### GetCallbackUrl

`func (o *Saml) GetCallbackUrl() string`

GetCallbackUrl returns the CallbackUrl field if non-nil, zero value otherwise.

### GetCallbackUrlOk

`func (o *Saml) GetCallbackUrlOk() (*string, bool)`

GetCallbackUrlOk returns a tuple with the CallbackUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCallbackUrl

`func (o *Saml) SetCallbackUrl(v string)`

SetCallbackUrl sets CallbackUrl field to given value.


### GetIdpCert

`func (o *Saml) GetIdpCert() string`

GetIdpCert returns the IdpCert field if non-nil, zero value otherwise.

### GetIdpCertOk

`func (o *Saml) GetIdpCertOk() (*string, bool)`

GetIdpCertOk returns a tuple with the IdpCert field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdpCert

`func (o *Saml) SetIdpCert(v string)`

SetIdpCert sets IdpCert field to given value.


### GetIdpIssuer

`func (o *Saml) GetIdpIssuer() string`

GetIdpIssuer returns the IdpIssuer field if non-nil, zero value otherwise.

### GetIdpIssuerOk

`func (o *Saml) GetIdpIssuerOk() (*string, bool)`

GetIdpIssuerOk returns a tuple with the IdpIssuer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdpIssuer

`func (o *Saml) SetIdpIssuer(v string)`

SetIdpIssuer sets IdpIssuer field to given value.

### HasIdpIssuer

`func (o *Saml) HasIdpIssuer() bool`

HasIdpIssuer returns a boolean if a field has been set.

### GetSpCert

`func (o *Saml) GetSpCert() string`

GetSpCert returns the SpCert field if non-nil, zero value otherwise.

### GetSpCertOk

`func (o *Saml) GetSpCertOk() (*string, bool)`

GetSpCertOk returns a tuple with the SpCert field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpCert

`func (o *Saml) SetSpCert(v string)`

SetSpCert sets SpCert field to given value.

### HasSpCert

`func (o *Saml) HasSpCert() bool`

HasSpCert returns a boolean if a field has been set.

### GetSpPrivateKey

`func (o *Saml) GetSpPrivateKey() string`

GetSpPrivateKey returns the SpPrivateKey field if non-nil, zero value otherwise.

### GetSpPrivateKeyOk

`func (o *Saml) GetSpPrivateKeyOk() (*string, bool)`

GetSpPrivateKeyOk returns a tuple with the SpPrivateKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpPrivateKey

`func (o *Saml) SetSpPrivateKey(v string)`

SetSpPrivateKey sets SpPrivateKey field to given value.

### HasSpPrivateKey

`func (o *Saml) HasSpPrivateKey() bool`

HasSpPrivateKey returns a boolean if a field has been set.

### GetNameIdFormat

`func (o *Saml) GetNameIdFormat() string`

GetNameIdFormat returns the NameIdFormat field if non-nil, zero value otherwise.

### GetNameIdFormatOk

`func (o *Saml) GetNameIdFormatOk() (*string, bool)`

GetNameIdFormatOk returns a tuple with the NameIdFormat field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNameIdFormat

`func (o *Saml) SetNameIdFormat(v string)`

SetNameIdFormat sets NameIdFormat field to given value.

### HasNameIdFormat

`func (o *Saml) HasNameIdFormat() bool`

HasNameIdFormat returns a boolean if a field has been set.

### GetAuthnContext

`func (o *Saml) GetAuthnContext() []string`

GetAuthnContext returns the AuthnContext field if non-nil, zero value otherwise.

### GetAuthnContextOk

`func (o *Saml) GetAuthnContextOk() (*[]string, bool)`

GetAuthnContextOk returns a tuple with the AuthnContext field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthnContext

`func (o *Saml) SetAuthnContext(v []string)`

SetAuthnContext sets AuthnContext field to given value.

### HasAuthnContext

`func (o *Saml) HasAuthnContext() bool`

HasAuthnContext returns a boolean if a field has been set.

### GetAuthnContextComparison

`func (o *Saml) GetAuthnContextComparison() string`

GetAuthnContextComparison returns the AuthnContextComparison field if non-nil, zero value otherwise.

### GetAuthnContextComparisonOk

`func (o *Saml) GetAuthnContextComparisonOk() (*string, bool)`

GetAuthnContextComparisonOk returns a tuple with the AuthnContextComparison field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthnContextComparison

`func (o *Saml) SetAuthnContextComparison(v string)`

SetAuthnContextComparison sets AuthnContextComparison field to given value.

### HasAuthnContextComparison

`func (o *Saml) HasAuthnContextComparison() bool`

HasAuthnContextComparison returns a boolean if a field has been set.

### GetAcceptedClockSkewSeconds

`func (o *Saml) GetAcceptedClockSkewSeconds() int32`

GetAcceptedClockSkewSeconds returns the AcceptedClockSkewSeconds field if non-nil, zero value otherwise.

### GetAcceptedClockSkewSecondsOk

`func (o *Saml) GetAcceptedClockSkewSecondsOk() (*int32, bool)`

GetAcceptedClockSkewSecondsOk returns a tuple with the AcceptedClockSkewSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcceptedClockSkewSeconds

`func (o *Saml) SetAcceptedClockSkewSeconds(v int32)`

SetAcceptedClockSkewSeconds sets AcceptedClockSkewSeconds field to given value.

### HasAcceptedClockSkewSeconds

`func (o *Saml) HasAcceptedClockSkewSeconds() bool`

HasAcceptedClockSkewSeconds returns a boolean if a field has been set.

### GetRequireEncryptedAssertions

`func (o *Saml) GetRequireEncryptedAssertions() bool`

GetRequireEncryptedAssertions returns the RequireEncryptedAssertions field if non-nil, zero value otherwise.

### GetRequireEncryptedAssertionsOk

`func (o *Saml) GetRequireEncryptedAssertionsOk() (*bool, bool)`

GetRequireEncryptedAssertionsOk returns a tuple with the RequireEncryptedAssertions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequireEncryptedAssertions

`func (o *Saml) SetRequireEncryptedAssertions(v bool)`

SetRequireEncryptedAssertions sets RequireEncryptedAssertions field to given value.

### HasRequireEncryptedAssertions

`func (o *Saml) HasRequireEncryptedAssertions() bool`

HasRequireEncryptedAssertions returns a boolean if a field has been set.

### GetLogoutURL

`func (o *Saml) GetLogoutURL() string`

GetLogoutURL returns the LogoutURL field if non-nil, zero value otherwise.

### GetLogoutURLOk

`func (o *Saml) GetLogoutURLOk() (*string, bool)`

GetLogoutURLOk returns a tuple with the LogoutURL field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogoutURL

`func (o *Saml) SetLogoutURL(v string)`

SetLogoutURL sets LogoutURL field to given value.


### GetProfileMapping

`func (o *Saml) GetProfileMapping() SamlProfileMapping`

GetProfileMapping returns the ProfileMapping field if non-nil, zero value otherwise.

### GetProfileMappingOk

`func (o *Saml) GetProfileMappingOk() (*SamlProfileMapping, bool)`

GetProfileMappingOk returns a tuple with the ProfileMapping field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileMapping

`func (o *Saml) SetProfileMapping(v SamlProfileMapping)`

SetProfileMapping sets ProfileMapping field to given value.


### GetGroupsMapping

`func (o *Saml) GetGroupsMapping() []GroupMapping`

GetGroupsMapping returns the GroupsMapping field if non-nil, zero value otherwise.

### GetGroupsMappingOk

`func (o *Saml) GetGroupsMappingOk() (*[]GroupMapping, bool)`

GetGroupsMappingOk returns a tuple with the GroupsMapping field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupsMapping

`func (o *Saml) SetGroupsMapping(v []GroupMapping)`

SetGroupsMapping sets GroupsMapping field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


