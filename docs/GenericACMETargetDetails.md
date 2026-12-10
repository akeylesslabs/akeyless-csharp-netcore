# akeyless.Model.GenericACMETargetDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountKeyPem** | **string** | ACME Account Private Key (PEM-encoded) Generated and stored by the gateway on first certificate issuance Stored encrypted, required for certificate operations and revocation | [optional] 
**AccountUrl** | **string** | ACME Account URL (returned after registration with the ACME server) Used to retrieve existing account instead of re-registering | [optional] 
**AcmeUrl** | **string** | ACME directory URL (https only) Required, cannot be updated | [optional] 
**CaCertificate** | **string** | PEM CA certificate(s) used to verify the ACME server. When set, it replaces the system trust store Optional | [optional] 
**ChallengeType** | **string** | ACMEChallengeType defines ACME challenge type for Let&#39;s Encrypt | [optional] 
**DnsPropagationWait** | **long** | A Duration represents the elapsed time between two instants as an int64 nanosecond count. The representation limits the largest representable duration to approximately 290 years. | [optional] 
**DnsResolvers** | **List&lt;string&gt;** | Custom recursive DNS resolvers (ip:port) for propagation checks. | [optional] 
**DnsSkipPrecheck** | **bool** | Skip authoritative nameserver propagation pre-check. | [optional] 
**DnsTargetName** | **string** | Name of DNS target (transient field - not stored in DB) Used by CLI to pass DNS target name to SDK for creating target_object_assoc Retrieved from target_object_assoc when reading target Required when ChallengeType is \&quot;dns\&quot; | [optional] 
**DnsTargetType** | **string** |  | [optional] 
**DnsTimeout** | **long** | A Duration represents the elapsed time between two instants as an int64 nanosecond count. The representation limits the largest representable duration to approximately 290 years. | [optional] 
**DnsZone** | **string** | Cloudflare zone identifier Required when DNSTargetType is Cloudflare | [optional] 
**EabHmacKey** | **string** | External Account Binding HMAC key (base64url) Required with challenge none until the ACME account is registered on first issuance Cleared once the gateway stores the ACME account | [optional] 
**EabKeyId** | **string** | External Account Binding key identifier Required with challenge none until the ACME account is registered on first issuance Cleared once the gateway stores the ACME account | [optional] 
**Email** | **string** | Email address for ACME account registration Required | [optional] 
**ExpectedAccount** | **string** | Request-only, never stored: the account fingerprint that these details were read with, set by a client that saves them whole from an earlier copy (the Console, through the Gateway). The SDK sends it to UAM as the ACMETargetExpectedAccountAttr attribute and removes it before the details are encrypted. Nil when the client did not read the details first; empty means no account was stored. | [optional] 
**GcpProject** | **string** | GCP Cloud DNS: Project ID Optional - can be derived from service account | [optional] 
**HostedZone** | **string** | AWS Route53: Hosted zone ID Required when DNSTargetType is AWS | [optional] 
**ResourceGroup** | **string** | Azure DNS: Resource group name Required when DNSTargetType is Azure | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

