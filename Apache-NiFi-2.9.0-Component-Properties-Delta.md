# Apache NiFi 2.9.0 Component Properties Delta

## Summary

| Metric | Count |
|--------|------:|
| Total changes | 44 |
| Renamed properties | 6 |
| Deleted properties | 2 |
| Added properties | 29 |
| Renamed controller service references | 0 |
| Deleted controller service references | 0 |
| Added controller service references | 7 |
| Affected components | 26 |

### Changes by Component Type

| Component Type | Renamed | Deleted | Added | CS Ref Renamed | CS Ref Deleted | CS Ref Added | Total |
|----------------|--------:|--------:|------:|---------------:|---------------:|-------------:|------:|
| Processors | 6 | 2 | 21 | 0 | 0 | 4 | 33 |
| Controller Services | 0 | 0 | 8 | 0 | 0 | 3 | 11 |
| Reporting Tasks | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

## Processors

### ConsumeAzureEventHub

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Event Hubs Identity Federation Token Provider |  | Event Hubs Identity Federation Token Provider | org.apache.nifi.services.azure.AzureIdentityFederationTokenProvider |
| added |  | Storage Identity Federation Token Provider |  | Storage Identity Federation Token Provider | org.apache.nifi.services.azure.AzureIdentityFederationTokenProvider |

### ConsumeKafka

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Header Name Prefix |  | Header Name Prefix |  |

### ConsumeKinesis

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Max Bytes to Buffer | Max Batch Size | Max Bytes to Buffer | Max Batch Size |  |
| deleted | Checkpoint Interval |  | Checkpoint Interval |  |  |
| deleted | Metrics Publishing |  | Metrics Publishing |  |  |
| added |  | Message Demarcator |  | Message Demarcator |  |
| added |  | Max Records Per Request |  | Max Records Per Request |  |
| added |  | Max Batch Duration |  | Max Batch Duration |  |
| added |  | Endpoint Override URL |  | Endpoint Override URL |  |

### DeleteSFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Removal Strategy |  | Removal Strategy |  |

### ExecuteSQL

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Max Rows Per Flow File | Max Rows Per FlowFile | Max Rows Per Flow File | Max Rows Per FlowFile |  |

### ExecuteSQLRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Max Rows Per Flow File | Max Rows Per FlowFile | Max Rows Per Flow File | Max Rows Per FlowFile |  |

### FetchGoogleDrive

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Google Drive API Scope |  | Google Drive API Scope |  |

### GenerateRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Predefined Schema |  | Predefined Schema |  |

### GetAzureEventHub

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Event Hubs Identity Federation Token Provider |  | Event Hubs Identity Federation Token Provider | org.apache.nifi.services.azure.AzureIdentityFederationTokenProvider |

### JoltTransformJSON

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Retain Unicode Escape Sequences |  | Retain Unicode Escape Sequences |  |

### ListGoogleDrive

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Google Drive API Scope |  | Google Drive API Scope |  |

### ModifyCompression

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Unknown MIME Type Routing |  | Unknown MIME Type Routing |  |

### PutAzureBlobStorage_v12

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Content MD5 |  | Content MD5 |  |

### PutAzureEventHub

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Event Hubs Identity Federation Token Provider |  | Event Hubs Identity Federation Token Provider | org.apache.nifi.services.azure.AzureIdentityFederationTokenProvider |

### PutDatabaseRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Pre-Processing SQL |  | Pre-Processing SQL |  |
| added |  | Post-Processing SQL |  | Post-Processing SQL |  |

### PutElasticsearchJson

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Batch Size | Max FlowFiles Per Batch | Batch Size | Max FlowFiles Per Batch |  |
| added |  | Input Content Format |  | Input Content Format |  |
| added |  | Max Batch Size |  | Max Batch Size |  |
| added |  | Suppress Nulls |  | Suppress Nulls |  |
| added |  | Identifier Field |  | Identifier Field |  |
| added |  | Output Bulk Request |  | Output Bulk Request |  |

### PutGoogleDrive

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Google Drive API Scope |  | Google Drive API Scope |  |

### QueryDatabaseTable

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Max Rows Per Flow File | Max Rows Per FlowFile | Max Rows Per Flow File | Max Rows Per FlowFile |  |

### QueryDatabaseTableRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Max Rows Per Flow File | Max Rows Per FlowFile | Max Rows Per Flow File | Max Rows Per FlowFile |  |

### ValidateJson

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Input Format |  | Input Format |  |

## Controller Services

### ADLSCredentialsControllerService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Identity Federation Token Provider |  | Identity Federation Token Provider | org.apache.nifi.services.azure.AzureIdentityFederationTokenProvider |

### AvroReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Fast Reader Enabled |  | Fast Reader Enabled |  |

### AzureStorageCredentialsControllerService_v12

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Identity Federation Token Provider |  | Identity Federation Token Provider | org.apache.nifi.services.azure.AzureIdentityFederationTokenProvider |

### S3IcebergFileIOProvider

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Endpoint URL |  | Endpoint URL |  |
| added |  | Path Style Access |  | Path Style Access |  |
| added |  | Storage Class |  | Storage Class |  |

### StandardAzureCredentialsControllerService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Service Principal Tenant ID |  | Service Principal Tenant ID |  |
| added |  | Service Principal Client ID |  | Service Principal Client ID |  |
| added |  | Service Principal Client Secret |  | Service Principal Client Secret |  |
| added |  | Identity Federation Token Provider |  | Identity Federation Token Provider | org.apache.nifi.services.azure.AzureIdentityFederationTokenProvider |

### StandardS3EncryptionService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Commitment Policy |  | Commitment Policy |  |

## Reporting Tasks

_No changes detected._

