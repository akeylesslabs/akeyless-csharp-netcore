# akeyless.Model.TargetCreateSplunk
targetCreateSplunk is a command that creates a new splunk target

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Audience** | **string** | Splunk token audience (required when using token authentication for rotation) | [optional] 
**CustomField** | **Dictionary&lt;string, string&gt;** | Additional custom fields to associate with the item, to specify multiple fields repeat the argument: - -custom-field fieldName1&#x3D;value1 -c fieldName2&#x3D;value2 | [optional] 
**DeleteProtection** | **string** | Protection from accidental deletion of this object [true/false] | [optional] 
**Description** | **string** | Description of the object | [optional] 
**Json** | **bool** | Set output format to JSON | [optional] [default to false]
**Key** | **string** | The name of a key that used to encrypt the target secret value (if empty, the account default protectionKey key will be used) | [optional] 
**LockOnRead** | **string** | Lock this secret after each successful value read | [optional] 
**LockTtl** | **string** | Lock TTL in minutes | [optional] 
**MaxVersions** | **string** | Set the maximum number of versions, limited by the account settings defaults. | [optional] 
**Name** | **string** | Target name | 
**Password** | **string** | Splunk Password (used when authenticating with username/password) | [optional] 
**RotateOnUnlock** | **string** | Rotate this secret after it is unlocked | [optional] 
**SplunkToken** | **string** | Splunk Token (used when authenticating with token) | [optional] 
**Token** | **string** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**TokenOwner** | **string** | Splunk Token Owner (required when using token authentication for rotation) | [optional] 
**UidToken** | **string** | The universal identity token, Required only for universal_identity authentication | [optional] 
**Url** | **string** | Splunk server URL | 
**UseTls** | **bool** | Use TLS certificate verification when connecting to the Splunk management API | [optional] [default to true]
**Username** | **string** | Splunk Username (used when authenticating with username/password) | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

