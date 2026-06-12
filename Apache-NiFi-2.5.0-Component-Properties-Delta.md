# Apache NiFi 2.5.0 Component Properties Delta

## Summary

| Metric | Count |
|--------|------:|
| Total changes | 508 |
| Renamed properties | 120 |
| Deleted properties | 239 |
| Added properties | 80 |
| Renamed controller service references | 19 |
| Deleted controller service references | 8 |
| Added controller service references | 42 |
| Affected components | 134 |

### Changes by Component Type

| Component Type | Renamed | Deleted | Added | CS Ref Renamed | CS Ref Deleted | CS Ref Added | Total |
|----------------|--------:|--------:|------:|---------------:|---------------:|-------------:|------:|
| Processors | 76 | 208 | 66 | 12 | 7 | 16 | 385 |
| Controller Services | 44 | 15 | 14 | 7 | 1 | 22 | 103 |
| Reporting Tasks | 0 | 16 | 0 | 0 | 0 | 4 | 20 |

## Processors

### CaptureChangeMySQL

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | State Update Interval |  | capture-change-mysql-state-update-interval |  |  |

### ConsumeAMQP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | User Name | Username | User Name | Username |  |
| rename | SSL Context Service | SSL Context Service | ssl-context-service | SSL Context Service | org.apache.nifi.ssl.SSLContextProvider |
| rename | Use Client Certificate Authentication | Client Certificate Authentication Enabled | cert-authentication | Client Certificate Authentication Enabled |  |
| deleted | Client Auth |  | ssl-client-auth |  |  |
| added |  | Max Inbound Message Body Size |  | Max Inbound Message Body Size |  |

### ConsumeAzureEventHub

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Consumer Hostname |  | event-hub-consumer-hostname |  |  |

### ConsumeElasticsearch

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Max JSON Field String Length |  | Max JSON Field String Length |  |

### ConsumeGCPubSub

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Processing Strategy |  | Processing Strategy |  |
| added |  | Record Reader |  | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| added |  | Record Writer |  | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| added |  | Output Strategy |  | Output Strategy |  |
| added |  | Message Demarcator |  | Message Demarcator |  |

### ConsumeJMS

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Session Cache Size |  | Session Cache size |  |  |
| added |  | Maximum Batch Size |  | Maximum Batch Size |  |

### ConsumeKinesisStream

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Amazon Kinesis Stream Name | Amazon Kinesis Stream Name | kinesis-stream-name | Amazon Kinesis Stream Name |  |
| rename | Application Name | Application Name | amazon-kinesis-stream-application-name | Application Name |  |
| rename | Record Reader | Record Reader | amazon-kinesis-stream-record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | amazon-kinesis-stream-record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | DynamoDB Override | DynamoDB Override | amazon-kinesis-stream-dynamodb-override | DynamoDB Override |  |
| rename | Initial Stream Position | Initial Stream Position | amazon-kinesis-stream-initial-position | Initial Stream Position |  |
| rename | Stream Position Timestamp | Stream Position Timestamp | amazon-kinesis-stream-position-timestamp | Stream Position Timestamp |  |
| rename | Timestamp Format | Timestamp Format | amazon-kinesis-stream-timestamp-format | Timestamp Format |  |
| rename | Failover Timeout | Failover Timeout | amazon-kinesis-stream-failover-timeout | Failover Timeout |  |
| rename | Graceful Shutdown Timeout | Graceful Shutdown Timeout | amazon-kinesis-stream-graceful-shutdown-timeout | Graceful Shutdown Timeout |  |
| rename | Checkpoint Interval | Checkpoint Interval | amazon-kinesis-stream-checkpoint-interval | Checkpoint Interval |  |
| rename | Retry Count | Retry Count | amazon-kinesis-stream-retry-count | Retry Count |  |
| rename | Retry Wait | Retry Wait | amazon-kinesis-stream-retry-wait | Retry Wait |  |
| rename | Report Metrics to CloudWatch | Report Metrics to CloudWatch | amazon-kinesis-stream-cloudwatch-flag | Report Metrics to CloudWatch |  |
| added |  | Output Strategy |  | Output Strategy |  |

### ControlRate

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Rate Exceeded Strategy |  | Rate Exceeded Strategy |  |

### ConvertRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Include Zero Record FlowFiles | Include Zero Record FlowFiles | include-zero-record-flowfiles | Include Zero Record FlowFiles |  |

### DeleteByQueryElasticsearch

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Max JSON Field String Length |  | Max JSON Field String Length |  |

### DeleteDynamoDB

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Access Key ID |  | Access Key |  |  |
| deleted | Secret Access Key |  | Secret Key |  |  |
| deleted | Credentials File |  | Credentials File |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Host Port |  | Proxy Host Port |  |  |
| deleted | Proxy Username |  | proxy-user-name |  |  |
| deleted | Proxy Password |  | proxy-user-password |  |  |
| added |  | Endpoint Override URL |  | Endpoint Override URL |  |

### DeleteGCSObject

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Proxy host |  | gcp-proxy-host |  |  |
| deleted | Proxy port |  | gcp-proxy-port |  |  |
| deleted | HTTP Proxy Username |  | gcp-proxy-user-name |  |  |
| deleted | HTTP Proxy Password |  | gcp-proxy-user-password |  |  |

