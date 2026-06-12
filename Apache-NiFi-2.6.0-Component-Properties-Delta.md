# Apache NiFi 2.6.0 Component Properties Delta

## Summary

| Metric | Count |
|--------|------:|
| Total changes | 267 |
| Renamed properties | 227 |
| Deleted properties | 0 |
| Added properties | 14 |
| Renamed controller service references | 25 |
| Deleted controller service references | 0 |
| Added controller service references | 1 |
| Affected components | 64 |

### Changes by Component Type

| Component Type | Renamed | Deleted | Added | CS Ref Renamed | CS Ref Deleted | CS Ref Added | Total |
|----------------|--------:|--------:|------:|---------------:|---------------:|-------------:|------:|
| Processors | 171 | 0 | 8 | 21 | 0 | 1 | 201 |
| Controller Services | 46 | 0 | 6 | 4 | 0 | 0 | 56 |
| Reporting Tasks | 10 | 0 | 0 | 0 | 0 | 0 | 10 |

## Processors

### ConsumeAMQP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Auto-Acknowledge Messages | Auto-Acknowledge Messages | auto.acknowledge | Auto-Acknowledge Messages |  |
| rename | Batch Size | Batch Size | batch.size | Batch Size |  |
| rename | Prefetch Count | Prefetch Count | prefetch.count | Prefetch Count |  |
| rename | Header Output Format | Header Output Format | header.format | Header Output Format |  |
| rename | Header Key Prefix | Header Key Prefix | header.key.prefix | Header Key Prefix |  |
| rename | Header Separator | Header Separator | header.separator | Header Separator |  |
| rename | Remove Curly Braces | Remove Curly Braces | remove.curly.braces | Remove Curly Braces |  |

### ConsumeAzureEventHub

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Event Hub Namespace | Event Hub Namespace | event-hub-namespace | Event Hub Namespace |  |
| rename | Event Hub Name | Event Hub Name | event-hub-name | Event Hub Name |  |
| rename | Shared Access Policy Name | Shared Access Policy Name | event-hub-shared-access-policy-name | Shared Access Policy Name |  |
| rename | Shared Access Policy Key | Shared Access Policy Key | event-hub-shared-access-policy-primary-key | Shared Access Policy Key |  |
| rename | Use Azure Managed Identity | Use Azure Managed Identity | use-managed-identity | Use Azure Managed Identity |  |
| rename | Consumer Group | Consumer Group | event-hub-consumer-group | Consumer Group |  |
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Initial Offset | Initial Offset | event-hub-initial-offset | Initial Offset |  |
| rename | Prefetch Count | Prefetch Count | event-hub-prefetch-count | Prefetch Count |  |
| rename | Batch Size | Batch Size | event-hub-batch-size | Batch Size |  |
| rename | Message Receive Timeout | Message Receive Timeout | event-hub-message-receive-timeout | Message Receive Timeout |  |
| rename | Checkpoint Strategy | Checkpoint Strategy | checkpoint-strategy | Checkpoint Strategy |  |
| rename | Storage Account Name | Storage Account Name | storage-account-name | Storage Account Name |  |
| rename | Storage Account Key | Storage Account Key | storage-account-key | Storage Account Key |  |
| rename | Storage SAS Token | Storage SAS Token | storage-sas-token | Storage SAS Token |  |
| rename | Storage Container Name | Storage Container Name | storage-container-name | Storage Container Name |  |

### ConsumeKinesisStream

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | FlowFile Handling On Schema Difference |  | FlowFile Handling On Schema Difference |  |

### CopyAzureBlobStorage_v12

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Destination Storage Credentials | Destination Storage Credentials | storage-credentials-service | Destination Storage Credentials | org.apache.nifi.services.azure.storage.AzureStorageCredentialsService_v12 |
| rename | Destination Container Name | Destination Container Name | container-name | Destination Container Name |  |
| rename | Destination Blob Name | Destination Blob Name | blob-name | Destination Blob Name |  |
| rename | Conflict Resolution Strategy | Conflict Resolution Strategy | conflict-resolution-strategy | Conflict Resolution Strategy |  |
| rename | Create Container | Create Container | create-container | Create Container |  |

### CopyS3Object

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Canned ACL | Canned ACL | canned-acl | Canned ACL |  |
| rename | Custom Signer Class Name | Custom Signer Class Name | custom-signer-class-name | Custom Signer Class Name |  |
| rename | Custom Signer Module Location | Custom Signer Module Location | custom-signer-module-location | Custom Signer Module Location |  |

