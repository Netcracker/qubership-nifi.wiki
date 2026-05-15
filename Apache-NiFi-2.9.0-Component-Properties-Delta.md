# Apache NiFi 2.9.0 Component Properties Delta

## Summary

| Metric | Count |
|--------|------:|
| Total changes | 46 |
| Renamed properties | 4 |
| Deleted properties | 4 |
| Added properties | 38 |
| Affected components | 26 |

### Changes by Component Type

| Component Type | Renamed | Deleted | Added | Total |
|----------------|--------:|--------:|------:|------:|
| Processors | 4 | 4 | 27 | 35 |
| Controller Services | 0 | 0 | 11 | 11 |
| Reporting Tasks | 0 | 0 | 0 | 0 |

## Processors

### ConsumeAzureEventHub

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| added |  | Event Hubs Identity Federation Token Provider |  | Event Hubs Identity Federation Token Provider |
| added |  | Storage Identity Federation Token Provider |  | Storage Identity Federation Token Provider |

### ConsumeKafka

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| added |  | Header Name Prefix |  | Header Name Prefix |

### ConsumeKinesis

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| deleted | Max Bytes to Buffer |  | Max Bytes to Buffer |  |
| deleted | Checkpoint Interval |  | Checkpoint Interval |  |
| deleted | Metrics Publishing |  | Metrics Publishing |  |
| added |  | Message Demarcator |  | Message Demarcator |
| added |  | Max Records Per Request |  | Max Records Per Request |
| added |  | Max Batch Duration |  | Max Batch Duration |
| added |  | Max Batch Size |  | Max Batch Size |
| added |  | Endpoint Override URL |  | Endpoint Override URL |

### DeleteSFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| added |  | Removal Strategy |  | Removal Strategy |

### ExecuteSQL

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| rename | Max Rows Per Flow File | Max Rows Per FlowFile | Max Rows Per Flow File | Max Rows Per FlowFile |

### ExecuteSQLRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| rename | Max Rows Per Flow File | Max Rows Per FlowFile | Max Rows Per Flow File | Max Rows Per FlowFile |

### FetchGoogleDrive

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| added |  | Google Drive API Scope |  | Google Drive API Scope |

### GenerateRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| added |  | Predefined Schema |  | Predefined Schema |

### GetAzureEventHub

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| added |  | Event Hubs Identity Federation Token Provider |  | Event Hubs Identity Federation Token Provider |

### JoltTransformJSON

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| added |  | Retain Unicode Escape Sequences |  | Retain Unicode Escape Sequences |

### ListGoogleDrive

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| added |  | Google Drive API Scope |  | Google Drive API Scope |

### ModifyCompression

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| added |  | Unknown MIME Type Routing |  | Unknown MIME Type Routing |

### PutAzureBlobStorage_v12

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| added |  | Content MD5 |  | Content MD5 |

### PutAzureEventHub

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| added |  | Event Hubs Identity Federation Token Provider |  | Event Hubs Identity Federation Token Provider |

### PutDatabaseRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| added |  | Pre-Processing SQL |  | Pre-Processing SQL |
| added |  | Post-Processing SQL |  | Post-Processing SQL |

### PutElasticsearchJson

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| deleted | Batch Size |  | Batch Size |  |
| added |  | Input Content Format |  | Input Content Format |
| added |  | Max FlowFiles Per Batch |  | Max FlowFiles Per Batch |
| added |  | Max Batch Size |  | Max Batch Size |
| added |  | Suppress Nulls |  | Suppress Nulls |
| added |  | Identifier Field |  | Identifier Field |
| added |  | Output Bulk Request |  | Output Bulk Request |

### PutGoogleDrive

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| added |  | Google Drive API Scope |  | Google Drive API Scope |

### QueryDatabaseTable

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| rename | Max Rows Per Flow File | Max Rows Per FlowFile | Max Rows Per Flow File | Max Rows Per FlowFile |

### QueryDatabaseTableRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| rename | Max Rows Per Flow File | Max Rows Per FlowFile | Max Rows Per Flow File | Max Rows Per FlowFile |

### ValidateJson

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| added |  | Input Format |  | Input Format |

## Controller Services

### ADLSCredentialsControllerService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| added |  | Identity Federation Token Provider |  | Identity Federation Token Provider |

### AvroReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| added |  | Fast Reader Enabled |  | Fast Reader Enabled |

### AzureStorageCredentialsControllerService_v12

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| added |  | Identity Federation Token Provider |  | Identity Federation Token Provider |

### S3IcebergFileIOProvider

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| added |  | Endpoint URL |  | Endpoint URL |
| added |  | Path Style Access |  | Path Style Access |
| added |  | Storage Class |  | Storage Class |

### StandardAzureCredentialsControllerService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| added |  | Service Principal Tenant ID |  | Service Principal Tenant ID |
| added |  | Service Principal Client ID |  | Service Principal Client ID |
| added |  | Service Principal Client Secret |  | Service Principal Client Secret |
| added |  | Identity Federation Token Provider |  | Identity Federation Token Provider |

### StandardS3EncryptionService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name |
|-------------|------------------|------------------|--------------|--------------|
| added |  | Commitment Policy |  | Commitment Policy |

## Reporting Tasks

_No changes detected._

