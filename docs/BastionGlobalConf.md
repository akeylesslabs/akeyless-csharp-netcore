# akeyless.Model.BastionGlobalConf

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AllowedAccessIds** | **List&lt;string&gt;** | Access IDs allowed to open a Remote Access session. An empty list allows every caller that passes RBAC | [optional] 
**AllowedBastionUrls** | **List&lt;string&gt;** |  | [optional] 
**AllowedSshUrl** | **string** |  | [optional] 
**BlockedAccessIds** | **List&lt;string&gt;** | Access IDs refused a Remote Access session, even when allowed | [optional] 
**DefaultSessionTtlMinutes** | **long** |  | [optional] 
**LegacySigningAlg** | **bool** |  | [optional] 
**RdpUsernameSubClaim** | **string** |  | [optional] 
**SshUsernameSubClaim** | **string** |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