### DeleteAzureBlobStorage_v12

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Storage Credentials | Storage Credentials | storage-credentials-service | Storage Credentials | org.apache.nifi.services.azure.storage.AzureStorageCredentialsService_v12 |
| rename | Container Name | Container Name | container-name | Container Name |  |
| rename | Blob Name | Blob Name | blob-name | Blob Name |  |
| rename | Delete Snapshots Option | Delete Snapshots Option | delete-snapshots-option | Delete Snapshots Option |  |

### DeleteAzureDataLakeStorage

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | ADLS Credentials | ADLS Credentials | adls-credentials-service | ADLS Credentials | org.apache.nifi.services.azure.storage.ADLSCredentialsService |
| rename | Filesystem Name | Filesystem Name | filesystem-name | Filesystem Name |  |
| rename | Filesystem Object Type | Filesystem Object Type | filesystem-object-type | Filesystem Object Type |  |
| rename | Directory Name | Directory Name | directory-name | Directory Name |  |
| rename | File Name | File Name | file-name | File Name |  |

### DeleteS3Object

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Custom Signer Class Name | Custom Signer Class Name | custom-signer-class-name | Custom Signer Class Name |  |
| rename | Custom Signer Module Location | Custom Signer Module Location | custom-signer-module-location | Custom Signer Module Location |  |

### DeleteSFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Algorithm Negotiation |  | Algorithm Negotiation |  |

### FetchAzureBlobStorage_v12

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Storage Credentials | Storage Credentials | storage-credentials-service | Storage Credentials | org.apache.nifi.services.azure.storage.AzureStorageCredentialsService_v12 |
| rename | Container Name | Container Name | container-name | Container Name |  |
| rename | Blob Name | Blob Name | blob-name | Blob Name |  |
| rename | Range Start | Range Start | range-start | Range Start |  |
| rename | Range Length | Range Length | range-length | Range Length |  |

### FetchAzureDataLakeStorage

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | ADLS Credentials | ADLS Credentials | adls-credentials-service | ADLS Credentials | org.apache.nifi.services.azure.storage.ADLSCredentialsService |
| rename | Filesystem Name | Filesystem Name | filesystem-name | Filesystem Name |  |
| rename | Directory Name | Directory Name | directory-name | Directory Name |  |
| rename | File Name | File Name | file-name | File Name |  |
| rename | Range Start | Range Start | range-start | Range Start |  |
| rename | Range Length | Range Length | range-length | Range Length |  |
| rename | Number of Retries | Number of Retries | number-of-retries | Number of Retries |  |

### FetchS3Object

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Custom Signer Class Name | Custom Signer Class Name | custom-signer-class-name | Custom Signer Class Name |  |
| rename | Custom Signer Module Location | Custom Signer Module Location | custom-signer-module-location | Custom Signer Module Location |  |
| rename | Encryption Service | Encryption Service | encryption-service | Encryption Service | org.apache.nifi.processors.aws.s3.AmazonS3EncryptionService |
| rename | Requester Pays | Requester Pays | requester-pays | Requester Pays |  |
| rename | Range Start | Range Start | range-start | Range Start |  |
| rename | Range Length | Range Length | range-length | Range Length |  |

### FetchSFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Algorithm Negotiation |  | Algorithm Negotiation |  |

### GetAsanaObject

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Asana Client Service | Asana Client Service | asana-controller-service | Asana Client Service | org.apache.nifi.controller.asana.AsanaClientProviderService |
| rename | Distributed Cache Service | Distributed Cache Service | distributed-cache-service | Distributed Cache Service | org.apache.nifi.distributed.cache.client.DistributedMapCacheClient |
| rename | Object Type | Object Type | asana-object-type | Object Type |  |
| rename | Project Name | Project Name | asana-project-name | Project Name |  |
| rename | Section Name | Section Name | asana-section-name | Section Name |  |
| rename | Team | Team | asana-team-name | Team |  |
| rename | Tag | Tag | asana-tag-name | Tag |  |
| rename | Output Batch Size | Output Batch Size | asana-output-batch-size | Output Batch Size |  |

### GetAwsPollyJobStatus

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Task ID | AWS Task ID | awsTaskId | AWS Task ID |  |