### DeleteMongo

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Mongo URI |  | Mongo URI |  |  |
| deleted | SSL Context Service |  | ssl-context-service |  | org.apache.nifi.ssl.SSLContextService |
| deleted | Client Auth |  | ssl-client-auth |  |  |
| deleted | Write Concern |  | Write Concern |  |  |

### DeleteS3Object

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Access Key ID |  | Access Key |  |  |
| deleted | Secret Access Key |  | Secret Key |  |  |
| deleted | Credentials File |  | Credentials File |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Host Port |  | Proxy Host Port |  |  |
| deleted | Proxy Username |  | proxy-user-name |  |  |
| deleted | Proxy Password |  | proxy-user-password |  |  |

### DeleteSFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Proxy Type |  | Proxy Type |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Port |  | Proxy Port |  |  |
| deleted | Http Proxy Username |  | Http Proxy Username |  |  |
| deleted | Http Proxy Password |  | Http Proxy Password |  |  |

### DeleteSQS

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Access Key ID |  | Access Key |  |  |
| deleted | Secret Access Key |  | Secret Key |  |  |
| deleted | Credentials File |  | Credentials File |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Host Port |  | Proxy Host Port |  |  |
| deleted | Proxy Username |  | proxy-user-name |  |  |
| deleted | Proxy Password |  | proxy-user-password |  |  |
| added |  | Proxy Configuration Service |  | proxy-configuration-service | org.apache.nifi.proxy.ProxyConfigurationService |

### EncodeContent

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Line Output Mode |  | Line Output Mode |  |
| added |  | Encoded Line Length |  | Encoded Line Length |  |

### EncryptContentPGP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Compression Algorithm |  | compression-algorithm |  |  |

### ExecuteSQL

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | SQL select query | SQL Query | SQL select query | SQL Query |  |
| added |  | Content Output Strategy |  | Content Output Strategy |  |

### ExecuteSQLRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | SQL select query | SQL Query | SQL select query | SQL Query |  |

### ExtractText

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Enable repeating capture group | Enable repeating capture group | extract-text-enable-repeating-capture-group | Enable repeating capture group |  |
| rename | Enable named group support | Enable named group support | extract-text-enable-named-groups | Enable named group support |  |

### FetchFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Proxy Type |  | Proxy Type |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Port |  | Proxy Port |  |  |
| deleted | Http Proxy Username |  | Http Proxy Username |  |  |
| deleted | Http Proxy Password |  | Http Proxy Password |  |  |

### FetchGCSObject

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Proxy host |  | gcp-proxy-host |  |  |
| deleted | Proxy port |  | gcp-proxy-port |  |  |
| deleted | HTTP Proxy Username |  | gcp-proxy-user-name |  |  |
| deleted | HTTP Proxy Password |  | gcp-proxy-user-password |  |  |

### FetchGoogleDrive

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Connect Timeout |  | connect-timeout |  |
| added |  | Read Timeout |  | read-timeout |  |

### FetchS3Object

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Access Key ID |  | Access Key |  |  |
| deleted | Secret Access Key |  | Secret Key |  |  |
| deleted | Credentials File |  | Credentials File |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Host Port |  | Proxy Host Port |  |  |
| deleted | Proxy Username |  | proxy-user-name |  |  |
| deleted | Proxy Password |  | proxy-user-password |  |  |

### FetchSFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Proxy Type |  | Proxy Type |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Port |  | Proxy Port |  |  |
| deleted | Http Proxy Username |  | Http Proxy Username |  |  |
| deleted | Http Proxy Password |  | Http Proxy Password |  |  |

### GenerateTableFetch

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Database Dialect Service |  | Database Dialect Service | org.apache.nifi.database.dialect.service.api.DatabaseDialectService |

### GetAwsPollyJobStatus

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Region | Region | aws-region | Region |  |

### GetAwsTextractJobStatus

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Region | Region | aws-region | Region |  |

### GetAwsTranscribeJobStatus

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Region | Region | aws-region | Region |  |

### GetAwsTranslateJobStatus

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Region | Region | aws-region | Region |  |

### GetAzureEventHub

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Number of Event Hub Partitions |  | Number of Event Hub Partitions |  |  |

### GetDynamoDB

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Access Key ID |  | Access Key |  |  |
| deleted | Secret Access Key |  | Secret Key |  |  |
| deleted | Credentials File |  | Credentials File |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Host Port |  | Proxy Host Port |  |  |
| deleted | Proxy Username |  | proxy-user-name |  |  |
| deleted | Proxy Password |  | proxy-user-password |  |  |
| added |  | Endpoint Override URL |  | Endpoint Override URL |  |

### GetFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Proxy Type |  | Proxy Type |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Port |  | Proxy Port |  |  |
| deleted | Http Proxy Username |  | Http Proxy Username |  |  |
| deleted | Http Proxy Password |  | Http Proxy Password |  |  |

### GetMongo

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Mongo URI |  | Mongo URI |  |  |
| deleted | SSL Context Service |  | ssl-context-service |  | org.apache.nifi.ssl.SSLContextService |
| deleted | Client Auth |  | ssl-client-auth |  |  |

### GetS3ObjectMetadata

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Version |  | Version |  |

### GetSFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Proxy Type |  | Proxy Type |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Port |  | Proxy Port |  |  |
| deleted | Http Proxy Username |  | Http Proxy Username |  |  |
| deleted | Http Proxy Password |  | Http Proxy Password |  |  |

