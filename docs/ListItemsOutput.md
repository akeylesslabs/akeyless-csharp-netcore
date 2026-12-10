# akeyless.Model.ListItemsOutput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**HasNext** | **bool** |  | [optional] 
**Items** | [**List&lt;Item&gt;**](Item.md) |  | [optional] 
**KeyDetailsIncluded** | **bool** | KeyDetailsIncluded is set when WithKeyDetails was asked for and served; a server without the option leaves it false. | [optional] 
**KeyDetailsPartial** | **bool** | KeyDetailsPartial is set when the key details of some keys of this page could not be read: those keys are listed without them. | [optional] 
**NextPage** | **string** |  | [optional] 
**ProtectionKeyNamesPartial** | **bool** | ProtectionKeyNamesPartial is set when WithProtectionKeyName was asked for and the protection keys of some secrets of this page could not be read: those secrets are listed without the name. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