### GetAwsTextractJobStatus

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Task ID | AWS Task ID | awsTaskId | AWS Task ID |  |
| rename | Textract Type | Textract Type | textract-type | Textract Type |  |

### GetAwsTranscribeJobStatus

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Task ID | AWS Task ID | awsTaskId | AWS Task ID |  |

### GetAwsTranslateJobStatus

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Task ID | AWS Task ID | awsTaskId | AWS Task ID |  |

### GetAzureEventHub

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Shared Access Policy Key | Shared Access Policy Key | Shared Access Policy Primary Key | Shared Access Policy Key |  |
| rename | Use Azure Managed Identity | Use Azure Managed Identity | use-managed-identity | Use Azure Managed Identity |  |
| rename | Consumer Group | Consumer Group | Event Hub Consumer Group | Consumer Group |  |
| rename | Message Enqueue Time | Message Enqueue Time | Event Hub Message Enqueue Time | Message Enqueue Time |  |
| rename | Partition Receiver Fetch Size | Partition Receiver Fetch Size | Partition Recivier Fetch Size | Partition Receiver Fetch Size |  |
| rename | Partition Receiver Timeout | Partition Receiver Timeout | Partition Receiver Timeout (millseconds) | Partition Receiver Timeout |  |

### GetAzureQueueStorage_v12

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Endpoint Suffix | Endpoint Suffix | storage-endpoint-suffix | Endpoint Suffix |  |

### GetS3ObjectMetadata

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Custom Signer Class Name | Custom Signer Class Name | custom-signer-class-name | Custom Signer Class Name |  |
| rename | Custom Signer Module Location | Custom Signer Module Location | custom-signer-module-location | Custom Signer Module Location |  |

### GetS3ObjectTags

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Custom Signer Class Name | Custom Signer Class Name | custom-signer-class-name | Custom Signer Class Name |  |
| rename | Custom Signer Module Location | Custom Signer Module Location | custom-signer-module-location | Custom Signer Module Location |  |

### GetSFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Algorithm Negotiation |  | Algorithm Negotiation |  |

### GetSplunk

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | API Version |  | API Version |  |

### ListAzureBlobStorage_v12

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Storage Credentials | Storage Credentials | storage-credentials-service | Storage Credentials | org.apache.nifi.services.azure.storage.AzureStorageCredentialsService_v12 |
| rename | Container Name | Container Name | container-name | Container Name |  |
| rename | Blob Name Prefix | Blob Name Prefix | blob-name-prefix | Blob Name Prefix |  |

### ListAzureDataLakeStorage

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | ADLS Credentials | ADLS Credentials | adls-credentials-service | ADLS Credentials | org.apache.nifi.services.azure.storage.ADLSCredentialsService |
| rename | Filesystem Name | Filesystem Name | filesystem-name | Filesystem Name |  |
| rename | Directory Name | Directory Name | directory-name | Directory Name |  |
| rename | Recurse Subdirectories | Recurse Subdirectories | recurse-subdirectories | Recurse Subdirectories |  |
| rename | File Filter | File Filter | file-filter | File Filter |  |
| rename | Path Filter | Path Filter | path-filter | Path Filter |  |
| rename | Include Temporary Files | Include Temporary Files | include-temporary-files | Include Temporary Files |  |

### ListS3

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Listing Strategy | Listing Strategy | listing-strategy | Listing Strategy |  |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Minimum Object Age | Minimum Object Age | min-age | Minimum Object Age |  |
| rename | Maximum Object Age | Maximum Object Age | max-age | Maximum Object Age |  |
| rename | Write Object Tags | Write Object Tags | write-s3-object-tags | Write Object Tags |  |
| rename | Write User Metadata | Write User Metadata | write-s3-user-metadata | Write User Metadata |  |
| rename | Custom Signer Class Name | Custom Signer Class Name | custom-signer-class-name | Custom Signer Class Name |  |
| rename | Custom Signer Module Location | Custom Signer Module Location | custom-signer-module-location | Custom Signer Module Location |  |
| rename | Delimiter | Delimiter | delimiter | Delimiter |  |
| rename | Prefix | Prefix | prefix | Prefix |  |
| rename | Use Versions | Use Versions | use-versions | Use Versions |  |
| rename | List Type | List Type | list-type | List Type |  |
| rename | Requester Pays | Requester Pays | requester-pays | Requester Pays |  |

### ListSFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Algorithm Negotiation |  | Algorithm Negotiation |  |

### ListenSyslog

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Socket Keep Alive | Socket Keep Alive | socket-keep-alive | Socket Keep Alive |  |
| rename | Max Number of TCP Connections | Worker Threads | Max Number of TCP Connections | Worker Threads |  |

### MoveAzureDataLakeStorage

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | ADLS Credentials | ADLS Credentials | adls-credentials-service | ADLS Credentials | org.apache.nifi.services.azure.storage.ADLSCredentialsService |
| rename | Source Filesystem | Source Filesystem | source-filesystem-name | Source Filesystem |  |
| rename | Source Directory | Source Directory | source-directory-name | Source Directory |  |
| rename | Destination Filesystem | Destination Filesystem | filesystem-name | Destination Filesystem |  |
| rename | Destination Directory | Destination Directory | directory-name | Destination Directory |  |
| rename | File Name | File Name | file-name | File Name |  |
| rename | Conflict Resolution Strategy | Conflict Resolution Strategy | conflict-resolution-strategy | Conflict Resolution Strategy |  |

### PublishAMQP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Header Separator | Header Separator | header.separator | Header Separator |  |

### PutAzureBlobStorage_v12

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Storage Credentials | Storage Credentials | storage-credentials-service | Storage Credentials | org.apache.nifi.services.azure.storage.AzureStorageCredentialsService_v12 |
| rename | Container Name | Container Name | container-name | Container Name |  |
| rename | Create Container | Create Container | create-container | Create Container |  |
| rename | Conflict Resolution Strategy | Conflict Resolution Strategy | conflict-resolution-strategy | Conflict Resolution Strategy |  |
| rename | Blob Name | Blob Name | blob-name | Blob Name |  |

### PutAzureCosmosDBRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Cosmos DB Connection Service | Cosmos DB Connection Service | azure-cosmos-db-connection-service | Cosmos DB Connection Service | org.apache.nifi.services.azure.cosmos.AzureCosmosDBConnectionService |
| rename | Cosmos DB URI | Cosmos DB URI | azure-cosmos-db-uri | Cosmos DB URI |  |
| rename | Cosmos DB Access Key | Cosmos DB Access Key | azure-cosmos-db-key | Cosmos DB Access Key |  |
| rename | Cosmos DB Consistency Level | Cosmos DB Consistency Level | azure-cosmos-db-consistency-level | Cosmos DB Consistency Level |  |
| rename | Cosmos DB Name | Cosmos DB Name | azure-cosmos-db-name | Cosmos DB Name |  |
| rename | Cosmos DB Container ID | Cosmos DB Container ID | azure-cosmos-db-container-id | Cosmos DB Container ID |  |
| rename | Cosmos DB Partition Key | Cosmos DB Partition Key | azure-cosmos-db-partition-key | Cosmos DB Partition Key |  |
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Insert Batch Size | Insert Batch Size | insert-batch-size | Insert Batch Size |  |
| rename | Cosmos DB Conflict Handling Strategy | Cosmos DB Conflict Handling Strategy | azure-cosmos-db-conflict-handling-strategy | Cosmos DB Conflict Handling Strategy |  |

### PutAzureDataLakeStorage

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | ADLS Credentials | ADLS Credentials | adls-credentials-service | ADLS Credentials | org.apache.nifi.services.azure.storage.ADLSCredentialsService |
| rename | Filesystem Name | Filesystem Name | filesystem-name | Filesystem Name |  |
| rename | Directory Name | Directory Name | directory-name | Directory Name |  |
| rename | File Name | File Name | file-name | File Name |  |
| rename | Writing Strategy | Writing Strategy | writing-strategy | Writing Strategy |  |
| rename | Base Temporary Path | Base Temporary Path | base-temporary-path | Base Temporary Path |  |
| rename | Conflict Resolution Strategy | Conflict Resolution Strategy | conflict-resolution-strategy | Conflict Resolution Strategy |  |

### PutAzureEventHub

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Shared Access Policy Key | Shared Access Policy Key | Shared Access Policy Primary Key | Shared Access Policy Key |  |
| rename | Use Azure Managed Identity | Use Azure Managed Identity | use-managed-identity | Use Azure Managed Identity |  |
| rename | Partitioning Key Attribute Name | Partitioning Key Attribute Name | partitioning-key-attribute-name | Partitioning Key Attribute Name |  |
| rename | Maximum Batch Size | Maximum Batch Size | max-batch-size | Maximum Batch Size |  |