### GetSQS

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Access Key ID |  | Access Key |  |  |
| deleted | Secret Access Key |  | Secret Key |  |  |
| deleted | Credentials File |  | Credentials File |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Host Port |  | Proxy Host Port |  |  |
| deleted | Proxy Username |  | proxy-user-name |  |  |
| deleted | Proxy Password |  | proxy-user-password |  |  |
| added |  | Proxy Configuration Service |  | proxy-configuration-service | org.apache.nifi.proxy.ProxyConfigurationService |

### GetWorkdayReport

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Authorization Type |  | Authorization Type |  |
| added |  | Access Token Provider |  | Access Token Provider | org.apache.nifi.oauth2.OAuth2AccessTokenProvider |

### HandleHttpRequest

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Request Header Maximum Size |  | Request Header Maximum Size |  |

### IdentifyMimeType

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Config Body |  | config-body |  |  |
| deleted | Config File |  | config-file |  |  |
| added |  | Config Strategy |  | config-strategy |  |
| added |  | Custom MIME Configuration |  | Custom MIME Configuration |  |

### InvokeHTTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | HTTP URL | HTTP URL | Remote URL | HTTP URL |  |
| rename | HTTP/2 Disabled | HTTP/2 Disabled | disable-http2 | HTTP/2 Disabled |  |
| rename | Socket Read Timeout | Socket Read Timeout | Read Timeout | Socket Read Timeout |  |
| rename | Socket Idle Timeout | Socket Idle Timeout | idle-timeout | Socket Idle Timeout |  |
| rename | Socket Idle Connections | Socket Idle Connections | max-idle-connections | Socket Idle Connections |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Port |  | Proxy Port |  |  |
| deleted | Proxy Type |  | Proxy Type |  |  |
| deleted | Proxy Username |  | invokehttp-proxy-user |  |  |
| deleted | Proxy Password |  | invokehttp-proxy-password |  |  |
| rename | Request OAuth2 Access Token Provider | Request OAuth2 Access Token Provider | oauth2-access-token-provider | Request OAuth2 Access Token Provider | org.apache.nifi.oauth2.OAuth2AccessTokenProvider |
| rename | Request Username | Request Username | Basic Authentication Username | Request Username |  |
| rename | Request Password | Request Password | Basic Authentication Password | Request Password |  |
| rename | Request Digest Authentication Enabled | Request Digest Authentication Enabled | Digest Authentication | Request Digest Authentication Enabled |  |
| rename | Request Failure Penalization Enabled | Request Failure Penalization Enabled | Penalize on "No Retry" | Request Failure Penalization Enabled |  |
| rename | Request Body Enabled | Request Body Enabled | send-message-body | Request Body Enabled |  |
| rename | Request Multipart Form-Data Name | Request Multipart Form-Data Name | form-body-form-name | Request Multipart Form-Data Name |  |
| rename | Request Multipart Form-Data Filename Enabled | Request Multipart Form-Data Filename Enabled | set-form-filename | Request Multipart Form-Data Filename Enabled |  |
| rename | Request Chunked Transfer-Encoding Enabled | Request Chunked Transfer-Encoding Enabled | Use Chunked Encoding | Request Chunked Transfer-Encoding Enabled |  |
| rename | Request Content-Encoding | Request Content-Encoding | Content-Encoding | Request Content-Encoding |  |
| rename | Request Content-Type | Request Content-Type | Content-Type | Request Content-Type |  |
| rename | Request Date Header Enabled | Request Date Header Enabled | Include Date Header | Request Date Header Enabled |  |
| rename | Request Header Attributes Pattern | Request Header Attributes Pattern | Attributes to Send | Request Header Attributes Pattern |  |
| rename | Request User-Agent | Request User-Agent | Useragent | Request User-Agent |  |
| rename | Response Body Attribute Name | Response Body Attribute Name | Put Response Body In Attribute | Response Body Attribute Name |  |
| rename | Response Body Attribute Size | Response Body Attribute Size | Max Length To Put In Attribute | Response Body Attribute Size |  |
| rename | Response Body Ignored | Response Body Ignored | ignore-response-content | Response Body Ignored |  |
| rename | Response Cache Enabled | Response Cache Enabled | use-etag | Response Cache Enabled |  |
| rename | Response Cache Size | Response Cache Size | etag-max-cache-size | Response Cache Size |  |
| rename | Response Cookie Strategy | Response Cookie Strategy | cookie-strategy | Response Cookie Strategy |  |
| rename | Response Generation Required | Response Generation Required | Always Output Response | Response Generation Required |  |
| rename | Response FlowFile Naming Strategy | Response FlowFile Naming Strategy | flow-file-naming-strategy | Response FlowFile Naming Strategy |  |
| rename | Response Header Request Attributes Enabled | Response Header Request Attributes Enabled | Add Response Headers to Request | Response Header Request Attributes Enabled |  |
| rename | Response Redirects Enabled | Response Redirects Enabled | Follow Redirects | Response Redirects Enabled |  |
| added |  | OAuth2 Access Token Refresh Strategy |  | OAuth2 Access Token Refresh Strategy |  |
| added |  | Response Header Request Attributes Prefix |  | Response Header Request Attributes Prefix |  |

