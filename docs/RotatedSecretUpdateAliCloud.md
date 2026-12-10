# akeyless.Model.RotatedSecretUpdateAliCloud

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccessKey** | **string** | AliCloud RAM user AccessKey secret to rotate (relevant only for rotator-type&#x3D;access-key) | [optional] 
**AccessKeyId** | **string** | AliCloud RAM user AccessKey ID to rotate (relevant only for rotator-type&#x3D;access-key). On create with authentication-credentials&#x3D;use-target-creds it may be empty, then Akeyless creates the AccessKey on the RAM user of the target and manages it | [optional] 
**AddTag** | **List&lt;string&gt;** | List of the new tags that will be attached to this item | [optional] 
**AraEnabled** | **bool** | Deprecated, use update-item. Enable or disable Agentic Runtime Authority rule enforcement for this item. | [optional] 
**AuthenticationCredentials** | **string** | The credentials to connect with use-user-creds/use-target-creds | [optional] [default to "use-user-creds"]
**AutoRotate** | **string** |  | [optional] 
**CustomField** | **Dictionary&lt;string, string&gt;** | Additional custom fields to associate with the item, to specify multiple fields repeat the argument: - -custom-field fieldName1&#x3D;value1 -c fieldName2&#x3D;value2 | [optional] 
**DeleteProtection** | **string** | Protection from accidental deletion of this object [true/false] | [optional] 
**Description** | **string** | Description of the object | [optional] [default to "default_metadata"]
**EnableAgenticRuntimeAuthority** | **bool** | Deprecated, use update-item. Turns Agentic Runtime Authority on or off for this item. | [optional] 
**EnableAiQuorum** | **bool** | Deprecated, use update-item. Turns on AI Quorum checks for this item. | [optional] 
**GraceRotation** | **string** | Enable graceful rotation (keep both versions temporarily). When enabled, a new secret version is created while the previous version is kept for the grace period, so both versions exist for a limited time. [true/false] | [optional] 
**GraceRotationHour** | **int** | The Hour of the grace rotation in UTC | [optional] 
**GraceRotationInterval** | **string** | The number of days to wait before deleting the old key (must be bigger than rotation-interval) | [optional] 
**GraceRotationTiming** | **string** | When to create the new version relative to the rotation date [after/before] | [optional] 
**InputRule** | **List&lt;string&gt;** | Deprecated, use update-item. Agentic input rule in name&#x3D;...,rule&#x3D;... format (e.g. name&#x3D;rule1,rule&#x3D;Sanitize input) | [optional] 
**ItemCustomFields** | **Dictionary&lt;string, string&gt;** | Additional custom fields to associate with the item | [optional] 
**Json** | **bool** | Set output format to JSON | [optional] [default to false]
**KeepPrevVersion** | **string** | Whether to keep previous version [true/false]. If not set, use default according to account settings | [optional] 
**Key** | **string** |  | [optional] 
**LockOnRead** | **string** | Lock this secret after each successful value read | [optional] 
**LockTtl** | **string** | Lock TTL in minutes | [optional] 
**MaxVersions** | **string** | Set the maximum number of versions, limited by the account settings defaults. | [optional] 
**Name** | **string** | Rotated secret name | 
**NewName** | **string** | New item name | [optional] 
**OutputRule** | **List&lt;string&gt;** | Deprecated, use update-item. Agentic output rule in name&#x3D;...,rule&#x3D;... format (e.g. name&#x3D;rule1,rule&#x3D;Mask secrets) | [optional] 
**PasswordLength** | **string** | The length of the password to be generated | [optional] 
**RmTag** | **List&lt;string&gt;** | List of the existent tags that will be removed from this item | [optional] 
**RotateOnUnlock** | **string** | Rotate this secret after it is unlocked | [optional] 
**RotationEventIn** | **List&lt;string&gt;** | How many days before the rotation of the item would you like to be notified | [optional] 
**RotationHour** | **int** |  | [optional] 
**RotationInterval** | **string** |  | [optional] 
**SkipDryRun** | **bool** | If set, dry-run will be skipped [true/false] | [optional] 
**Token** | **string** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**UidToken** | **string** | The universal identity token, Required only for universal_identity authentication | [optional] 
**UseCapitalLetters** | **string** | Specifies whether the generated temporary password must contain at least one uppercase character from the ISO basic Latin alphabet (A to Z). [true/false] | [optional] 
**UseLowerLetters** | **string** | Specifies whether the generated temporary password must contain at least one lowercase character from the ISO basic Latin alphabet (a to z). [true/false] | [optional] 
**UseNumbers** | **string** | Specifies whether the generated temporary password must contain at least one numeric character (0 to 9). [true/false] | [optional] 
**UseSpecialCharacters** | **string** |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