### PutAzureQueueStorage_v12

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Endpoint Suffix | Endpoint Suffix | storage-endpoint-suffix | Endpoint Suffix |  |

### PutCloudWatchMetric

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Metric Name | Metric Name | MetricName | Metric Name |  |
| rename | Maximum | Maximum | maximum | Maximum |  |
| rename | Minimum | Minimum | minimum | Minimum |  |
| rename | Sample Count | Sample Count | sampleCount | Sample Count |  |
| rename | Sum | Sum | sum | Sum |  |

### PutDynamoDBRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Partition Key Strategy | Partition Key Strategy | partition-key-strategy | Partition Key Strategy |  |
| rename | Partition Key Field | Partition Key Field | partition-key-field | Partition Key Field |  |
| rename | Partition Key Attribute | Partition Key Attribute | partition-key-attribute | Partition Key Attribute |  |
| rename | Sort Key Strategy | Sort Key Strategy | sort-key-strategy | Sort Key Strategy |  |
| rename | Sort Key Field | Sort Key Field | sort-key-field | Sort Key Field |  |

### PutKinesisStream

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Amazon Kinesis Stream Name | Stream Name | kinesis-stream-name | Stream Name |  |
| rename | Amazon Kinesis Stream Partition Key | Stream Partition Key | amazon-kinesis-stream-partition-key | Stream Partition Key |  |
| rename | Message Batch Size | Message Batch Size | message-batch-size | Message Batch Size |  |
| rename | Max message buffer size (MB) | Max Message Buffer Size | max-message-buffer-size | Max Message Buffer Size |  |

### PutLambda

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | SSL Context Service |  | SSL Context Service | org.apache.nifi.ssl.SSLContextProvider |

### PutS3Object

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Encryption Service | Encryption Service | encryption-service | Encryption Service | org.apache.nifi.processors.aws.s3.AmazonS3EncryptionService |
| rename | Server Side Encryption | Server Side Encryption | server-side-encryption | Server Side Encryption |  |
| rename | Object Tags Prefix | Object Tags Prefix | s3-object-tags-prefix | Object Tags Prefix |  |
| rename | Remove Tag Prefix | Remove Tag Prefix | s3-object-remove-tags-prefix | Remove Tag Prefix |  |
| rename | Canned ACL | Canned ACL | canned-acl | Canned ACL |  |
| rename | Custom Signer Class Name | Custom Signer Class Name | custom-signer-class-name | Custom Signer Class Name |  |
| rename | Custom Signer Module Location | Custom Signer Module Location | custom-signer-module-location | Custom Signer Module Location |  |
| rename | Temporary Directory Multipart State | Temporary Directory Multipart State | s3-temporary-directory-multipart | Temporary Directory Multipart State |  |
| rename | Use Chunked Encoding | Use Chunked Encoding | use-chunked-encoding | Use Chunked Encoding |  |
| rename | Use Path Style Access | Use Path Style Access | use-path-style-access | Use Path Style Access |  |

### PutSFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Algorithm Negotiation |  | Algorithm Negotiation |  |

### PutSQS

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Message Group ID | Message Group ID | message-group-id | Message Group ID |  |
| rename | Deduplication Message ID | Deduplication Message ID | deduplication-message-id | Deduplication Message ID |  |

### QueryAirtableTable

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | API URL | API URL | api-url | API URL |  |
| rename | Personal Access Token | Personal Access Token | pat | Personal Access Token |  |
| rename | Base ID | Base ID | base-id | Base ID |  |
| rename | Table ID | Table ID | table-id | Table ID |  |
| rename | Fields | Fields | fields | Fields |  |
| rename | Custom Filter | Custom Filter | custom-filter | Custom Filter |  |
| rename | Query Time Window Lag | Query Time Window Lag | query-time-window-lag | Query Time Window Lag |  |
| rename | Web Client Service Provider | Web Client Service Provider | web-client-service-provider | Web Client Service Provider | org.apache.nifi.web.client.provider.api.WebClientServiceProvider |
| rename | Query Page Size | Query Page Size | query-page-size | Query Page Size |  |
| rename | Max Records Per FlowFile | Max Records Per FlowFile | max-records-per-flowfile | Max Records Per FlowFile |  |

