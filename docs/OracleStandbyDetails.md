# akeyless.Model.OracleStandbyDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FailoverTimeout** | **long** | Connection timeout in seconds (1-60) applied to each host attempt, defaults to 3 when empty | [optional] 
**Host** | **string** | Standby DB hostname, required in Primary + Standby mode | [optional] 
**Port** | **string** | Standby DB port, defaults to the primary port when empty | [optional] 
**ServiceName** | **string** | Standby service name, defaults to the primary service name when empty | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