### JoltTransformJSON

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Jolt Transformation DSL | Jolt Transform | jolt-transform | Jolt Transform |  |
| rename | Custom Transformation Class Name | Custom Transformation Class Name | jolt-custom-class | Custom Transformation Class Name |  |
| rename | Custom Module Directory | Custom Module Directory | jolt-custom-modules | Custom Module Directory |  |
| rename | Jolt Specification | Jolt Specification | jolt-spec | Jolt Specification |  |
| rename | Pretty Print | Pretty Print | pretty_print | Pretty Print |  |
| added |  | JSON Source |  | JSON Source |  |
| added |  | JSON Source Attribute |  | JSON Source Attribute |  |

### JoltTransformRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Jolt Transformation DSL | Jolt Transform | jolt-record-transform | Jolt Transform |  |
| rename | Custom Transformation Class Name | Custom Transformation Class Name | jolt-record-custom-class | Custom Transformation Class Name |  |
| rename | Custom Module Directory | Custom Module Directory | jolt-record-custom-modules | Custom Module Directory |  |
| rename | Jolt Specification | Jolt Specification | jolt-record-spec | Jolt Specification |  |
| rename | Transform Cache Size | Transform Cache Size | jolt-record-transform-cache-size | Transform Cache Size |  |

### JsonQueryElasticsearch

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Max JSON Field String Length |  | Max JSON Field String Length |  |

### ListFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Distributed Cache Service |  | Distributed Cache Service |  | org.apache.nifi.distributed.cache.client.DistributedMapCacheClient |
| deleted | Proxy Type |  | Proxy Type |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Port |  | Proxy Port |  |  |
| deleted | Http Proxy Username |  | Http Proxy Username |  |  |
| deleted | Http Proxy Password |  | Http Proxy Password |  |  |

### ListGCSBucket

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Proxy host |  | gcp-proxy-host |  |  |
| deleted | Proxy port |  | gcp-proxy-port |  |  |
| deleted | HTTP Proxy Username |  | gcp-proxy-user-name |  |  |
| deleted | HTTP Proxy Password |  | gcp-proxy-user-password |  |  |

### ListGoogleDrive

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Connect Timeout |  | connect-timeout |  |
| added |  | Read Timeout |  | read-timeout |  |

### ListS3

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Access Key ID |  | Access Key |  |  |
| deleted | Secret Access Key |  | Secret Key |  |  |
| deleted | Credentials File |  | Credentials File |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Host Port |  | Proxy Host Port |  |  |
| deleted | Proxy Username |  | proxy-user-name |  |  |
| deleted | Proxy Password |  | proxy-user-password |  |  |

### ListSFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Distributed Cache Service |  | Distributed Cache Service |  | org.apache.nifi.distributed.cache.client.DistributedMapCacheClient |
| deleted | Remote Poll Batch Size |  | Remote Poll Batch Size |  |  |
| deleted | Proxy Type |  | Proxy Type |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Port |  | Proxy Port |  |  |
| deleted | Http Proxy Username |  | Http Proxy Username |  |  |
| deleted | Http Proxy Password |  | Http Proxy Password |  |  |

### ListSmb

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Initial Listing Strategy |  | initial-listing-strategy |  |
| added |  | Initial Listing Timestamp |  | initial-listing-timestamp |  |
| added |  | File Filter |  | file-filter |  |
| added |  | Path Filter |  | path-filter |  |

### ListenFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Bind Address | Address | bind-address | Address |  |
| rename | Listening Port | Port | listening-port | Port |  |
| rename | Username | Username | username | Username |  |
| rename | Password | Password | password | Password |  |
| rename | SSL Context Service | SSL Context Service | ssl-context-service | SSL Context Service | org.apache.nifi.ssl.SSLContextProvider |

### ListenHTTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Max Data to Receive per Second |  | Max Data to Receive per Second |  |  |
| added |  | Request Header Maximum Size |  | Request Header Maximum Size |  |

### ListenTCP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Max Number of Receiving Message Handler Threads |  | max-receiving-threads |  |  |

### LookupRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Root Record Path |  | Root Record Path |  |

### MergeContent

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Bin Termination Check |  | Bin Termination Check |  |
| added |  | FlowFile Insertion Strategy |  | FlowFile Insertion Strategy |  |

### PackageFlowFile

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Maximum Batch Content Size |  | Maximum Batch Content Size |  |

### PaginatedJsonQueryElasticsearch

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Max JSON Field String Length |  | Max JSON Field String Length |  |

### PublishAMQP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | User Name | Username | User Name | Username |  |
| rename | SSL Context Service | SSL Context Service | ssl-context-service | SSL Context Service | org.apache.nifi.ssl.SSLContextProvider |
| rename | Use Client Certificate Authentication | Client Certificate Authentication Enabled | cert-authentication | Client Certificate Authentication Enabled |  |
| deleted | Client Auth |  | ssl-client-auth |  |  |
| added |  | Headers Source |  | Headers Source |  |
| added |  | Headers Pattern |  | Headers Pattern |  |

### PublishJMS

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Session Cache Size |  | Session Cache size |  |  |
| added |  | Maximum Batch Size |  | Maximum Batch Size |  |

### PublishSlack

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Methods Endpoint Url Prefix |  | Methods Endpoint Url Prefix |  |

### PutBigQuery

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Proxy Configuration Service |  | proxy-configuration-service | org.apache.nifi.proxy.ProxyConfigurationService |

