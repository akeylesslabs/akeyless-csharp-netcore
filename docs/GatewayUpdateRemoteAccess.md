# akeyless.Model.GatewayUpdateRemoteAccess
gatewayUpdateRemoteAccess is a command that update remote access config

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AllowAgentForwarding** | **string** | Allow SSH agent forwarding through the bastion, so a session can hop on to further hosts [true/false] | [optional] 
**AllowPortForwarding** | **string** | Allow SSH port forwarding through the bastion [true/false] | [optional] 
**AllowedAccessIds** | **List&lt;string&gt;** | Access ID allowed to open Remote Access sessions. Repeat the flag to list several. When the list is not empty, only the listed access IDs can connect. Pass an empty value to clear the list | [optional] 
**AllowedSshUrl** | **string** | Specify a valid SSH-URL to tunnel to SSH session | [optional] [default to "use-existing"]
**AllowedUrls** | **string** | List of valid URLs to redirect from the Portal back to the remote access server (in a comma-delimited list) | [optional] [default to "use-existing"]
**BlockedAccessIds** | **List&lt;string&gt;** | Access ID refused Remote Access sessions, even when allowed. Repeat the flag to list several. Pass an empty value to clear the list | [optional] 
**CaptureKeystrokes** | **string** | Record every keystroke exactly as entered in SSH session logs, including input typed at hidden prompts such as password prompts [true/false] | [optional] 
**CaptureOutput** | **string** | Include the target&#39;s terminal output in SSH session logs. When set to false, only executed commands are recorded [true/false] | [optional] 
**DefaultSessionTtlMinutes** | **string** | Default session TTL in minutes | [optional] [default to "use-existing"]
**HideSessionRecording** | **string** | Specifies whether to show/hide if the session is currently recorded [true/false] | [optional] 
**Json** | **bool** | Set output format to JSON | [optional] [default to false]
**Kexalgs** | **string** | Decide which algorithm will be used as part of the SSH initial hand-shake process | [optional] [default to "use-existing"]
**KeyboardLayout** | **string** | Enable support for additional keyboard layouts | [optional] [default to "use-existing"]
**LegacySshAlgorithm** | **string** | Signs SSH certificates using legacy ssh-rsa-cert-01@openssh.com signing algorithm [true/false] | [optional] 
**MaskPatterns** | **List&lt;string&gt;** | An additional RE2 regular expression for redacting values from SSH session logs. Repeat the flag to add more patterns, or pass an empty value to remove all custom patterns | [optional] 
**MaskSecrets** | **string** | Redact values that match known secret formats in SSH session logs, replacing them with [masked] [true/false] | [optional] 
**RdpTargetConfiguration** | **string** | Specify the usernameSubClaim that exists inside the IDP JWT, e.g. email | [optional] [default to "use-existing"]
**SshTargetConfiguration** | **string** | Specify the usernameSubClaim that exists inside the IDP JWT, e.g. email | [optional] [default to "use-existing"]
**Token** | **string** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**UidToken** | **string** | The universal identity token, Required only for universal_identity authentication | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