### StartAwsPollyJob

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | JSON Payload | JSON Payload | json-payload | JSON Payload |  |

### StartAwsTextractJob

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | JSON Payload | JSON Payload | json-payload | JSON Payload |  |
| rename | Textract Type | Textract Type | textract-type | Textract Type |  |

### StartAwsTranscribeJob

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | JSON Payload | JSON Payload | json-payload | JSON Payload |  |

### StartAwsTranslateJob

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | JSON Payload | JSON Payload | json-payload | JSON Payload |  |

### TagS3Object

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Tag Key | Tag Key | tag-key | Tag Key |  |
| rename | Tag Value | Tag Value | tag-value | Tag Value |  |
| rename | Append Tag | Append Tag | append-tag | Append Tag |  |
| rename | Custom Signer Class Name | Custom Signer Class Name | custom-signer-class-name | Custom Signer Class Name |  |
| rename | Custom Signer Module Location | Custom Signer Module Location | custom-signer-module-location | Custom Signer Module Location |  |

### ValidateCsv

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Max Lines Per Row |  | Max Lines Per Row |  |

## Controller Services

### ADLSCredentialsControllerService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Storage Account Name | Storage Account Name | storage-account-name | Storage Account Name |  |
| rename | Endpoint Suffix | Endpoint Suffix | storage-endpoint-suffix | Endpoint Suffix |  |
| rename | Credentials Type | Credentials Type | credentials-type | Credentials Type |  |
| rename | Account Key | Account Key | storage-account-key | Account Key |  |
| rename | SAS Token | SAS Token | storage-sas-token | SAS Token |  |
| rename | Managed Identity Client ID | Managed Identity Client ID | managed-identity-client-id | Managed Identity Client ID |  |
| rename | Service Principal Tenant ID | Service Principal Tenant ID | service-principal-tenant-id | Service Principal Tenant ID |  |
| rename | Service Principal Client ID | Service Principal Client ID | service-principal-client-id | Service Principal Client ID |  |
| rename | Service Principal Client Secret | Service Principal Client Secret | service-principal-client-secret | Service Principal Client Secret |  |

### AWSCredentialsProviderControllerService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Use Default Credentials | Use Default Credentials | default-credentials | Use Default Credentials |  |
| rename | Access Key ID | Access Key ID | Access Key | Access Key ID |  |
| rename | Secret Access Key | Secret Access Key | Secret Key | Secret Access Key |  |
| rename | Profile Name | Profile Name | profile-name | Profile Name |  |
| rename | Use Anonymous Credentials | Use Anonymous Credentials | anonymous-credentials | Use Anonymous Credentials |  |
| rename | Assume Role Session Time | Assume Role Session Time | Session Time | Assume Role Session Time |  |
| rename | Assume Role External ID | Assume Role External ID | assume-role-external-id | Assume Role External ID |  |
| rename | Assume Role SSL Context Service | Assume Role SSL Context Service | assume-role-ssl-context-service | Assume Role SSL Context Service | org.apache.nifi.ssl.SSLContextProvider |
| rename | Assume Role Proxy Configuration Service | Assume Role Proxy Configuration Service | assume-role-proxy-configuration-service | Assume Role Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| rename | Assume Role STS Region | Assume Role STS Region | assume-role-sts-region | Assume Role STS Region |  |
| rename | Assume Role STS Endpoint Override | Assume Role STS Endpoint Override | assume-role-sts-endpoint | Assume Role STS Endpoint Override |  |
| rename | Assume Role STS Signer Override | Assume Role STS Signer Override | assume-role-sts-signer-override | Assume Role STS Signer Override |  |
| rename | Custom Signer Class Name | Custom Signer Class Name | custom-signer-class-name | Custom Signer Class Name |  |
| rename | Custom Signer Module Location | Custom Signer Module Location | custom-signer-module-location | Custom Signer Module Location |  |

### AmazonMSKConnectionService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | AWS Role Source |  | AWS Role Source |  |
| added |  | AWS Assume Role ARN |  | AWS Assume Role ARN |  |
| added |  | AWS Assume Role Session Name |  | AWS Assume Role Session Name |  |

### AzureBlobStorageFileResourceService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Storage Credentials | Storage Credentials | storage-credentials-service | Storage Credentials | org.apache.nifi.services.azure.storage.AzureStorageCredentialsService_v12 |
| rename | Container Name | Container Name | container-name | Container Name |  |
| rename | Blob Name | Blob Name | blob-name | Blob Name |  |