### PutCloudWatchMetric

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Access Key ID |  | Access Key |  |  |
| deleted | Secret Access Key |  | Secret Key |  |  |
| deleted | Credentials File |  | Credentials File |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Host Port |  | Proxy Host Port |  |  |
| deleted | Proxy Username |  | proxy-user-name |  |  |
| deleted | Proxy Password |  | proxy-user-password |  |  |
| added |  | Proxy Configuration Service |  | proxy-configuration-service | org.apache.nifi.proxy.ProxyConfigurationService |

### PutDatabaseRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Database Dialect Service |  | Database Dialect Service | org.apache.nifi.database.dialect.service.api.DatabaseDialectService |
| added |  | Column Name Translation Strategy |  | Column Name Translation Strategy |  |
| added |  | Column Name Translation Pattern |  | Column Name Translation Pattern |  |
| added |  | Delete Keys |  | Delete Keys |  |

### PutDynamoDB

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Access Key ID |  | Access Key |  |  |
| deleted | Secret Access Key |  | Secret Key |  |  |
| deleted | Credentials File |  | Credentials File |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Host Port |  | Proxy Host Port |  |  |
| deleted | Proxy Username |  | proxy-user-name |  |  |
| deleted | Proxy Password |  | proxy-user-password |  |  |
| added |  | Endpoint Override URL |  | Endpoint Override URL |  |

### PutDynamoDBRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Endpoint Override URL |  | Endpoint Override URL |  |

### PutElasticsearchJson

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Output Error Documents |  | put-es-json-error-documents |  |  |
| rename | Treat "Not Found" as Success | Treat "Not Found" as Success | put-es-json-not_found-is-error | put-es-not_found-is-error |  |
| added |  | Max JSON Field String Length |  | Max JSON Field String Length |  |

### PutElasticsearchRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Treat "Not Found" as Success | Treat "Not Found" as Success | put-es-record-not_found-is-error | put-es-not_found-is-error |  |
| added |  | Max JSON Field String Length |  | Max JSON Field String Length |  |

### PutEmail

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Reply-To |  | Reply-To |  |

### PutFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Proxy Type |  | Proxy Type |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Port |  | Proxy Port |  |  |
| deleted | Http Proxy Username |  | Http Proxy Username |  |  |
| deleted | Http Proxy Password |  | Http Proxy Password |  |  |

### PutGCSObject

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Proxy host |  | gcp-proxy-host |  |  |
| deleted | Proxy port |  | gcp-proxy-port |  |  |
| deleted | HTTP Proxy Username |  | gcp-proxy-user-name |  |  |
| deleted | HTTP Proxy Password |  | gcp-proxy-user-password |  |  |
| deleted | MD5 Hash |  | gcs-object-md5 |  |  |
| added |  | Resource Transfer Source |  | Resource Transfer Source |  |
| added |  | File Resource Service |  | File Resource Service | org.apache.nifi.fileresource.service.api.FileResourceService |

### PutGoogleDrive

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Connect Timeout |  | connect-timeout |  |
| added |  | Read Timeout |  | read-timeout |  |

### PutKinesisFirehose

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Access Key ID |  | Access Key |  |  |
| deleted | Secret Access Key |  | Secret Key |  |  |
| deleted | Credentials File |  | Credentials File |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Host Port |  | Proxy Host Port |  |  |
| deleted | Proxy Username |  | proxy-user-name |  |  |
| deleted | Proxy Password |  | proxy-user-password |  |  |

### PutKinesisStream

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Access Key ID |  | Access Key |  |  |
| deleted | Secret Access Key |  | Secret Key |  |  |
| deleted | Credentials File |  | Credentials File |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Host Port |  | Proxy Host Port |  |  |
| deleted | Proxy Username |  | proxy-user-name |  |  |
| deleted | Proxy Password |  | proxy-user-password |  |  |

### PutLambda

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Access Key ID |  | Access Key |  |  |
| deleted | Secret Access Key |  | Secret Key |  |  |
| deleted | Credentials File |  | Credentials File |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Host Port |  | Proxy Host Port |  |  |
| deleted | Proxy Username |  | proxy-user-name |  |  |
| deleted | Proxy Password |  | proxy-user-password |  |  |

### PutMongo

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Mongo URI |  | Mongo URI |  |  |
| deleted | SSL Context Service |  | ssl-context-service |  | org.apache.nifi.ssl.SSLContextService |
| deleted | Client Auth |  | ssl-client-auth |  |  |
| deleted | Write Concern |  | Write Concern |  |  |
| added |  | Update Method |  | Update Method |  |

### PutMongoRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Mongo URI |  | Mongo URI |  |  |
| deleted | SSL Context Service |  | ssl-context-service |  | org.apache.nifi.ssl.SSLContextService |
| deleted | Client Auth |  | ssl-client-auth |  |  |
| deleted | Write Concern |  | Write Concern |  |  |

### PutS3Object

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Access Key ID |  | Access Key |  |  |
| deleted | Secret Access Key |  | Secret Key |  |  |
| deleted | Credentials File |  | Credentials File |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Host Port |  | Proxy Host Port |  |  |
| deleted | Proxy Username |  | proxy-user-name |  |  |
| deleted | Proxy Password |  | proxy-user-password |  |  |
| added |  | Resource Transfer Source |  | Resource Transfer Source |  |
| added |  | File Resource Service |  | File Resource Service | org.apache.nifi.fileresource.service.api.FileResourceService |

### PutSFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Proxy Type |  | Proxy Type |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Port |  | Proxy Port |  |  |
| deleted | Http Proxy Username |  | Http Proxy Username |  |  |
| deleted | Http Proxy Password |  | Http Proxy Password |  |  |

### PutSNS

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Access Key ID |  | Access Key |  |  |
| deleted | Secret Access Key |  | Secret Key |  |  |
| deleted | Credentials File |  | Credentials File |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Host Port |  | Proxy Host Port |  |  |
| deleted | Proxy Username |  | proxy-user-name |  |  |
| deleted | Proxy Password |  | proxy-user-password |  |  |
| added |  | Proxy Configuration Service |  | proxy-configuration-service | org.apache.nifi.proxy.ProxyConfigurationService |

### PutSQS

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Access Key ID |  | Access Key |  |  |
| deleted | Secret Access Key |  | Secret Key |  |  |
| deleted | Credentials File |  | Credentials File |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Host Port |  | Proxy Host Port |  |  |
| deleted | Proxy Username |  | proxy-user-name |  |  |
| deleted | Proxy Password |  | proxy-user-password |  |  |
| added |  | Proxy Configuration Service |  | proxy-configuration-service | org.apache.nifi.proxy.ProxyConfigurationService |

### QueryAirtableTable

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Personal Access Token | Personal Access Token | api-key | pat |  |

### QueryDatabaseTable

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Database Dialect Service |  | Database Dialect Service | org.apache.nifi.database.dialect.service.api.DatabaseDialectService |

### QueryDatabaseTableRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Database Dialect Service |  | Database Dialect Service | org.apache.nifi.database.dialect.service.api.DatabaseDialectService |

### QueryRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Cache Schema |  | cache-schema |  |  |

### QuerySalesforceObject

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Include Deleted Records |  | include-deleted-records |  |

### RemoveRecordField

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |

### RunMongoAggregation

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Mongo URI |  | Mongo URI |  |  |
| deleted | SSL Context Service |  | ssl-context-service |  | org.apache.nifi.ssl.SSLContextService |
| deleted | Client Auth |  | ssl-client-auth |  |  |

### SearchElasticsearch

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Restart On Finish? |  | restart-on-finish |  |
| added |  | Max JSON Field String Length |  | Max JSON Field String Length |  |

### SignContentPGP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Compression Algorithm |  | compression-algorithm |  |  |

### StartAwsPollyJob

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Region | Region | aws-region | Region |  |

### StartAwsTextractJob

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Region | Region | aws-region | Region |  |

### StartAwsTranscribeJob

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Region | Region | aws-region | Region |  |

### StartAwsTranslateJob

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Region | Region | aws-region | Region |  |

### TagS3Object

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Version ID | Version | version | Version |  |
| deleted | Access Key ID |  | Access Key |  |  |
| deleted | Secret Access Key |  | Secret Key |  |  |
| deleted | Credentials File |  | Credentials File |  |  |
| deleted | Proxy Host |  | Proxy Host |  |  |
| deleted | Proxy Host Port |  | Proxy Host Port |  |  |
| deleted | Proxy Username |  | proxy-user-name |  |  |
| deleted | Proxy Password |  | proxy-user-password |  |  |

### UnpackContent

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Filename Character Set |  | Filename Character Set |  |

### UpdateByQueryElasticsearch

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Max JSON Field String Length |  | Max JSON Field String Length |  |

### UpdateDatabaseTable

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Database Dialect Service |  | Database Dialect Service | org.apache.nifi.database.dialect.service.api.DatabaseDialectService |
| added |  | Column Name Translation Strategy |  | Column Name Translation Strategy |  |
| added |  | Column Name Translation Pattern |  | Column Name Translation Pattern |  |

### UpdateRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Replacement Value Strategy | Replacement Value Strategy | replacement-value-strategy | Replacement Value Strategy |  |

### ValidateCsv

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | CSV Source Attribute |  | CSV Source Attribute |  |

### ValidateJson

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Max String Length |  | Max String Length |  |

### ValidateRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Schema Branch |  | schema-branch |  |
| added |  | Schema Version |  | schema-version |  |

## Controller Services

### ADLSCredentialsControllerService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Use Azure Managed Identity |  | storage-use-managed-identity |  |  |
| added |  | Credentials Type |  | credentials-type |  |

### AWSCredentialsProviderControllerService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Assume Role Proxy Host |  | assume-role-proxy-host |  |  |
| deleted | Assume Role Proxy Port |  | assume-role-proxy-port |  |  |
| added |  | Assume Role Proxy Configuration Service |  | assume-role-proxy-configuration-service | org.apache.nifi.proxy.ProxyConfigurationService |

### AmazonGlueSchemaRegistry

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Schema Registry Name | Schema Registry Name | schema-registry-name | Schema Registry Name |  |
| rename | Region | Region | region | Region |  |
| rename | Communications Timeout | Communications Timeout | communications-timeout | Communications Timeout |  |
| rename | Cache Size | Cache Size | cache-size | Cache Size |  |
| rename | Cache Expiration | Cache Expiration | cache-expiration | Cache Expiration |  |
| rename | AWS Credentials Provider Service | AWS Credentials Provider Service | aws-credentials-provider-service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.service.AWSCredentialsProviderService |
| rename | SSL Context Service | SSL Context Service | ssl-context-service | SSL Context Service | org.apache.nifi.ssl.SSLContextProvider |

### AvroReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Schema Reference Reader |  | schema-reference-reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |

### AvroRecordSetWriter

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Schema Protocol Version |  | schema-protocol-version |  |  |
| added |  | Schema Reference Writer |  | Schema Reference Writer | org.apache.nifi.schemaregistry.services.SchemaReferenceWriter |
| added |  | Schema Reference Reader |  | schema-reference-reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |

### CEFReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Schema Reference Reader |  | schema-reference-reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |

### CSVReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Schema Reference Reader |  | schema-reference-reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |

### CSVRecordSetWriter

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Schema Protocol Version |  | schema-protocol-version |  |  |
| added |  | Schema Reference Writer |  | Schema Reference Writer | org.apache.nifi.schemaregistry.services.SchemaReferenceWriter |
| added |  | Schema Reference Reader |  | schema-reference-reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |
| added |  | CSV Writer |  | csv-writer |  |

### DBCPConnectionPool

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Kerberos Credentials Service |  | kerberos-credentials-service |  | org.apache.nifi.kerberos.KerberosCredentialsService |
| deleted | Kerberos Principal |  | kerberos-principal |  |  |
| deleted | Kerberos Password |  | kerberos-password |  |  |

### ElasticSearchClientServiceImpl

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Retry timeout |  | el-cs-retry-timeout |  |  |
| added |  | JWT Shared Secret |  | jwt-shared-secret |  |
| added |  | OAuth2 Access Token Provider |  | el-cs-oauth2-token-provider | org.apache.nifi.oauth2.OAuth2AccessTokenProvider |
| added |  | Run As User |  | el-cs-run-as-user |  |

### ExcelReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Schema Reference Reader |  | schema-reference-reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |
| added |  | Input File Type |  | Input File Type |  |
| added |  | Row Evaluation Strategy |  | Row Evaluation Strategy |  |

### GCPCredentialsControllerService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Delegation Strategy |  | Delegation Strategy |  |
| added |  | Delegation User |  | Delegation User |  |

### GrokReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Schema Reference Reader |  | schema-reference-reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |

### JettyWebSocketClient

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Input Buffer Size | Input Buffer Size | input-buffer-size | Input Buffer Size |  |
| rename | Max Text Message Size | Max Text Message Size | max-text-message-size | Max Text Message Size |  |
| rename | Max Binary Message Size | Max Binary Message Size | max-binary-message-size | Max Binary Message Size |  |
| rename | WebSocket URI | WebSocket URI | websocket-uri | WebSocket URI |  |
| rename | SSL Context Service | SSL Context Service | ssl-context-service | SSL Context Service | org.apache.nifi.ssl.SSLContextProvider |
| rename | Connection Timeout | Connection Timeout | connection-timeout | Connection Timeout |  |
| rename | Connection Attempt Count | Connection Attempt Count | connection-attempt-timeout | Connection Attempt Count |  |
| rename | Session Maintenance Interval | Session Maintenance Interval | session-maintenance-interval | Session Maintenance Interval |  |
| rename | User Name | Username | user-name | Username |  |
| rename | User Password | Password | user-password | Password |  |
| rename | Authentication Header Charset | Authentication Header Charset | authentication-charset | Authentication Header Charset |  |
| rename | Custom Authorization | Custom Authorization | custom-authorization | Custom Authorization |  |
| rename | HTTP Proxy Host | HTTP Proxy Host | proxy-host | HTTP Proxy Host |  |
| rename | HTTP Proxy Port | HTTP Proxy Port | proxy-port | HTTP Proxy Port |  |

### JettyWebSocketServer

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Input Buffer Size | Input Buffer Size | input-buffer-size | Input Buffer Size |  |
| rename | Max Text Message Size | Max Text Message Size | max-text-message-size | Max Text Message Size |  |
| rename | Max Binary Message Size | Max Binary Message Size | max-binary-message-size | Max Binary Message Size |  |
| rename | Listen Port | Port | listen-port | Port |  |
| rename | SSL Context Service | SSL Context Service | ssl-context-service | SSL Context Service | org.apache.nifi.ssl.SSLContextProvider |
| rename | SSL Client Authentication | Client Authentication | client-authentication | Client Authentication |  |
| rename | Enable Basic Authentication | Basic Authentication Enabled | basic-auth | Basic Authentication Enabled |  |
| rename | Basic Authentication Path Spec | Basic Authentication Path Spec | auth-path-spec | Basic Authentication Path Spec |  |
| rename | Basic Authentication Roles | Basic Authentication Roles | auth-roles | Basic Authentication Roles |  |
| rename | Login Service | Login Service | login-service | Login Service |  |

### JsonConfigBasedBoxClientService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | App Actor |  | App Actor |  |
| added |  | Connect Timeout |  | Connect Timeout |  |
| added |  | Read Timeout |  | Read Timeout |  |

### JsonPathReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Schema Reference Reader |  | schema-reference-reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |

### JsonRecordSetWriter

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Schema Protocol Version |  | schema-protocol-version |  |  |
| added |  | Schema Reference Writer |  | Schema Reference Writer | org.apache.nifi.schemaregistry.services.SchemaReferenceWriter |
| added |  | Schema Reference Reader |  | schema-reference-reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |

### JsonTreeReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Schema Reference Reader |  | schema-reference-reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |

