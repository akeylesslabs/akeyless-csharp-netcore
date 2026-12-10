# akeyless.Model.SshBastionConf

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AllowAgentForwarding** | **bool** | Allow SSH agent forwarding through the bastion, so a session can hop on to further hosts (default false) | [optional] 
**AllowPortForwarding** | **bool** | Allow SSH port forwarding through the bastion (default false) | [optional] 
**CaptureKeystrokes** | **bool** | Record every keystroke exactly as entered in SSH session logs, including input typed at hidden prompts such as password prompts (default false) | [optional] 
**CaptureOutput** | **bool** | Include the target&#39;s terminal output in SSH session logs. When set to false, only executed commands are recorded (default true) | [optional] 
**HideSessionRecording** | **bool** |  | [optional] 
**Kexalgs** | **string** |  | [optional] 
**LogForwarding** | [**LogForwardingConfigPart**](LogForwardingConfigPart.md) |  | [optional] 
**MaskPatterns** | **List&lt;string&gt;** | Additional RE2 regular expressions for redacting values from SSH session logs | [optional] 
**MaskSecrets** | **bool** | Redact values that match known secret formats in SSH session logs, replacing them with [masked] (default true) | [optional] 
**RecordingLocked** | **List&lt;string&gt;** | Recording settings fixed by a bastion&#39;s deployment configuration, shown read only. Ignored on update | [optional] 
**SessionTermination** | [**SshBastionSessionTermination**](SshBastionSessionTermination.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

