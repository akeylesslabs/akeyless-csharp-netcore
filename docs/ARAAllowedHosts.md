# akeyless.Model.ARAAllowedHosts
The three field groups have different lifetimes, and a client that saves back what it read must get the same stored result: Stored: HostProviderType always, Hosts in explicit mode, TargetIDs in target mode. Nothing else reaches the DB. Request only: Targets, the linked-target names in target mode. TargetIDs sent by a client is ignored and overwritten from the resolved names. Reply only (describe-item): Targets, and in target mode Hosts and TargetHosts expanded from the linked targets.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**HostProviderType** | **string** |  | [optional] 
**Hosts** | **List&lt;string&gt;** |  | [optional] 
**TargetHosts** | [**List&lt;TargetNameWithHosts&gt;**](TargetNameWithHosts.md) |  | [optional] 
**TargetIds** | **List&lt;long&gt;** |  | [optional] 
**Targets** | **List&lt;string&gt;** |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