### MongoDBControllerService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Mongo URI | Mongo URI | mongo-uri | Mongo URI |  |
| rename | SSL Context Service | SSL Context Service | ssl-context-service | SSL Context Service | org.apache.nifi.ssl.SSLContextProvider |
| deleted | Client Auth |  | ssl-client-auth |  |  |
| added |  | Write Concern |  | Write Concern |  |

### ProtobufReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Schema Reference Reader |  | schema-reference-reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |

### RestLookupService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Response Handling Strategy |  | rest-lookup-response-handling-strategy |  |
| added |  | Authentication Strategy |  | rest-lookup-authentication-strategy |  |
| added |  | OAuth2 Access Token Provider |  | rest-lookup-oauth2-access-token-provider | org.apache.nifi.oauth2.OAuth2AccessTokenProvider |

### SiteToSiteReportingRecordSink

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | HTTP Proxy hostname |  | s2s-http-proxy-hostname |  |  |
| deleted | HTTP Proxy port |  | s2s-http-proxy-port |  |  |
| deleted | HTTP Proxy username |  | s2s-http-proxy-username |  |  |
| deleted | HTTP Proxy password |  | s2s-http-proxy-password |  |  |
| added |  | Proxy Configuration Service |  | proxy-configuration-service | org.apache.nifi.proxy.ProxyConfigurationService |

### StandardOauth2AccessTokenProvider

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Authorization Server URL | Authorization Server URL | authorization-server-url | Authorization Server URL |  |
| rename | Client Authentication Strategy | Client Authentication Strategy | client-authentication-strategy | Client Authentication Strategy |  |
| rename | Grant Type | Grant Type | grant-type | Grant Type |  |
| rename | Username | Username | service-user-name | Username |  |
| rename | Password | Password | service-password | Password |  |
| rename | Refresh Token | Refresh Token | refresh-token | Refresh Token |  |
| rename | Client ID | Client ID | client-id | Client ID |  |
| rename | Client secret | Client secret | client-secret | Client secret |  |
| rename | Scope | Scope | scope | Scope |  |
| rename | Resource | Resource | resource | Resource |  |
| rename | Audience | Audience | audience | Audience |  |
| rename | Refresh Window | Refresh Window | refresh-window | Refresh Window |  |
| rename | SSL Context Service | SSL Context Service | ssl-context-service | SSL Context Service | org.apache.nifi.ssl.SSLContextProvider |

### StandardWebClientServiceProvider

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Connect Timeout | Connect Timeout | connect-timeout | Connect Timeout |  |
| rename | Read Timeout | Read Timeout | read-timeout | Read Timeout |  |
| rename | Write Timeout | Write Timeout | write-timeout | Write Timeout |  |
| rename | Redirect Handling Strategy | Redirect Handling Strategy | redirect-handling-strategy | Redirect Handling Strategy |  |
| rename | SSL Context Service | SSL Context Service | ssl-context-service | SSL Context Service | org.apache.nifi.ssl.SSLContextProvider |

### XMLReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Schema Reference Reader |  | schema-reference-reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |

### XMLRecordSetWriter

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Schema Protocol Version |  | schema-protocol-version |  |  |
| added |  | Schema Reference Writer |  | Schema Reference Writer | org.apache.nifi.schemaregistry.services.SchemaReferenceWriter |
| added |  | Schema Reference Reader |  | schema-reference-reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |

### YamlTreeReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Schema Reference Reader |  | schema-reference-reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |

## Reporting Tasks

### SiteToSiteBulletinReportingTask

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | HTTP Proxy hostname |  | s2s-http-proxy-hostname |  |  |
| deleted | HTTP Proxy port |  | s2s-http-proxy-port |  |  |
| deleted | HTTP Proxy username |  | s2s-http-proxy-username |  |  |
| deleted | HTTP Proxy password |  | s2s-http-proxy-password |  |  |
| added |  | Proxy Configuration Service |  | proxy-configuration-service | org.apache.nifi.proxy.ProxyConfigurationService |

### SiteToSiteMetricsReportingTask

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | HTTP Proxy hostname |  | s2s-http-proxy-hostname |  |  |
| deleted | HTTP Proxy port |  | s2s-http-proxy-port |  |  |
| deleted | HTTP Proxy username |  | s2s-http-proxy-username |  |  |
| deleted | HTTP Proxy password |  | s2s-http-proxy-password |  |  |
| added |  | Proxy Configuration Service |  | proxy-configuration-service | org.apache.nifi.proxy.ProxyConfigurationService |

### SiteToSiteProvenanceReportingTask

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | HTTP Proxy hostname |  | s2s-http-proxy-hostname |  |  |
| deleted | HTTP Proxy port |  | s2s-http-proxy-port |  |  |
| deleted | HTTP Proxy username |  | s2s-http-proxy-username |  |  |
| deleted | HTTP Proxy password |  | s2s-http-proxy-password |  |  |
| added |  | Proxy Configuration Service |  | proxy-configuration-service | org.apache.nifi.proxy.ProxyConfigurationService |

### SiteToSiteStatusReportingTask

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | HTTP Proxy hostname |  | s2s-http-proxy-hostname |  |  |
| deleted | HTTP Proxy port |  | s2s-http-proxy-port |  |  |
| deleted | HTTP Proxy username |  | s2s-http-proxy-username |  |  |
| deleted | HTTP Proxy password |  | s2s-http-proxy-password |  |  |
| added |  | Proxy Configuration Service |  | proxy-configuration-service | org.apache.nifi.proxy.ProxyConfigurationService |

