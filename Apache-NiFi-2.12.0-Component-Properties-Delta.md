# Apache NiFi 2.12.0 Component Properties Delta

## Summary

| Metric | Count |
|--------|------:|
| Total changes | 30 |
| Renamed properties | 0 |
| Deleted properties | 1 |
| Added properties | 23 |
| Renamed controller service references | 0 |
| Deleted controller service references | 0 |
| Added controller service references | 6 |
| Affected components | 21 |

### Changes by Component Type

| Component Type | Renamed | Deleted | Added | CS Ref Renamed | CS Ref Deleted | CS Ref Added | Total |
|----------------|--------:|--------:|------:|---------------:|---------------:|-------------:|------:|
| Processors | 0 | 0 | 18 | 0 | 0 | 3 | 21 |
| Controller Services | 0 | 1 | 5 | 0 | 0 | 3 | 9 |
| Reporting Tasks | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

## Processors

### ConsumeKafka

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Header Format |  | Header Format |  |
| added |  | Schema Conflict Resolution |  | Schema Conflict Resolution |  |

### CopyS3Object

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Use Path Style Access |  | Use Path Style Access |  |

### DeleteS3Object

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Use Path Style Access |  | Use Path Style Access |  |

### FetchS3Object

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Use Path Style Access |  | Use Path Style Access |  |

### FetchSFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Move Conflict Resolution |  | Move Conflict Resolution |  |

### GetS3ObjectMetadata

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Use Path Style Access |  | Use Path Style Access |  |

### GetS3ObjectTags

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Use Path Style Access |  | Use Path Style Access |  |

### GetSmbFile

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Connection Configuration Strategy |  | Connection Configuration Strategy |  |
| added |  | SMB Client Provider Service |  | SMB Client Provider Service | org.apache.nifi.services.smb.SmbClientProviderService |
| added |  | Port |  | Port |  |

### ListS3

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Use Path Style Access |  | Use Path Style Access |  |

### PublishAMQP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Maximum Input FlowFile Size |  | Maximum Input FlowFile Size |  |

### PutAzureBlobStorage_v12

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Blob Tag Prefix |  | Blob Tag Prefix |  |
| added |  | Remove Tag Prefix |  | Remove Tag Prefix |  |

### PutElasticsearchJson

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Field Path Mode |  | Field Path Mode |  |

### PutFile

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Resource Transfer Source |  | Resource Transfer Source |  |
| added |  | File Resource Service |  | File Resource Service | org.apache.nifi.fileresource.service.api.FileResourceService |

### PutSmbFile

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Connection Configuration Strategy |  | Connection Configuration Strategy |  |
| added |  | SMB Client Provider Service |  | SMB Client Provider Service | org.apache.nifi.services.smb.SmbClientProviderService |

### TagS3Object

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Use Path Style Access |  | Use Path Style Access |  |

## Controller Services

### AvroSchemaRegistry

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Validate Field Names |  | Validate Field Names |  |  |
| added |  | Validation Strategy |  | Validation Strategy |  |

### ConfluentSchemaRegistry

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | OAuth2 Access Token Provider |  | OAuth2 Access Token Provider | org.apache.nifi.oauth2.OAuth2AccessTokenProvider |

### GCPCredentialsControllerService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Target Service Account |  | Target Service Account |  |

### JWTBearerOAuth2AccessTokenProvider

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Assertion Strategy |  | Assertion Strategy |  |
| added |  | External Assertion Provider |  | External Assertion Provider | org.apache.nifi.oauth2.OAuth2AccessTokenProvider |

### JsonRecordSetWriter

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Timestamp Representation |  | Timestamp Representation |  |

### SmbjClientProviderService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Authentication Type |  | Authentication Type |  |
| added |  | Kerberos User Service |  | Kerberos User Service | org.apache.nifi.kerberos.KerberosUserService |

## Reporting Tasks

_No changes detected._