### AzureCosmosDBClientService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Cosmos DB URI | Cosmos DB URI | azure-cosmos-db-uri | Cosmos DB URI |  |
| rename | Cosmos DB Access Key | Cosmos DB Access Key | azure-cosmos-db-key | Cosmos DB Access Key |  |
| rename | Cosmos DB Consistency Level | Cosmos DB Consistency Level | azure-cosmos-db-consistency-level | Cosmos DB Consistency Level |  |

### AzureDataLakeStorageFileResourceService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | ADLS Credentials | ADLS Credentials | adls-credentials-service | ADLS Credentials | org.apache.nifi.services.azure.storage.ADLSCredentialsService |
| rename | Filesystem Name | Filesystem Name | filesystem-name | Filesystem Name |  |
| rename | Directory Name | Directory Name | directory-name | Directory Name |  |
| rename | File Name | File Name | file-name | File Name |  |

### AzureStorageCredentialsControllerService_v12

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Storage Account Name | Storage Account Name | storage-account-name | Storage Account Name |  |
| rename | Endpoint Suffix | Endpoint Suffix | storage-endpoint-suffix | Endpoint Suffix |  |
| rename | Credentials Type | Credentials Type | credentials-type | Credentials Type |  |
| rename | Account Key | Account Key | storage-account-key | Account Key |  |
| rename | SAS Token | SAS Token | storage-sas-token | SAS Token |  |
| rename | Managed Identity Client ID | Managed Identity Client ID | managed-identity-client-id | Managed Identity Client ID |  |
| rename | Service Principal Tenant ID | Service Principal Tenant ID | service-principal-tenant-id | Service Principal Tenant ID |  |
| rename | Service Principal Client ID | Service Principal Client ID | service-principal-client-id | Service Principal Client ID |  |
| rename | Service Principal Client Secret | Service Principal Client Secret | service-principal-client-secret | Service Principal Client Secret |  |

### JettyWebSocketClient

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Idle Timeout |  | Idle Timeout |  |

### JettyWebSocketServer

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Idle Timeout |  | Idle Timeout |  |

### StandardAsanaClientProviderService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | API URL | API URL | asana-api-url | API URL |  |
| rename | Personal Access Token | Personal Access Token | asana-personal-access-token | Personal Access Token |  |
| rename | Workspace | Workspace | asana-workspace-name | Workspace |  |

### StandardAzureCredentialsControllerService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Credential Configuration Strategy | Credential Configuration Strategy | credential-configuration-strategy | Credential Configuration Strategy |  |
| rename | Managed Identity Client ID | Managed Identity Client ID | managed-identity-client-id | Managed Identity Client ID |  |

### StandardS3EncryptionService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Encryption Strategy | Encryption Strategy | encryption-strategy | Encryption Strategy |  |
| rename | Key ID or Key Material | Key ID or Key Material | key-id-or-key-material | Key ID or Key Material |  |
| rename | KMS Region | KMS Region | kms-region | KMS Region |  |

### StandardWebClientServiceProvider

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | HTTP Protocol Version |  | HTTP Protocol Version |  |

## Reporting Tasks

### AzureLogAnalyticsProvenanceReportingTask

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Event Type to Include | Event Type to Include | s2s-prov-task-event-filter | Event Type to Include |  |
| rename | Event Type to Exclude | Event Type to Exclude | s2s-prov-task-event-filter-exclude | Event Type to Exclude |  |
| rename | Component Type to Include | Component Type to Include | s2s-prov-task-type-filter | Component Type to Include |  |
| rename | Component Type to Exclude | Component Type to Exclude | s2s-prov-task-type-filter-exclude | Component Type to Exclude |  |
| rename | Component ID to Include | Component ID to Include | s2s-prov-task-id-filter | Component ID to Include |  |
| rename | Component ID to Exclude | Component ID to Exclude | s2s-prov-task-id-filter-exclude | Component ID to Exclude |  |
| rename | Component Name to Include | Component Name to Include | s2s-prov-task-name-filter | Component Name to Include |  |
| rename | Component Name to Exclude | Component Name to Exclude | s2s-prov-task-name-filter-exclude | Component Name to Exclude |  |
| rename | Start Position | Start Position | start-position | Start Position |  |
| rename | Include Null Values | Include Null Values | include-null-values | Include Null Values |  |

