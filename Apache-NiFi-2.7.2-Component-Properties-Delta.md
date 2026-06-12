# Apache NiFi 2.7.2 Component Properties Delta

## Summary

| Metric | Count |
|--------|------:|
| Total changes | 1692 |
| Renamed properties | 1240 |
| Deleted properties | 56 |
| Added properties | 51 |
| Renamed controller service references | 335 |
| Deleted controller service references | 1 |
| Added controller service references | 9 |
| Affected components | 302 |

### Changes by Component Type

| Component Type | Renamed | Deleted | Added | CS Ref Renamed | CS Ref Deleted | CS Ref Added | Total |
|----------------|--------:|--------:|------:|---------------:|---------------:|-------------:|------:|
| Processors | 889 | 49 | 38 | 247 | 1 | 4 | 1228 |
| Controller Services | 329 | 7 | 13 | 80 | 0 | 5 | 434 |
| Reporting Tasks | 22 | 0 | 0 | 8 | 0 | 0 | 30 |

## Processors

### AttributeRollingWindow

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Value to track | Value to Track | Value to track | Value to Track |  |
| rename | Time window | Time Window | Time window | Time Window |  |
| rename | Sub-window length | Subwindow Length | Sub-window length | Subwindow Length |  |

### AttributesToCSV

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Attribute List | Attribute List | attribute-list | Attribute List |  |
| rename | Attributes Regular Expression | Attributes Regular Expression | attributes-regex | Attributes Regular Expression |  |
| rename | Destination | Destination | destination | Destination |  |
| rename | Include Core Attributes | Include Core Attributes | include-core-attributes | Include Core Attributes |  |
| rename | Null Value | Null Value | null-value | Null Value |  |
| rename | Include Schema | Include Schema | include-schema | Include Schema |  |

### AttributesToJSON

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Attributes Regular Expression | Attributes Regular Expression | attributes-to-json-regex | Attributes Regular Expression |  |

### CalculateRecordStats

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Reader | Record Reader | record-stats-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | record-stats-limit | Record Stats Limit | record-stats-limit | Record Stats Limit |  |

### CaptureChangeMySQL

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | MySQL Nodes | MySQL Nodes | capture-change-mysql-hosts | MySQL Nodes |  |
| rename | MySQL Driver Class Name | MySQL Driver Class Name | capture-change-mysql-driver-class | MySQL Driver Class Name |  |
| rename | MySQL Driver Location(s) | MySQL Driver Locations | capture-change-mysql-driver-locations | MySQL Driver Locations |  |
| rename | Username | Username | capture-change-mysql-username | Username |  |
| rename | Password | Password | capture-change-mysql-password | Password |  |
| rename | Event Processing Strategy | Event Processing Strategy | events-per-flowfile-strategy | Event Processing Strategy |  |
| rename | Events Per FlowFile | Events Per FlowFile | number-of-events-per-flowfile | Events Per FlowFile |  |
| rename | Server ID | Server ID | capture-change-mysql-server-id | Server ID |  |
| rename | Database/Schema Name Pattern | Database/Schema Name Pattern | capture-change-mysql-db-name-pattern | Database/Schema Name Pattern |  |
| rename | Table Name Pattern | Table Name Pattern | capture-change-mysql-name-pattern | Table Name Pattern |  |
| rename | Max Wait Time | Max Wait Time | capture-change-mysql-max-wait-time | Max Wait Time |  |
| deleted | Distributed Map Cache Client - unused |  | capture-change-mysql-dist-map-cache-client |  | org.apache.nifi.distributed.cache.client.DistributedMapCacheClient |
| rename | Retrieve All Records | Retrieve All Records | capture-change-mysql-retrieve-all-records | Retrieve All Records |  |
| rename | Include Begin/Commit Events | Include Begin/Commit Events | capture-change-mysql-include-begin-commit | Include Begin/Commit Events |  |
| rename | Include DDL Events | Include DDL Events | capture-change-mysql-include-ddl-events | Include DDL Events |  |
| rename | Initial Sequence ID | Initial Sequence ID | capture-change-mysql-init-seq-id | Initial Sequence ID |  |
| rename | Initial Binlog Filename | Initial Binlog Filename | capture-change-mysql-init-binlog-filename | Initial Binlog Filename |  |
| rename | Initial Binlog Position | Initial Binlog Position | capture-change-mysql-init-binlog-position | Initial Binlog Position |  |
| rename | Use Binlog GTID | Use Binlog GTID | capture-change-mysql-use-gtid | Use Binlog GTID |  |
| rename | Initial Binlog GTID | Initial Binlog GTID | capture-change-mysql-init-gtid | Initial Binlog GTID |  |

### ConnectWebSocket

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | WebSocket Client ControllerService | WebSocket Client Controller Service | websocket-client-controller-service | WebSocket Client Controller Service | org.apache.nifi.websocket.WebSocketClientService |
| rename | WebSocket Client Id | WebSocket Client Id | websocket-client-id | WebSocket Client Id |  |

### ConsumeAzureEventHub

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Use Azure Managed Identity |  | Use Azure Managed Identity |  |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Authentication Strategy |  | Authentication Strategy |  |
| added |  | Event Hubs Access Token Provider |  | Event Hubs Access Token Provider | org.apache.nifi.oauth2.OAuth2AccessTokenProvider |
| added |  | Blob Storage Authentication Strategy |  | Blob Storage Authentication Strategy |  |
| added |  | Storage Access Token Provider |  | Storage Access Token Provider | org.apache.nifi.oauth2.OAuth2AccessTokenProvider |

### ConsumeBoxEnterpriseEvents

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Box Client Service | Box Client Service | box-client-service | Box Client Service | org.apache.nifi.box.controllerservices.BoxClientService |

### ConsumeBoxEvents

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Box Client Service | Box Client Service | box-client-service | Box Client Service | org.apache.nifi.box.controllerservices.BoxClientService |

### ConsumeElasticsearch

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Range Query Field | Range Query Field | es-rest-range-field | Range Query Field |  |
| rename | Sort Order | Sort Order | es-rest-sort-order | Sort Order |  |
| rename | Initial Value | Initial Value | es-rest-range-initial-value | Initial Value |  |
| rename | Initial Value Date Format | Initial Value Date Format | es-rest-range-format | Initial Value Date Format |  |
| rename | Initial Value Date Time Zone | Initial Value Date Time Zone | es-rest-range-time-zone | Initial Value Date Time Zone |  |
| rename | Additional Filters | Additional Filters | es-rest-additional-filters | Additional Filters |  |
| rename | Size | Size | es-rest-size | Size |  |
| rename | Sort | Sort | es-rest-query-sort | Sort |  |
| rename | Aggregations | Aggregations | es-rest-query-aggs | Aggregations |  |
| rename | Fields | Fields | es-rest-query-fields | Fields |  |
| rename | Script Fields | Script Fields | es-rest-query-script-fields | Script Fields |  |
| rename | Query Attribute | Query Attribute | el-query-attribute | Query Attribute |  |
| rename | Index | Index | el-rest-fetch-index | Index |  |
| rename | Type | Type | el-rest-type | Type |  |
| rename | Client Service | Client Service | el-rest-client-service | Client Service | org.apache.nifi.elasticsearch.ElasticSearchClientService |
| rename | Search Results Split | Search Results Split | el-rest-split-up-hits | Search Results Split |  |
| rename | Search Results Format | Search Results Format | el-rest-format-hits | Search Results Format |  |
| rename | Aggregation Results Split | Aggregation Results Split | el-rest-split-up-aggregations | Aggregation Results Split |  |
| rename | Aggregation Results Format | Aggregation Results Format | el-rest-format-aggregations | Aggregation Results Format |  |
| rename | Output No Hits | Output No Hits | el-rest-output-no-hits | Output No Hits |  |
| rename | Pagination Type | Pagination Type | el-rest-pagination-type | Pagination Type |  |
| rename | Pagination Keep Alive | Pagination Keep Alive | el-rest-pagination-keep-alive | Pagination Keep Alive |  |

### ConsumeGCPubSub

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Project ID | Project ID | gcp-project-id | Project ID |  |
| rename | Subscription | Subscription | gcp-pubsub-subscription | Subscription |  |
| rename | Batch Size Threshold | Batch Size Threshold | gcp-pubsub-publish-batch-size | Batch Size Threshold |  |
| rename | API Endpoint | API Endpoint | api-endpoint | API Endpoint |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### ConsumeIMAP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Host Name | Host Name | host | Host Name |  |
| rename | Port | Port | port | Port |  |
| rename | Authorization Mode | Authorization Mode | authorization-mode | Authorization Mode |  |
| rename | OAuth2 Access Token Provider | OAuth2 Access Token Provider | oauth2-access-token-provider | OAuth2 Access Token Provider | org.apache.nifi.oauth2.OAuth2AccessTokenProvider |
| rename | User Name | User Name | user | User Name |  |
| rename | Password | Password | password | Password |  |
| rename | Folder | Folder | folder | Folder |  |
| rename | Fetch Size | Fetch Size | fetch.size | Fetch Size |  |
| rename | Delete Messages | Delete Messages | delete.messages | Delete Messages |  |
| rename | Connection timeout | Connection Timeout | connection.timeout | Connection Timeout |  |

### ConsumeJMS

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Character Set | Character Set | character-set | Character Set |  |
| rename | Durable Subscription | Durable Subscription | Durable subscription | Durable Subscription |  |
| rename | Shared Subscription | Shared Subscription | Shared subscription | Shared Subscription |  |
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Output Strategy | Output Strategy | output-strategy | Output Strategy |  |
| rename | JNDI Initial Context Factory Class | JNDI Initial Context Factory Class | java.naming.factory.initial | JNDI Initial Context Factory Class |  |
| rename | JNDI Provider URL | JNDI Provider URL | java.naming.provider.url | JNDI Provider URL |  |
| rename | JNDI Name of the Connection Factory | JNDI Name of the Connection Factory | connection.factory.name | JNDI Name of the Connection Factory |  |
| rename | JNDI / JMS Client Libraries | JNDI / JMS Client Libraries | naming.factory.libraries | JNDI / JMS Client Libraries |  |
| rename | JNDI Principal | JNDI Principal | java.naming.security.principal | JNDI Principal |  |
| rename | JNDI Credentials | JNDI Credentials | java.naming.security.credentials | JNDI Credentials |  |
| rename | JMS Connection Factory Implementation Class | JMS Connection Factory Implementation Class | cf | JMS Connection Factory Implementation Class |  |
| rename | JMS Client Libraries | JMS Client Libraries | cflib | JMS Client Libraries |  |
| rename | JMS Broker URI | JMS Broker URI | broker | JMS Broker URI |  |
| rename | JMS SSL Context Service | JMS SSL Context Service | SSL Context Service | JMS SSL Context Service | org.apache.nifi.ssl.SSLContextService |

### ConsumeKinesisStream

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### ConsumeMQTT

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Session state | Session State | Session state | Session State |  |
| rename | Quality of Service (QoS) | Quality of Service | Quality of Service(QoS) | Quality of Service |  |
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Add attributes as fields | Add Attributes as Fields | add-attributes-as-fields | Add Attributes as Fields |  |
| rename | Message Demarcator | Message Demarcator | message-demarcator | Message Demarcator |  |
| rename | Connection Timeout (seconds) | Connection Timeout | Connection Timeout (seconds) | Connection Timeout |  |
| rename | Keep Alive Interval (seconds) | Keep Alive | Keep Alive Interval (seconds) | Keep Alive |  |

### ConsumePOP3

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Host Name | Host Name | host | Host Name |  |
| rename | Port | Port | port | Port |  |
| rename | Authorization Mode | Authorization Mode | authorization-mode | Authorization Mode |  |
| rename | OAuth2 Access Token Provider | OAuth2 Access Token Provider | oauth2-access-token-provider | OAuth2 Access Token Provider | org.apache.nifi.oauth2.OAuth2AccessTokenProvider |
| rename | User Name | User Name | user | User Name |  |
| rename | Password | Password | password | Password |  |
| rename | Folder | Folder | folder | Folder |  |
| rename | Fetch Size | Fetch Size | fetch.size | Fetch Size |  |
| rename | Delete Messages | Delete Messages | delete.messages | Delete Messages |  |
| rename | Connection timeout | Connection Timeout | connection.timeout | Connection Timeout |  |

### ConsumeTwitter

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Stream Endpoint | Stream Endpoint | stream-endpoint | Stream Endpoint |  |
| rename | Base Path | Base Path | base-path | Base Path |  |
| rename | Bearer Token | Bearer Token | bearer-token | Bearer Token |  |
| rename | Queue Size | Queue Size | queue-size | Queue Size |  |
| rename | Batch Size | Batch Size | batch-size | Batch Size |  |
| rename | Backoff Attempts | Backoff Attempts | backoff-attempts | Backoff Attempts |  |
| rename | Backoff Time | Backoff Time | backoff-time | Backoff Time |  |
| rename | Maximum Backoff Time | Maximum Backoff Time | maximum-backoff-time | Maximum Backoff Time |  |
| rename | Connect Timeout | Connect Timeout | connect-timeout | Connect Timeout |  |
| rename | Read Timeout | Read Timeout | read-timeout | Read Timeout |  |
| rename | Backfill Minutes | Backfill Minutes | backfill-minutes | Backfill Minutes |  |
| rename | Tweet Fields | Tweet Fields | tweet-fields | Tweet Fields |  |
| rename | User Fields | User Fields | user-fields | User Fields |  |
| rename | Media Fields | Media Fields | media-fields | Media Fields |  |
| rename | Poll Fields | Poll Fields | poll-fields | Poll Fields |  |
| rename | Place Fields | Place Fields | place-fields | Place Fields |  |
| rename | Expansions | Expansions | expansions | Expansions |  |

### ConsumeWindowsEventLog

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Channel | Channel | channel | Channel |  |
| rename | XPath Query | XPath Query | query | XPath Query |  |
| rename | Maximum Buffer Size | Maximum Buffer Size | maxBuffer | Maximum Buffer Size |  |
| rename | Maximum queue size | Maximum Queue Size | maxQueue | Maximum Queue Size |  |
| rename | Inactive duration to reconnect | Inactive Duration to Reconnect | inactiveDurationToReconnect | Inactive Duration to Reconnect |  |

### CopyAzureBlobStorage_v12

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### CopyS3Object

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| deleted | Write Permission User List |  | Write Permission User List |  |  |
| deleted | Owner |  | Owner |  |  |
| deleted | Signer Override |  | Signer Override |  |  |
| deleted | Custom Signer Class Name |  | Custom Signer Class Name |  |  |
| deleted | Custom Signer Module Location |  | Custom Signer Module Location |  |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### CountText

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Count Lines | Count Lines | text-line-count | Count Lines |  |
| rename | Count Non-Empty Lines | Count Non-Empty Lines | text-line-nonempty-count | Count Non-Empty Lines |  |
| rename | Count Words | Count Words | text-word-count | Count Words |  |
| rename | Count Characters | Count Characters | text-character-count | Count Characters |  |
| rename | Split Words on Symbols | Split Words on Symbols | split-words-on-symbols | Split Words on Symbols |  |
| rename | Character Encoding | Character Encoding | character-encoding | Character Encoding |  |
| rename | Call Immediate Adjustment | Call Immediate Adjustment | ajust-immediately | Call Immediate Adjustment |  |

### CreateBoxFileMetadataInstance

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Box Client Service | Box Client Service | box-client-service | Box Client Service | org.apache.nifi.box.controllerservices.BoxClientService |

### CreateBoxMetadataTemplate

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Box Client Service | Box Client Service | box-client-service | Box Client Service | org.apache.nifi.box.controllerservices.BoxClientService |

### CryptographicHashContent

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Fail if the content is empty | Fail When Content Empty | fail_when_empty | Fail When Content Empty |  |
| rename | Hash Algorithm | Hash Algorithm | hash_algorithm | Hash Algorithm |  |

### DebugFlow

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Fail When @OnScheduled called | Fail When @OnScheduled Called | Fail When @OnScheduled called | Fail When @OnScheduled Called |  |
| rename | Fail When @OnUnscheduled called | Fail When @OnUnscheduled Called | Fail When @OnUnscheduled called | Fail When @OnUnscheduled Called |  |
| rename | Fail When @OnStopped called | Fail When @OnStopped Called | Fail When @OnStopped called | Fail When @OnStopped Called |  |
| added |  | Generate State Entries |  | Generate State Entries |  |
| added |  | State Scope |  | State Scope |  |

### DecryptContentPGP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Decryption Strategy | Decryption Strategy | decryption-strategy | Decryption Strategy |  |
| rename | Passphrase | Passphrase | passphrase | Passphrase |  |
| rename | Private Key Service | Private Key Service | private-key-service | Private Key Service | org.apache.nifi.pgp.service.api.PGPPrivateKeyService |

### DeduplicateRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Deduplication Strategy | Deduplication Strategy | deduplication-strategy | Deduplication Strategy |  |
| rename | Distributed Map Cache client | Distributed Map Cache Client | distributed-map-cache | Distributed Map Cache Client | org.apache.nifi.distributed.cache.client.DistributedMapCacheClient |
| rename | Cache Identifier | Cache Identifier | cache-identifier | Cache Identifier |  |
| rename | Cache the Entry Identifier | Cache Entry Identifier | put-cache-identifier | Cache Entry Identifier |  |
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Include Zero Record FlowFiles | Include Zero Record FlowFiles | include-zero-record-flowfiles | Include Zero Record FlowFiles |  |
| rename | Record Hashing Algorithm | Record Hashing Algorithm | record-hashing-algorithm | Record Hashing Algorithm |  |
| rename | Filter Type | Filter Type | filter-type | Filter Type |  |
| rename | Filter Capacity Hint | Filter Capacity Hint | filter-capacity-hint | Filter Capacity Hint |  |
| rename | Bloom Filter Certainty | Bloom Filter Certainty | bloom-filter-certainty | Bloom Filter Certainty |  |

### DeleteAzureBlobStorage_v12

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### DeleteAzureDataLakeStorage

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### DeleteBoxFileMetadataInstance

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Box Client Service | Box Client Service | box-client-service | Box Client Service | org.apache.nifi.box.controllerservices.BoxClientService |

### DeleteByQueryElasticsearch

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Query Definition Style | Query Definition Style | el-rest-query-definition-style | Query Definition Style |  |
| rename | Query | Query | el-rest-query | Query |  |
| rename | Query Clause | Query Clause | el-rest-query-clause | Query Clause |  |
| rename | Query Attribute | Query Attribute | el-query-attribute | Query Attribute |  |
| rename | Index | Index | el-rest-fetch-index | Index |  |
| rename | Type | Type | el-rest-type | Type |  |
| rename | Client Service | Client Service | el-rest-client-service | Client Service | org.apache.nifi.elasticsearch.ElasticSearchClientService |

### DeleteDynamoDB

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| rename | Batch items for each request (between 1 and 50) | Batch Items Per Request | Batch items for each request (between 1 and 50) | Batch Items Per Request |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### DeleteGCSObject

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Project ID | Project ID | gcp-project-id | Project ID |  |
| rename | Bucket | Bucket | gcs-bucket | Bucket |  |
| rename | Key | Key | gcs-key | Key |  |
| rename | Generation | Generation | gcs-generation | Generation |  |
| rename | Number of retries | Number of Retries | gcp-retry-count | Number of Retries |  |
| rename | Storage API URL | Storage API URL | storage-api-url | Storage API URL |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### DeleteGridFS

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Client Service | Client Service | gridfs-client-service | Client Service | org.apache.nifi.mongodb.MongoDBClientService |
| rename | Mongo Database Name | Mongo Database Name | gridfs-database-name | Mongo Database Name |  |
| rename | Bucket Name | Bucket Name | gridfs-bucket-name | Bucket Name |  |
| rename | File Name | File Name | gridfs-file-name | File Name |  |
| rename | Query | Query | delete-gridfs-query | Query |  |
| rename | Query Output Attribute | Query Output Attribute | mongo-query-attribute | Query Output Attribute |  |

### DeleteMongo

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Client Service | Client Service | mongo-client-service | Client Service | org.apache.nifi.mongodb.MongoDBClientService |
| rename | Delete Mode | Delete Mode | delete-mongo-delete-mode | Delete Mode |  |
| rename | Fail When Nothing Is Deleted | Fail When Nothing Is Deleted | delete-mongo-fail-on-no-delete | Fail When Nothing Is Deleted |  |

### DeleteS3Object

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| deleted | FullControl User List |  | FullControl User List |  |  |
| deleted | Read Permission User List |  | Read Permission User List |  |  |
| deleted | Write Permission User List |  | Write Permission User List |  |  |
| deleted | Read ACL User List |  | Read ACL User List |  |  |
| deleted | Write ACL User List |  | Write ACL User List |  |  |
| deleted | Owner |  | Owner |  |  |
| deleted | Signer Override |  | Signer Override |  |  |
| deleted | Custom Signer Class Name |  | Custom Signer Class Name |  |  |
| deleted | Custom Signer Module Location |  | Custom Signer Module Location |  |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### DeleteSFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### DeleteSQS

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### EncryptContentPGP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Symmetric-Key Algorithm | Symmetric-Key Algorithm | symmetric-key-algorithm | Symmetric-Key Algorithm |  |
| rename | File Encoding | File Encoding | file-encoding | File Encoding |  |
| rename | Passphrase | Passphrase | passphrase | Passphrase |  |
| rename | Public Key Service | Public Key Service | public-key-service | Public Key Service | org.apache.nifi.pgp.service.api.PGPPublicKeyService |
| rename | Public Key Search | Public Key Search | public-key-search | Public Key Search |  |

### EnforceOrder

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Group Identifier | Group Identifier | group-id | Group Identifier |  |
| rename | Order Attribute | Order Attribute | order-attribute | Order Attribute |  |
| rename | Initial Order | Initial Order | initial-order | Initial Order |  |
| rename | Maximum Order | Maximum Order | maximum-order | Maximum Order |  |
| rename | Batch Count | Batch Count | batch-count | Batch Count |  |
| rename | Wait Timeout | Wait Timeout | wait-timeout | Wait Timeout |  |
| rename | Inactive Timeout | Inactive Timeout | inactive-timeout | Inactive Timeout |  |

### EvaluateXPath

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Allow DTD | Allow DTD | Validate DTD | Allow DTD |  |

### EvaluateXQuery

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Allow DTD | Allow DTD | Validate DTD | Allow DTD |  |

### ExecuteGroovyScript

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Script File | Script File | groovyx-script-file | Script File |  |
| rename | Script Body | Script Body | groovyx-script-body | Script Body |  |
| rename | Failure strategy | Failure Strategy | groovyx-failure-strategy | Failure Strategy |  |
| rename | Additional classpath | Additional Classpath | groovyx-additional-classpath | Additional Classpath |  |

### ExecuteProcess

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Output MIME type | MIME Type | Output MIME type | MIME Type |  |

### ExecuteSQL

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | SQL Pre-Query | SQL Pre-Query | sql-pre-query | SQL Pre-Query |  |
| rename | SQL Post-Query | SQL Post-Query | sql-post-query | SQL Post-Query |  |
| rename | Normalize Table/Column Names | Normalize Table and Column Names | dbf-normalize | Normalize Table and Column Names |  |
| rename | Use Avro Logical Types | Use Avro Logical Types | dbf-user-logical-types | Use Avro Logical Types |  |
| rename | Compression Format | Compression Format | compression-format | Compression Format |  |
| rename | Default Decimal Precision | Default Decimal Precision | dbf-default-precision | Default Decimal Precision |  |
| rename | Default Decimal Scale | Default Decimal Scale | dbf-default-scale | Default Decimal Scale |  |
| rename | Max Rows Per Flow File | Max Rows Per Flow File | esql-max-rows | Max Rows Per Flow File |  |
| rename | Output Batch Size | Output Batch Size | esql-output-batch-size | Output Batch Size |  |
| rename | Fetch Size | Fetch Size | esql-fetch-size | Fetch Size |  |
| rename | Set Auto Commit | Set Auto Commit | esql-auto-commit | Set Auto Commit |  |

### ExecuteSQLRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | SQL Pre-Query | SQL Pre-Query | sql-pre-query | SQL Pre-Query |  |
| rename | SQL Post-Query | SQL Post-Query | sql-post-query | SQL Post-Query |  |
| rename | Record Writer | Record Writer | esqlrecord-record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Normalize Table/Column Names | Normalize Table/Column Names | esqlrecord-normalize | Normalize Table/Column Names |  |
| rename | Use Avro Logical Types | Use Avro Logical Types | dbf-user-logical-types | Use Avro Logical Types |  |
| rename | Default Decimal Precision | Default Decimal Precision | dbf-default-precision | Default Decimal Precision |  |
| rename | Default Decimal Scale | Default Decimal Scale | dbf-default-scale | Default Decimal Scale |  |
| rename | Max Rows Per Flow File | Max Rows Per Flow File | esql-max-rows | Max Rows Per Flow File |  |
| rename | Output Batch Size | Output Batch Size | esql-output-batch-size | Output Batch Size |  |
| rename | Fetch Size | Fetch Size | esql-fetch-size | Fetch Size |  |
| rename | Set Auto Commit | Set Auto Commit | esql-auto-commit | Set Auto Commit |  |

### ExecuteStreamCommand

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Command Arguments Strategy | Command Arguments Strategy | argumentsStrategy | Command Arguments Strategy |  |

### ExtractEmailHeaders

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Additional Header List | Additional Header List | CAPTURED_HEADERS | Additional Header List |  |
| rename | Email Address Parsing | Email Address Parsing | STRICT_ADDRESS_PARSING | Email Address Parsing |  |

### ExtractGrok

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Grok Patterns | Grok Patterns | Grok Pattern file | Grok Patterns |  |
| rename | Named captures only | Named Captures Only | Named captures only | Named Captures Only |  |

### ExtractHL7Attributes

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Use Segment Names | Use Segment Names | use-segment-names | Use Segment Names |  |
| rename | Parse Segment Fields | Parse Segment Fields | parse-segment-fields | Parse Segment Fields |  |
| rename | Skip Validation | Skip Validation | skip-validation | Skip Validation |  |
| rename | HL7 Input Version | HL7 Input Version | hl7-input-version | HL7 Input Version |  |

### ExtractRecordSchema

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Schema Cache Size | Schema Cache Size | cache-size | Schema Cache Size |  |

### ExtractStructuredBoxFileMetadata

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Box Client Service | Box Client Service | box-client-service | Box Client Service | org.apache.nifi.box.controllerservices.BoxClientService |

### ExtractText

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Enable repeating capture group | Enable Repeating Capture Group | Enable repeating capture group | Enable Repeating Capture Group |  |
| rename | Enable named group support | Enable Named Groups | Enable named group support | Enable Named Groups |  |

### FetchAzureBlobStorage_v12

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### FetchAzureDataLakeStorage

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### FetchBoxFile

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Box Client Service | Box Client Service | box-client-service | Box Client Service | org.apache.nifi.box.controllerservices.BoxClientService |
| rename | File ID | File ID | box-file-id | File ID |  |

### FetchBoxFileInfo

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Box Client Service | Box Client Service | box-client-service | Box Client Service | org.apache.nifi.box.controllerservices.BoxClientService |

### FetchBoxFileMetadataInstance

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Box Client Service | Box Client Service | box-client-service | Box Client Service | org.apache.nifi.box.controllerservices.BoxClientService |

### FetchBoxFileRepresentation

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Box Client Service | Box Client Service | box-client-service | Box Client Service | org.apache.nifi.box.controllerservices.BoxClientService |

### FetchDropbox

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Dropbox Credential Service | Dropbox Credential Service | dropbox-credential-service | Dropbox Credential Service | org.apache.nifi.dropbox.credentials.service.DropboxCredentialService |
| rename | File | File | file | File |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### FetchFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| rename | Log level when file not found | Log Level When File Not Found | fetchfiletransfer-notfound-loglevel | Log Level When File Not Found |  |
| rename | Use UTF-8 Encoding | Use UTF-8 Encoding | ftp-use-utf8 | Use UTF-8 Encoding |  |

### FetchFile

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Log level when file not found | File not Found Log Level | Log level when file not found | File not Found Log Level |  |
| rename | Log level when permission denied | Permission Denied Log Level | Log level when permission denied | Permission Denied Log Level |  |

### FetchGCSObject

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Project ID | Project ID | gcp-project-id | Project ID |  |
| rename | Bucket | Bucket | gcs-bucket | Bucket |  |
| rename | Key | Key | gcs-key | Key |  |
| rename | Object Generation | Object Generation | gcs-generation | Object Generation |  |
| rename | Server Side Encryption Key | Server Side Encryption Key | gcs-server-side-encryption-key | Server Side Encryption Key |  |
| rename | Range Start | Range Start | gcs-object-range-start | Range Start |  |
| rename | Range Length | Range Length | gcs-object-range-length | Range Length |  |
| rename | Number of retries | Number of Retries | gcp-retry-count | Number of Retries |  |
| rename | Storage API URL | Storage API URL | storage-api-url | Storage API URL |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### FetchGoogleDrive

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | GCP Credentials Provider Service | GCP Credentials Provider Service | gcp-credentials-provider-service | GCP Credentials Provider Service | org.apache.nifi.gcp.credentials.service.GCPCredentialsService |
| rename | File ID | File ID | drive-file-id | File ID |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| rename | Connect Timeout | Connect Timeout | connect-timeout | Connect Timeout |  |
| rename | Read Timeout | Read Timeout | read-timeout | Read Timeout |  |

### FetchGridFS

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Client Service | Client Service | gridfs-client-service | Client Service | org.apache.nifi.mongodb.MongoDBClientService |
| rename | Mongo Database Name | Mongo Database Name | gridfs-database-name | Mongo Database Name |  |
| rename | Bucket Name | Bucket Name | gridfs-bucket-name | Bucket Name |  |
| rename | File Name | File Name | gridfs-file-name | File Name |  |
| rename | Query | Query | gridfs-query | Query |  |
| rename | Query Output Attribute | Query Output Attribute | mongo-query-attribute | Query Output Attribute |  |
| rename | Operation Mode | Operation Mode | mongo-operation-mode | Operation Mode |  |

### FetchS3Object

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| deleted | Signer Override |  | Signer Override |  |  |
| deleted | Custom Signer Class Name |  | Custom Signer Class Name |  |  |
| deleted | Custom Signer Module Location |  | Custom Signer Module Location |  |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### FetchSFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| rename | Log level when file not found | Log Level When File Not Found | fetchfiletransfer-notfound-loglevel | Log Level When File Not Found |  |

### FetchSmb

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | SMB Client Provider Service | SMB Client Provider Service | smb-client-provider-service | SMB Client Provider Service | org.apache.nifi.services.smb.SmbClientProviderService |
| rename | Remote File | Remote File | remote-file | Remote File |  |

### FlattenJson

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Separator | Separator | flatten-json-separator | Separator |  |
| rename | Flatten Mode | Flatten Mode | flatten-mode | Flatten Mode |  |
| rename | Ignore Reserved Characters | Ignore Reserved Characters | ignore-reserved-characters | Ignore Reserved Characters |  |
| rename | Return Type | Return Type | flatten-json-return-type | Return Type |  |
| rename | Character Set | Character Set | flatten-json-character-set | Character Set |  |
| rename | Pretty Print JSON | Pretty Print JSON | flatten-json-pretty-print-json | Pretty Print JSON |  |

### ForkRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Mode | Mode | fork-mode | Mode |  |
| rename | Include Parent Fields | Include Parent Fields | include-parent-fields | Include Parent Fields |  |

### GenerateFlowFile

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Custom Text | Custom Text | generate-ff-custom-text | Custom Text |  |
| rename | Character Set | Character Set | character-set | Character Set |  |
| rename | Mime Type | Mime Type | mime-type | Mime Type |  |

### GenerateRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Number of Records | Number of Records | number-of-records | Number of Records |  |
| rename | Nullable Fields | Nullable Fields | nullable-fields | Nullable Fields |  |
| rename | Null Value Percentage | Null Value Percentage | null-percentage | Null Value Percentage |  |
| rename | Schema Text | Schema Text | schema-text | Schema Text |  |

### GenerateTableFetch

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Database Type | Database Type | db-fetch-db-type | Database Type |  |
| rename | Partition Size | Partition Size | gen-table-fetch-partition-size | Partition Size |  |
| rename | Column for Value Partitioning | Column for Value Partitioning | gen-table-column-for-val-partitioning | Column for Value Partitioning |  |
| rename | Additional WHERE clause | Additional WHERE Clause | db-fetch-where-clause | Additional WHERE Clause |  |
| rename | Custom ORDER BY Column | Custom ORDER BY Column | gen-table-custom-orderby-column | Custom ORDER BY Column |  |
| rename | Output Empty FlowFile on Zero Results | Output Empty FlowFile on Zero Results | gen-table-output-flowfile-on-zero-results | Output Empty FlowFile on Zero Results |  |

### GeoEnrichIP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | MaxMind Database File | MaxMind Database File | Geo Database File | MaxMind Database File |  |

### GeoEnrichIPRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | MaxMind Database File | MaxMind Database File | Geo Database File | MaxMind Database File |  |
| rename | Record Reader | Record Reader | geo-enrich-ip-record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | geo-enrich-ip-record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Separate Enriched From Not Enriched | Separate Enriched From Not Enriched | geo-enrich-ip-split-found-not-found | Separate Enriched From Not Enriched |  |
| rename | IP Address Record Path | IP Address Record Path | geo-enrich-ip-ip-record-path | IP Address Record Path |  |
| rename | City Record Path | City Record Path | geo-enrich-ip-city-record-path | City Record Path |  |
| rename | Latitude Record Path | Latitude Record Path | geo-enrich-ip-latitude-record-path | Latitude Record Path |  |
| rename | Longitude Record Path | Longitude Record Path | geo-enrich-ip-longitude-record-path | Longitude Record Path |  |
| rename | Country Record Path | Country Record Path | geo-enrich-ip-country-record-path | Country Record Path |  |
| rename | Country ISO Code Record Path | Country ISO Code Record Path | geo-enrich-ip-country-iso-record-path | Country ISO Code Record Path |  |
| rename | Country Postal Code Record Path | Country Postal Code Record Path | geo-enrich-ip-country-postal-record-path | Country Postal Code Record Path |  |

### GeohashRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Mode | Mode | mode | Mode |  |
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Routing Strategy | Routing Strategy | routing-strategy | Routing Strategy |  |
| rename | Latitude Record Path | Latitude Record Path | latitude-record-path | Latitude Record Path |  |
| rename | Longitude Record Path | Longitude Record Path | longitude-record-path | Longitude Record Path |  |
| rename | Geohash Record Path | Geohash Record Path | geohash-record-path | Geohash Record Path |  |
| rename | Geohash Format | Geohash Format | geohash-format | Geohash Format |  |
| rename | Geohash Level | Geohash Level | geohash-level | Geohash Level |  |

### GetAwsPollyJobStatus

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### GetAwsTextractJobStatus

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### GetAwsTranscribeJobStatus

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### GetAwsTranslateJobStatus

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### GetAzureEventHub

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Use Azure Managed Identity |  | Use Azure Managed Identity |  |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Authentication Strategy |  | Authentication Strategy |  |
| added |  | Event Hubs Access Token Provider |  | Event Hubs Access Token Provider | org.apache.nifi.oauth2.OAuth2AccessTokenProvider |

### GetAzureQueueStorage_v12

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### GetBoxFileCollaborators

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Box Client Service | Box Client Service | box-client-service | Box Client Service | org.apache.nifi.box.controllerservices.BoxClientService |

### GetBoxGroupMembers

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Box Client Service | Box Client Service | box-client-service | Box Client Service | org.apache.nifi.box.controllerservices.BoxClientService |

### GetDynamoDB

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| rename | Json Document attribute | Json Document | Json Document attribute | Json Document |  |
| rename | Batch items for each request (between 1 and 50) | Batch Items Per Request | Batch items for each request (between 1 and 50) | Batch Items Per Request |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### GetElasticsearch

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Document Id | Document Id | get-es-id | Document Id |  |
| rename | Index | Index | el-rest-fetch-index | Index |  |
| rename | Type | Type | el-rest-type | Type |  |
| rename | Destination | Destination | get-es-destination | Destination |  |
| rename | Attribute Name | Attribute Name | get-es-attribute-name | Attribute Name |  |
| rename | Client Service | Client Service | el-rest-client-service | Client Service | org.apache.nifi.elasticsearch.ElasticSearchClientService |

### GetFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Follow symlink | Follow Symbolic Links | follow-symlink | Follow Symbolic Links |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| rename | Use UTF-8 Encoding | Use UTF-8 Encoding | ftp-use-utf8 | Use UTF-8 Encoding |  |

### GetGcpVisionAnnotateFilesOperationStatus

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | GCP Credentials Provider Service | GCP Credentials Provider Service | gcp-credentials-provider-service | GCP Credentials Provider Service | org.apache.nifi.gcp.credentials.service.GCPCredentialsService |
| rename | GCP Operation Key | GCP Operation Key | operationKey | GCP Operation Key |  |

### GetGcpVisionAnnotateImagesOperationStatus

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | GCP Credentials Provider Service | GCP Credentials Provider Service | gcp-credentials-provider-service | GCP Credentials Provider Service | org.apache.nifi.gcp.credentials.service.GCPCredentialsService |
| rename | GCP Operation Key | GCP Operation Key | operationKey | GCP Operation Key |  |

### GetHubSpot

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Object Type | Object Type | object-type | Object Type |  |
| rename | Access Token | Access Token | access-token | Access Token |  |
| rename | Result Limit | Result Limit | result-limit | Result Limit |  |
| rename | Incremental Loading | Incremental Loading | is-incremental | Incremental Loading |  |
| rename | Incremental Delay | Incremental Delay | incremental-delay | Incremental Delay |  |
| rename | Incremental Initial Start Time | Incremental Initial Start Time | incremental-initial-start-time | Incremental Initial Start Time |  |
| rename | Web Client Service Provider | Web Client Service Provider | web-client-service-provider | Web Client Service Provider | org.apache.nifi.web.client.provider.api.WebClientServiceProvider |

### GetMongo

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Client Service | Client Service | mongo-client-service | Client Service | org.apache.nifi.mongodb.MongoDBClientService |
| rename | JSON Type | JSON Type | json-type | JSON Type |  |
| rename | Pretty Print Results JSON | Pretty Print Results JSON | use-pretty-printing | Pretty Print Results JSON |  |
| rename | Character Set | Character Set | mongo-charset | Character Set |  |
| rename | Query Output Attribute | Query Output Attribute | mongo-query-attribute | Query Output Attribute |  |
| rename | Results Per FlowFile | Results Per FlowFile | results-per-flowfile | Results Per FlowFile |  |
| rename | Date Format | Date Format | mongo-date-format | Date Format |  |
| rename | Send Empty Result | Send Empty Result | get-mongo-send-empty | Send Empty Result |  |

### GetMongoRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Client Service | Client Service | mongo-client-service | Client Service | org.apache.nifi.mongodb.MongoDBClientService |
| rename | Record Writer | Record Writer | get-mongo-record-writer-factory | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Schema Name | Schema Name | mongodb-schema-name | Schema Name |  |
| rename | Query Output Attribute | Query Output Attribute | mongo-query-attribute | Query Output Attribute |  |

### GetS3ObjectMetadata

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| deleted | FullControl User List |  | FullControl User List |  |  |
| deleted | Read Permission User List |  | Read Permission User List |  |  |
| deleted | Read ACL User List |  | Read ACL User List |  |  |
| deleted | Owner |  | Owner |  |  |
| deleted | Signer Override |  | Signer Override |  |  |
| deleted | Custom Signer Class Name |  | Custom Signer Class Name |  |  |
| deleted | Custom Signer Module Location |  | Custom Signer Module Location |  |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### GetS3ObjectTags

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| deleted | FullControl User List |  | FullControl User List |  |  |
| deleted | Read Permission User List |  | Read Permission User List |  |  |
| deleted | Read ACL User List |  | Read ACL User List |  |  |
| deleted | Owner |  | Owner |  |  |
| deleted | Signer Override |  | Signer Override |  |  |
| deleted | Custom Signer Class Name |  | Custom Signer Class Name |  |  |
| deleted | Custom Signer Module Location |  | Custom Signer Module Location |  |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### GetSFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Follow symlink | Follow Symbolic Links | follow-symlink | Follow Symbolic Links |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### GetSNMP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | SNMP Agent Hostname | SNMP Agent Hostname | snmp-hostname | SNMP Agent Hostname |  |
| rename | SNMP Agent Port | SNMP Agent Port | snmp-port | SNMP Agent Port |  |
| rename | SNMP Version | SNMP Version | snmp-version | SNMP Version |  |
| rename | SNMP Community | SNMP Community | snmp-community | SNMP Community |  |
| rename | SNMP Security Level | SNMP Security Level | snmp-security-level | SNMP Security Level |  |
| rename | SNMP Security Name | SNMP Security Name | snmp-security-name | SNMP Security Name |  |
| rename | SNMP Authentication Protocol | SNMP Authentication Protocol | snmp-authentication-protocol | SNMP Authentication Protocol |  |
| rename | SNMP Authentication Passphrase | SNMP Authentication Passphrase | snmp-authentication-passphrase | SNMP Authentication Passphrase |  |
| rename | SNMP Privacy Protocol | SNMP Privacy Protocol | snmp-private-protocol | SNMP Privacy Protocol |  |
| rename | SNMP Privacy Passphrase | SNMP Privacy Passphrase | snmp-private-protocol-passphrase | SNMP Privacy Passphrase |  |
| rename | Number of Retries | Number of Retries | snmp-retries | Number of Retries |  |
| rename | Timeout (ms) | Timeout | snmp-timeout | Timeout |  |
| rename | OID | OID | snmp-oid | OID |  |
| rename | Textual OID | Textual OID | snmp-textual-oid | Textual OID |  |
| rename | SNMP Strategy | SNMP Strategy | snmp-strategy | SNMP Strategy |  |

### GetSQS

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### GetShopify

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Store Domain | Store Domain | store-domain | Store Domain |  |
| rename | Access Token | Access Token | access-token | Access Token |  |
| rename | API Version | API Version | api-version | API Version |  |
| rename | Object Category | Object Category | object-category | Object Category |  |
| rename | Result Limit | Result Limit | result-limit | Result Limit |  |
| rename | Incremental Loading | Incremental Loading | is-incremental | Incremental Loading |  |
| rename | Incremental Delay | Incremental Delay | incremental-delay | Incremental Delay |  |
| rename | Incremental Initial Start Time | Incremental Initial Start Time | incremental-initial-start-time | Incremental Initial Start Time |  |
| rename | Web Client Service Provider | Web Client Service Provider | web-client-service-provider | Web Client Service Provider | org.apache.nifi.web.client.provider.api.WebClientServiceProvider |

### GetSmbFile

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | SMB Dialect | SMB Dialect | smb-dialect | SMB Dialect |  |
| rename | Use Encryption | Use Encryption | use-encryption | Use Encryption |  |
| rename | Enable DFS | Enable DFS | enable-dfs | Enable DFS |  |
| rename | Timeout | Timeout | timeout | Timeout |  |

### GetWorkdayReport

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |

### GetZendesk

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Web Client Service Provider | Web Client Service Provider | web-client-service-provider | Web Client Service Provider | org.apache.nifi.web.client.provider.api.WebClientServiceProvider |
| rename | Subdomain Name | Subdomain Name | zendesk-subdomain | Subdomain Name |  |
| rename | User Name | User Name | zendesk-user | User Name |  |
| rename | Authentication Type | Authentication Type | zendesk-authentication-type-name | Authentication Type |  |
| rename | Authentication Credential | Authentication Credential | zendesk-authentication-value-name | Authentication Credential |  |
| rename | Export Method | Export Method | zendesk-export-method | Export Method |  |
| rename | Resource | Resource | zendesk-resource | Resource |  |
| rename | Query Start Timestamp | Query Start Timestamp | zendesk-query-start-timestamp | Query Start Timestamp |  |

### HandleHttpRequest

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Container Queue Size | Container Queue Size | container-queue-size | Container Queue Size |  |
| rename | Multipart Request Max Size | Multipart Request Max Size | multipart-request-max-size | Multipart Request Max Size |  |
| rename | Multipart Read Buffer Size | Multipart Read Buffer Size | multipart-read-buffer-size | Multipart Read Buffer Size |  |
| rename | Parameters to Attributes List | Parameters to Attributes | parameters-to-attributes | Parameters to Attributes |  |

### HandleHttpResponse

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Attributes to add to the HTTP Response (Regex) | Attributes for HTTP Response | Attributes to add to the HTTP Response (Regex) | Attributes for HTTP Response |  |

### ISPEnrichIP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | MaxMind Database File | MaxMind Database File | Geo Database File | MaxMind Database File |  |

### IdentifyMimeType

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Use Filename In Detection | Use Filename In Detection | use-filename-in-detection | Use Filename In Detection |  |
| rename | Config Strategy | Config Strategy | config-strategy | Config Strategy |  |

### InvokeHTTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### JSLTTransformJSON

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | JSLT Transformation | JSLT Transformation | jslt-transform-transformation | JSLT Transformation |  |
| rename | Transformation Strategy | Transformation Strategy | jslt-transform-transformation-strategy | Transformation Strategy |  |
| rename | Pretty Print | Pretty Print | jslt-transform-pretty_print | Pretty Print |  |
| rename | Transform Cache Size | Transform Cache Size | jslt-transform-cache-size | Transform Cache Size |  |
| rename | Transform Result Filter | Transform Result Filter | jslt-transform-result-filter | Transform Result Filter |  |

### JoinEnrichment

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Default Decimal Precision | Default Decimal Precision | dbf-default-precision | Default Decimal Precision |  |
| rename | Default Decimal Scale | Default Decimal Scale | dbf-default-scale | Default Decimal Scale |  |
| rename | Maximum number of Bins | Maximum Number of Bins | Maximum number of Bins | Maximum Number of Bins |  |

### JoltTransformRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Reader | Record Reader | jolt-record-record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | jolt-record-record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |

### JsonQueryElasticsearch

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Query Definition Style | Query Definition Style | el-rest-query-definition-style | Query Definition Style |  |
| rename | Query | Query | el-rest-query | Query |  |
| rename | Query Clause | Query Clause | el-rest-query-clause | Query Clause |  |
| rename | Size | Size | es-rest-size | Size |  |
| rename | Sort | Sort | es-rest-query-sort | Sort |  |
| rename | Aggregations | Aggregations | es-rest-query-aggs | Aggregations |  |
| rename | Fields | Fields | es-rest-query-fields | Fields |  |
| rename | Script Fields | Script Fields | es-rest-query-script-fields | Script Fields |  |
| rename | Query Attribute | Query Attribute | el-query-attribute | Query Attribute |  |
| rename | Index | Index | el-rest-fetch-index | Index |  |
| rename | Type | Type | el-rest-type | Type |  |
| rename | Client Service | Client Service | el-rest-client-service | Client Service | org.apache.nifi.elasticsearch.ElasticSearchClientService |
| rename | Search Results Split | Search Results Split | el-rest-split-up-hits | Search Results Split |  |
| rename | Search Results Format | Search Results Format | el-rest-format-hits | Search Results Format |  |
| rename | Aggregation Results Split | Aggregation Results Split | el-rest-split-up-aggregations | Aggregation Results Split |  |
| rename | Aggregation Results Format | Aggregation Results Format | el-rest-format-aggregations | Aggregation Results Format |  |
| rename | Output No Hits | Output No Hits | el-rest-output-no-hits | Output No Hits |  |

### ListAzureBlobStorage_v12

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Listing Strategy | Listing Strategy | listing-strategy | Listing Strategy |  |
| rename | Entity Tracking State Cache | Entity Tracking State Cache | et-state-cache | Entity Tracking State Cache | org.apache.nifi.distributed.cache.client.DistributedMapCacheClient |
| rename | Entity Tracking Time Window | Entity Tracking Time Window | et-time-window | Entity Tracking Time Window |  |
| rename | Entity Tracking Initial Listing Target | Entity Tracking Initial Listing Target | et-initial-listing-target | Entity Tracking Initial Listing Target |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### ListAzureDataLakeStorage

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Listing Strategy | Listing Strategy | listing-strategy | Listing Strategy |  |
| rename | Entity Tracking State Cache | Entity Tracking State Cache | et-state-cache | Entity Tracking State Cache | org.apache.nifi.distributed.cache.client.DistributedMapCacheClient |
| rename | Entity Tracking Time Window | Entity Tracking Time Window | et-time-window | Entity Tracking Time Window |  |
| rename | Entity Tracking Initial Listing Target | Entity Tracking Initial Listing Target | et-initial-listing-target | Entity Tracking Initial Listing Target |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### ListBoxFile

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Box Client Service | Box Client Service | box-client-service | Box Client Service | org.apache.nifi.box.controllerservices.BoxClientService |
| rename | Folder ID | Folder ID | box-folder-id | Folder ID |  |
| rename | Search Recursively | Search Recursively | recursive-search | Search Recursively |  |
| rename | Minimum File Age | Minimum File Age | min-age | Minimum File Age |  |
| rename | Listing Strategy | Listing Strategy | listing-strategy | Listing Strategy |  |
| rename | Entity Tracking State Cache | Entity Tracking State Cache | et-state-cache | Entity Tracking State Cache | org.apache.nifi.distributed.cache.client.DistributedMapCacheClient |
| rename | Entity Tracking Time Window | Entity Tracking Time Window | et-time-window | Entity Tracking Time Window |  |
| rename | Entity Tracking Initial Listing Target | Entity Tracking Initial Listing Target | et-initial-listing-target | Entity Tracking Initial Listing Target |  |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |

### ListBoxFileInfo

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Box Client Service | Box Client Service | box-client-service | Box Client Service | org.apache.nifi.box.controllerservices.BoxClientService |

### ListBoxFileMetadataInstances

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Box Client Service | Box Client Service | box-client-service | Box Client Service | org.apache.nifi.box.controllerservices.BoxClientService |

### ListBoxFileMetadataTemplates

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Box Client Service | Box Client Service | box-client-service | Box Client Service | org.apache.nifi.box.controllerservices.BoxClientService |

### ListDatabaseTables

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Database Connection Pooling Service | Database Connection Pooling Service | list-db-tables-db-connection | Database Connection Pooling Service | org.apache.nifi.dbcp.DBCPService |
| rename | Catalog | Catalog | list-db-tables-catalog | Catalog |  |
| rename | Schema Pattern | Schema Pattern | list-db-tables-schema-pattern | Schema Pattern |  |
| rename | Table Name Pattern | Table Name Pattern | list-db-tables-name-pattern | Table Name Pattern |  |
| rename | Table Types | Table Types | list-db-tables-types | Table Types |  |
| rename | Include Count | Include Count | list-db-include-count | Include Count |  |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Refresh Interval | Refresh Interval | list-db-refresh-interval | Refresh Interval |  |

### ListDropbox

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Dropbox Credential Service | Dropbox Credential Service | dropbox-credential-service | Dropbox Credential Service | org.apache.nifi.dropbox.credentials.service.DropboxCredentialService |
| rename | Folder | Folder | folder | Folder |  |
| rename | Search Recursively | Search Recursively | recursive-search | Search Recursively |  |
| rename | Minimum File Age | Minimum File Age | min-age | Minimum File Age |  |
| rename | Listing Strategy | Listing Strategy | listing-strategy | Listing Strategy |  |
| rename | Entity Tracking State Cache | Entity Tracking State Cache | et-state-cache | Entity Tracking State Cache | org.apache.nifi.distributed.cache.client.DistributedMapCacheClient |
| rename | Entity Tracking Time Window | Entity Tracking Time Window | et-time-window | Entity Tracking Time Window |  |
| rename | Entity Tracking Initial Listing Target | Entity Tracking Initial Listing Target | et-initial-listing-target | Entity Tracking Initial Listing Target |  |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### ListFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Listing Strategy | Listing Strategy | listing-strategy | Listing Strategy |  |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Follow symlink | Follow Symbolic Links | follow-symlink | Follow Symbolic Links |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| rename | Target System Timestamp Precision | Target System Timestamp Precision | target-system-timestamp-precision | Target System Timestamp Precision |  |
| rename | Entity Tracking State Cache | Entity Tracking State Cache | et-state-cache | Entity Tracking State Cache | org.apache.nifi.distributed.cache.client.DistributedMapCacheClient |
| rename | Entity Tracking Time Window | Entity Tracking Time Window | et-time-window | Entity Tracking Time Window |  |
| rename | Entity Tracking Initial Listing Target | Entity Tracking Initial Listing Target | et-initial-listing-target | Entity Tracking Initial Listing Target |  |
| rename | Use UTF-8 Encoding | Use UTF-8 Encoding | ftp-use-utf8 | Use UTF-8 Encoding |  |

### ListFile

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Listing Strategy | Listing Strategy | listing-strategy | Listing Strategy |  |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Target System Timestamp Precision | Target System Timestamp Precision | target-system-timestamp-precision | Target System Timestamp Precision |  |
| rename | Entity Tracking State Cache | Entity Tracking State Cache | et-state-cache | Entity Tracking State Cache | org.apache.nifi.distributed.cache.client.DistributedMapCacheClient |
| rename | Entity Tracking Time Window | Entity Tracking Time Window | et-time-window | Entity Tracking Time Window |  |
| rename | Entity Tracking Initial Listing Target | Entity Tracking Initial Listing Target | et-initial-listing-target | Entity Tracking Initial Listing Target |  |
| rename | Entity Tracking Node Identifier | Entity Tracking Node Identifier | et-node-identifier | Entity Tracking Node Identifier |  |
| rename | Track Performance | Track Performance | track-performance | Track Performance |  |
| rename | Maximum Number of Files to Track | Maximum Number of Files to Track | max-performance-metrics | Maximum Number of Files to Track |  |
| rename | Max Disk Operation Time | Max Disk Operation Time | max-operation-time | Max Disk Operation Time |  |
| rename | Max Directory Listing Time | Max Directory Listing Time | max-listing-time | Max Directory Listing Time |  |

### ListGCSBucket

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Project ID | Project ID | gcp-project-id | Project ID |  |
| rename | Bucket | Bucket | gcs-bucket | Bucket |  |
| rename | Prefix | Prefix | gcs-prefix | Prefix |  |
| rename | Listing Strategy | Listing Strategy | listing-strategy | Listing Strategy |  |
| rename | Entity Tracking State Cache | Entity Tracking State Cache | et-state-cache | Entity Tracking State Cache | org.apache.nifi.distributed.cache.client.DistributedMapCacheClient |
| rename | Entity Tracking Initial Listing Target | Entity Tracking Initial Listing Target | et-initial-listing-target | Entity Tracking Initial Listing Target |  |
| rename | Entity Tracking Time Window | Entity Tracking Time Window | et-time-window | Entity Tracking Time Window |  |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Use Generations | Use Generations | gcs-use-generations | Use Generations |  |
| rename | Number of retries | Number of Retries | gcp-retry-count | Number of Retries |  |
| rename | Storage API URL | Storage API URL | storage-api-url | Storage API URL |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### ListGoogleDrive

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | GCP Credentials Provider Service | GCP Credentials Provider Service | gcp-credentials-provider-service | GCP Credentials Provider Service | org.apache.nifi.gcp.credentials.service.GCPCredentialsService |
| rename | Folder ID | Folder ID | folder-id | Folder ID |  |
| rename | Search Recursively | Search Recursively | recursive-search | Search Recursively |  |
| rename | Minimum File Age | Minimum File Age | min-age | Minimum File Age |  |
| rename | Listing Strategy | Listing Strategy | listing-strategy | Listing Strategy |  |
| rename | Entity Tracking State Cache | Entity Tracking State Cache | et-state-cache | Entity Tracking State Cache | org.apache.nifi.distributed.cache.client.DistributedMapCacheClient |
| rename | Entity Tracking Time Window | Entity Tracking Time Window | et-time-window | Entity Tracking Time Window |  |
| rename | Entity Tracking Initial Listing Target | Entity Tracking Initial Listing Target | et-initial-listing-target | Entity Tracking Initial Listing Target |  |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| rename | Connect Timeout | Connect Timeout | connect-timeout | Connect Timeout |  |
| rename | Read Timeout | Read Timeout | read-timeout | Read Timeout |  |

### ListS3

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| rename | Entity Tracking State Cache | Entity Tracking State Cache | et-state-cache | Entity Tracking State Cache | org.apache.nifi.distributed.cache.client.DistributedMapCacheClient |
| rename | Entity Tracking Time Window | Entity Tracking Time Window | et-time-window | Entity Tracking Time Window |  |
| rename | Entity Tracking Initial Listing Target | Entity Tracking Initial Listing Target | et-initial-listing-target | Entity Tracking Initial Listing Target |  |
| deleted | Signer Override |  | Signer Override |  |  |
| deleted | Custom Signer Class Name |  | Custom Signer Class Name |  |  |
| deleted | Custom Signer Module Location |  | Custom Signer Module Location |  |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### ListSFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Listing Strategy | Listing Strategy | listing-strategy | Listing Strategy |  |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Follow symlink | Follow Symbolic Links | follow-symlink | Follow Symbolic Links |  |
| rename | Target System Timestamp Precision | Target System Timestamp Precision | target-system-timestamp-precision | Target System Timestamp Precision |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| rename | Entity Tracking State Cache | Entity Tracking State Cache | et-state-cache | Entity Tracking State Cache | org.apache.nifi.distributed.cache.client.DistributedMapCacheClient |
| rename | Entity Tracking Time Window | Entity Tracking Time Window | et-time-window | Entity Tracking Time Window |  |
| rename | Entity Tracking Initial Listing Target | Entity Tracking Initial Listing Target | et-initial-listing-target | Entity Tracking Initial Listing Target |  |

### ListSmb

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | SMB Client Provider Service | SMB Client Provider Service | smb-client-provider-service | SMB Client Provider Service | org.apache.nifi.services.smb.SmbClientProviderService |
| rename | Listing Strategy | Listing Strategy | listing-strategy | Listing Strategy |  |
| rename | Initial Listing Strategy | Initial Listing Strategy | initial-listing-strategy | Initial Listing Strategy |  |
| rename | Initial Listing Timestamp | Initial Listing Timestamp | initial-listing-timestamp | Initial Listing Timestamp |  |
| rename | Input Directory | Input Directory | directory | Input Directory |  |
| rename | File Filter | File Filter | file-filter | File Filter |  |
| rename | Path Filter | Path Filter | path-filter | Path Filter |  |
| rename | Ignore Files with Suffix | Ignore Files with Suffix | file-name-suffix-filter | Ignore Files with Suffix |  |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Minimum File Age | Minimum File Age | min-file-age | Minimum File Age |  |
| rename | Maximum File Age | Maximum File Age | max-file-age | Maximum File Age |  |
| rename | Minimum File Size | Minimum File Size | min-file-size | Minimum File Size |  |
| rename | Maximum File Size | Maximum File Size | max-file-size | Maximum File Size |  |
| rename | Target System Timestamp Precision | Target System Timestamp Precision | target-system-timestamp-precision | Target System Timestamp Precision |  |
| rename | Entity Tracking State Cache | Entity Tracking State Cache | et-state-cache | Entity Tracking State Cache | org.apache.nifi.distributed.cache.client.DistributedMapCacheClient |
| rename | Entity Tracking Time Window | Entity Tracking Time Window | et-time-window | Entity Tracking Time Window |  |
| rename | Entity Tracking Initial Listing Target | Entity Tracking Initial Listing Target | et-initial-listing-target | Entity Tracking Initial Listing Target |  |

### ListenHTTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Listening Port for Health Check Requests | Listening Port for Health Check Requests | health-check-port | Listening Port for Health Check Requests |  |
| rename | Client Authentication | Client Authentication | client-authentication | Client Authentication |  |
| rename | Authorized Subject DN Pattern | Authorized Subject DN Pattern | Authorized DN Pattern | Authorized Subject DN Pattern |  |
| rename | Authorized Issuer DN Pattern | Authorized Issuer DN Pattern | authorized-issuer-dn-pattern | Authorized Issuer DN Pattern |  |
| rename | HTTP Headers to receive as Attributes (Regex) | HTTP Headers for Attributes | HTTP Headers to receive as Attributes (Regex) | HTTP Headers for Attributes |  |
| rename | Multipart Request Max Size | Multipart Request Max Size | multipart-request-max-size | Multipart Request Max Size |  |
| rename | Multipart Read Buffer Size | Multipart Read Buffer Size | multipart-read-buffer-size | Multipart Read Buffer Size |  |
| rename | Maximum Thread Pool Size | Maximum Thread Pool Size | max-thread-pool-size | Maximum Thread Pool Size |  |
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |

### ListenSyslog

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Port |  | Port |  |  |
| deleted | Socket Keep Alive |  | Socket Keep Alive |  |  |
| added |  | TCP Port |  | TCP Port |  |
| added |  | UDP Port |  | UDP Port |  |

### ListenTCP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Max Number of Worker Threads | Worker Threads | Max Number of TCP Connections | Worker Threads |  |
| rename | Batching Message Delimiter | Batching Message Delimiter | Message Delimiter | Batching Message Delimiter |  |
| rename | Idle Connection Timeout | Idle Connection Timeout | idle-timeout | Idle Connection Timeout |  |
| rename | Pool Receive Buffers | Pool Receive Buffers | pool-receive-buffers | Pool Receive Buffers |  |

### ListenTrapSNMP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | SNMP Manager Port | SNMP Manager Port | snmp-manager-port | SNMP Manager Port |  |
| rename | SNMP Version | SNMP Version | snmp-version | SNMP Version |  |
| rename | SNMP Community | SNMP Community | snmp-community | SNMP Community |  |
| rename | SNMP Security Level | SNMP Security Level | snmp-security-level | SNMP Security Level |  |
| rename | USM Users Input Method | USM Users Input Method | snmp-usm-users-source | USM Users Input Method |  |
| rename | USM Users JSON File Path | USM Users JSON File Path | snmp-usm-users-file-path | USM Users JSON File Path |  |
| rename | USM Users JSON content | USM Users JSON Content | snmp-usm-users-json-content | USM Users JSON Content |  |
| rename | SNMP Users Security Names | SNMP Users Security Names | snmp-usm-security-names | SNMP Users Security Names |  |

### ListenUDP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Batching Message Delimiter | Batching Message Delimiter | Message Delimiter | Batching Message Delimiter |  |

### ListenUDPRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Poll Timeout | Poll Timeout | poll-timeout | Poll Timeout |  |
| rename | Batch Size | Batch Size | batch-size | Batch Size |  |
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Sending Host | Sending Host | sending-host | Sending Host |  |
| rename | Sending Host Port | Sending Host Port | sending-host-port | Sending Host Port |  |

### ListenWebSocket

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | WebSocket Server ControllerService | WebSocket Server Controller Service | websocket-server-controller-service | WebSocket Server Controller Service | org.apache.nifi.websocket.WebSocketServerService |
| rename | Server URL Path | Server URL Path | server-url-path | Server URL Path |  |

### LogAttribute

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Attributes to Log by Regular Expression | Attributes to Log Regular Expression | attributes-to-log-regex | Attributes to Log Regular Expression |  |
| rename | Attributes to Ignore by Regular Expression | Attributes to Ignore Regular Expression | attributes-to-ignore-regex | Attributes to Ignore Regular Expression |  |
| rename | Log prefix | Log Prefix | Log prefix | Log Prefix |  |
| rename | Character Set | Character Set | character-set | Character Set |  |

### LogMessage

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Log Level | Log Level | log-level | Log Level |  |
| rename | Log prefix | Log Prefix | log-prefix | Log Prefix |  |
| rename | Log message | Log Message | log-message | Log Message |  |

### LookupAttribute

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Lookup Service | Lookup Service | lookup-service | Lookup Service | org.apache.nifi.lookup.StringLookupService |
| rename | Include Empty Values | Include Empty Values | include-empty-values | Include Empty Values |  |

### LookupRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Lookup Service | Lookup Service | lookup-service | Lookup Service | org.apache.nifi.lookup.LookupService |
| rename | Routing Strategy | Routing Strategy | routing-strategy | Routing Strategy |  |
| rename | Record Result Contents | Record Result Contents | result-contents | Record Result Contents |  |
| rename | Record Update Strategy | Record Update Strategy | record-update-strategy | Record Update Strategy |  |
| rename | Result RecordPath | Result RecordPath | result-record-path | Result RecordPath |  |
| rename | Cache Size | Cache Size | record-path-lookup-miss-result-cache-size | Cache Size |  |

### MergeContent

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Metadata Strategy | Metadata Strategy | mergecontent-metadata-strategy | Metadata Strategy |  |
| rename | Maximum number of Bins | Maximum Number of Bins | Maximum number of Bins | Maximum Number of Bins |  |
| rename | Header | Header | Header File | Header |  |
| rename | Footer | Footer | Footer File | Footer |  |
| rename | Demarcator | Demarcator | Demarcator File | Demarcator |  |

### MergeRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Merge Strategy | Merge Strategy | merge-strategy | Merge Strategy |  |
| rename | Correlation Attribute Name | Correlation Attribute Name | correlation-attribute-name | Correlation Attribute Name |  |
| rename | Minimum Number of Records | Minimum Number of Records | min-records | Minimum Number of Records |  |
| rename | Maximum Number of Records | Maximum Number of Records | max-records | Maximum Number of Records |  |
| rename | Minimum Bin Size | Minimum Bin Size | min-bin-size | Minimum Bin Size |  |
| rename | Maximum Bin Size | Maximum Bin Size | max-bin-size | Maximum Bin Size |  |
| rename | Max Bin Age | Max Bin Age | max-bin-age | Max Bin Age |  |
| rename | Maximum Number of Bins | Maximum Number of Bins | max.bin.count | Maximum Number of Bins |  |

### MoveAzureDataLakeStorage

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### Notify

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Release Signal Identifier | Release Signal Identifier | release-signal-id | Release Signal Identifier |  |
| rename | Signal Counter Name | Signal Counter Name | signal-counter-name | Signal Counter Name |  |
| rename | Signal Counter Delta | Signal Counter Delta | signal-counter-delta | Signal Counter Delta |  |
| rename | Signal Buffer Count | Signal Buffer Count | signal-buffer-count | Signal Buffer Count |  |
| rename | Distributed Cache Service | Distributed Cache Service | distributed-cache-service | Distributed Cache Service | org.apache.nifi.distributed.cache.client.AtomicDistributedMapCacheClient |
| rename | Attribute Cache Regex | Attribute Cache Regular Expression | attribute-cache-regex | Attribute Cache Regular Expression |  |

### PackageFlowFile

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Maximum Batch Size | Maximum Batch Size | max-batch-size | Maximum Batch Size |  |

### PaginatedJsonQueryElasticsearch

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Query Definition Style | Query Definition Style | el-rest-query-definition-style | Query Definition Style |  |
| rename | Query | Query | el-rest-query | Query |  |
| rename | Query Clause | Query Clause | el-rest-query-clause | Query Clause |  |
| rename | Size | Size | es-rest-size | Size |  |
| rename | Sort | Sort | es-rest-query-sort | Sort |  |
| rename | Aggregations | Aggregations | es-rest-query-aggs | Aggregations |  |
| rename | Fields | Fields | es-rest-query-fields | Fields |  |
| rename | Script Fields | Script Fields | es-rest-query-script-fields | Script Fields |  |
| rename | Query Attribute | Query Attribute | el-query-attribute | Query Attribute |  |
| rename | Index | Index | el-rest-fetch-index | Index |  |
| rename | Type | Type | el-rest-type | Type |  |
| rename | Client Service | Client Service | el-rest-client-service | Client Service | org.apache.nifi.elasticsearch.ElasticSearchClientService |
| rename | Search Results Split | Search Results Split | el-rest-split-up-hits | Search Results Split |  |
| rename | Search Results Format | Search Results Format | el-rest-format-hits | Search Results Format |  |
| rename | Aggregation Results Split | Aggregation Results Split | el-rest-split-up-aggregations | Aggregation Results Split |  |
| rename | Aggregation Results Format | Aggregation Results Format | el-rest-format-aggregations | Aggregation Results Format |  |
| rename | Output No Hits | Output No Hits | el-rest-output-no-hits | Output No Hits |  |
| rename | Pagination Type | Pagination Type | el-rest-pagination-type | Pagination Type |  |
| rename | Pagination Keep Alive | Pagination Keep Alive | el-rest-pagination-keep-alive | Pagination Keep Alive |  |

### ParseEvtx

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Granularity | Granularity | granularity | Granularity |  |

### ParseNetflowv5

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Parsed fields destination | Parsed Fields Destination | FIELDS_DESTINATION | Parsed Fields Destination |  |

### ParseSyslog5424

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | NIL Policy | NIL Policy | nil_policy | NIL Policy |  |
| rename | Include Message Body in Attributes | Include Message Body in Attributes | include_policy | Include Message Body in Attributes |  |

### PartitionRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |

### PublishGCPubSub

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Project ID | Project ID | gcp-project-id | Project ID |  |
| rename | Topic Name | Topic Name | gcp-pubsub-topic | Topic Name |  |
| rename | Batch Size Threshold | Batch Size Threshold | gcp-pubsub-publish-batch-size | Batch Size Threshold |  |
| rename | Batch Bytes Threshold | Batch Bytes Threshold | gcp-batch-bytes | Batch Bytes Threshold |  |
| rename | Batch Delay Threshold | Batch Delay Threshold | gcp-pubsub-publish-batch-delay | Batch Delay Threshold |  |
| rename | API Endpoint | API Endpoint | api-endpoint | API Endpoint |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### PublishJMS

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Message Body Type | Message Body Type | message-body-type | Message Body Type |  |
| rename | Character Set | Character Set | character-set | Character Set |  |
| rename | Allow Illegal Characters in Header Names | Allow Illegal Characters in Header Names | allow-illegal-chars-in-jms-header-names | Allow Illegal Characters in Header Names |  |
| rename | Attributes to Send as JMS Headers (Regex) | Attributes to Send as JMS Headers | attributes-to-send-as-jms-headers-regex | Attributes to Send as JMS Headers |  |
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | JNDI Initial Context Factory Class | JNDI Initial Context Factory Class | java.naming.factory.initial | JNDI Initial Context Factory Class |  |
| rename | JNDI Provider URL | JNDI Provider URL | java.naming.provider.url | JNDI Provider URL |  |
| rename | JNDI Name of the Connection Factory | JNDI Name of the Connection Factory | connection.factory.name | JNDI Name of the Connection Factory |  |
| rename | JNDI / JMS Client Libraries | JNDI / JMS Client Libraries | naming.factory.libraries | JNDI / JMS Client Libraries |  |
| rename | JNDI Principal | JNDI Principal | java.naming.security.principal | JNDI Principal |  |
| rename | JNDI Credentials | JNDI Credentials | java.naming.security.credentials | JNDI Credentials |  |
| rename | JMS Connection Factory Implementation Class | JMS Connection Factory Implementation Class | cf | JMS Connection Factory Implementation Class |  |
| rename | JMS Client Libraries | JMS Client Libraries | cflib | JMS Client Libraries |  |
| rename | JMS Broker URI | JMS Broker URI | broker | JMS Broker URI |  |
| rename | JMS SSL Context Service | JMS SSL Context Service | SSL Context Service | JMS SSL Context Service | org.apache.nifi.ssl.SSLContextService |

### PublishMQTT

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Session state | Session State | Session state | Session State |  |
| rename | Quality of Service (QoS) | Quality of Service | Quality of Service(QoS) | Quality of Service |  |
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Message Demarcator | Message Demarcator | message-demarcator | Message Demarcator |  |
| rename | Connection Timeout (seconds) | Connection Timeout | Connection Timeout (seconds) | Connection Timeout |  |
| rename | Keep Alive Interval (seconds) | Keep Alive | Keep Alive Interval (seconds) | Keep Alive |  |

### PutAzureBlobStorage_v12

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### PutAzureDataLakeStorage

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### PutAzureEventHub

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Use Azure Managed Identity |  | Use Azure Managed Identity |  |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Authentication Strategy |  | Authentication Strategy |  |
| added |  | Event Hubs Access Token Provider |  | Event Hubs Access Token Provider | org.apache.nifi.oauth2.OAuth2AccessTokenProvider |

### PutAzureQueueStorage_v12

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### PutBigQuery

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Project ID | Project ID | gcp-project-id | Project ID |  |
| rename | BigQuery API Endpoint | BigQuery API Endpoint | bigquery-api-endpoint | BigQuery API Endpoint |  |
| rename | Dataset | Dataset | bq.dataset | Dataset |  |
| rename | Table Name | Table Name | bq.table.name | Table Name |  |
| rename | Record Reader | Record Reader | bq.record.reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Transfer Type | Transfer Type | bq.transfer.type | Transfer Type |  |
| rename | Append Record Count | Append Record Count | bq.append.record.count | Append Record Count |  |
| rename | Number of retries | Number of Retries | gcp-retry-count | Number of Retries |  |
| rename | Skip Invalid Rows | Skip Invalid Rows | bq.skip.invalid.rows | Skip Invalid Rows |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### PutBoxFile

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Box Client Service | Box Client Service | box-client-service | Box Client Service | org.apache.nifi.box.controllerservices.BoxClientService |
| rename | Folder ID | Folder ID | box-folder-id | Folder ID |  |
| rename | Subfolder Name | Subfolder Name | subfolder-name | Subfolder Name |  |
| rename | Create Subfolder | Create Subfolder | create-folder | Create Subfolder |  |
| rename | Filename | Filename | file-name | Filename |  |
| rename | Conflict Resolution Strategy | Conflict Resolution Strategy | conflict-resolution-strategy | Conflict Resolution Strategy |  |
| rename | Chunked Upload Threshold | Chunked Upload Threshold | chunked-upload-threshold | Chunked Upload Threshold |  |

### PutCloudWatchMetric

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### PutDatabaseRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Reader | Record Reader | put-db-record-record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Database Type | Database Type | db-type | Database Type |  |
| rename | Statement Type | Statement Type | put-db-record-statement-type | Statement Type |  |
| rename | Database Connection Pooling Service | Database Connection Pooling Service | put-db-record-dcbp-service | Database Connection Pooling Service | org.apache.nifi.dbcp.DBCPService |
| rename | Database Name | Database Name | put-db-record-catalog-name | Database Name |  |
| rename | Schema Name | Schema Name | put-db-record-schema-name | Schema Name |  |
| rename | Table Name | Table Name | put-db-record-table-name | Table Name |  |
| rename | Binary String Format | Binary String Format | put-db-record-binary-format | Binary String Format |  |
| rename | Translate Field Names | Translate Field Names | put-db-record-translate-field-names | Translate Field Names |  |
| rename | Unmatched Field Behavior | Unmatched Field Behavior | put-db-record-unmatched-field-behavior | Unmatched Field Behavior |  |
| rename | Unmatched Column Behavior | Unmatched Column Behavior | put-db-record-unmatched-column-behavior | Unmatched Column Behavior |  |
| rename | Update Keys | Update Keys | put-db-record-update-keys | Update Keys |  |
| rename | Field Containing SQL | Field Containing SQL | put-db-record-field-containing-sql | Field Containing SQL |  |
| rename | Allow Multiple SQL Statements | Allow Multiple SQL Statements | put-db-record-allow-multiple-statements | Allow Multiple SQL Statements |  |
| rename | Quote Column Identifiers | Quote Column Identifiers | put-db-record-quoted-identifiers | Quote Column Identifiers |  |
| rename | Quote Table Identifiers | Quote Table Identifiers | put-db-record-quoted-table-identifiers | Quote Table Identifiers |  |
| rename | Max Wait Time | Max Wait Time | put-db-record-query-timeout | Max Wait Time |  |
| rename | Rollback On Failure | Rollback On Failure | rollback-on-failure | Rollback On Failure |  |
| rename | Table Schema Cache Size | Table Schema Cache Size | table-schema-cache-size | Table Schema Cache Size |  |
| rename | Maximum Batch Size | Maximum Batch Size | put-db-record-max-batch-size | Maximum Batch Size |  |
| rename | Database Session AutoCommit | Database Session AutoCommit | database-session-autocommit | Database Session AutoCommit |  |

### PutDistributedMapCache

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Cache update strategy | Cache Update Strategy | Cache update strategy | Cache Update Strategy |  |
| rename | Max cache entry size | Max Cache Size | Max cache entry size | Max Cache Size |  |

### PutDropbox

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Dropbox Credential Service | Dropbox Credential Service | dropbox-credential-service | Dropbox Credential Service | org.apache.nifi.dropbox.credentials.service.DropboxCredentialService |
| rename | Folder | Folder | folder | Folder |  |
| rename | Filename | Filename | file-name | Filename |  |
| rename | Conflict Resolution Strategy | Conflict Resolution Strategy | conflict-resolution-strategy | Conflict Resolution Strategy |  |
| rename | Chunked Upload Threshold | Chunked Upload Threshold | chunked-upload-threshold | Chunked Upload Threshold |  |
| rename | Chunked Upload Size | Chunked Upload Size | chunked-upload-size | Chunked Upload Size |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### PutDynamoDB

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| rename | Json Document attribute | Json Document | Json Document attribute | Json Document |  |
| rename | Character set of document | Document Character Set | Character set of document | Document Character Set |  |
| rename | Batch items for each request (between 1 and 50) | Batch Items Per Request | Batch items for each request (between 1 and 50) | Batch Items Per Request |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### PutDynamoDBRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### PutElasticsearchJson

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Identifier Attribute | Identifier Attribute | put-es-json-id-attr | Identifier Attribute |  |
| rename | Index Operation | Index Operation | put-es-record-index-op | Index Operation |  |
| rename | Index | Index | el-rest-fetch-index | Index |  |
| rename | Type | Type | el-rest-type | Type |  |
| rename | Script | Script | put-es-json-script | Script |  |
| rename | Scripted Upsert | Scripted Upsert | put-es-json-scripted-upsert | Scripted Upsert |  |
| rename | Dynamic Templates | Dynamic Templates | put-es-json-dynamic_templates | Dynamic Templates |  |
| rename | Batch Size | Batch Size | put-es-record-batch-size | Batch Size |  |
| rename | Character Set | Character Set | put-es-json-charset | Character Set |  |
| rename | Client Service | Client Service | el-rest-client-service | Client Service | org.apache.nifi.elasticsearch.ElasticSearchClientService |
| rename | Log Error Responses | Log Error Responses | put-es-record-log-error-responses | Log Error Responses |  |
| rename | Output Error Responses | Output Error Responses | put-es-output-error-responses | Output Error Responses |  |
| rename | Treat "Not Found" as Success | Treat Not Found as Success | put-es-not_found-is-error | Treat Not Found as Success |  |

### PutElasticsearchRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Index Operation | Index Operation | put-es-record-index-op | Index Operation |  |
| rename | Index | Index | el-rest-fetch-index | Index |  |
| rename | Type | Type | el-rest-type | Type |  |
| rename | @timestamp Value | Timestamp Value | put-es-record-at-timestamp | Timestamp Value |  |
| rename | Client Service | Client Service | el-rest-client-service | Client Service | org.apache.nifi.elasticsearch.ElasticSearchClientService |
| rename | Record Reader | Record Reader | put-es-record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Batch Size | Batch Size | put-es-record-batch-size | Batch Size |  |
| rename | ID Record Path | ID Record Path | put-es-record-id-path | ID Record Path |  |
| rename | Retain ID (Record Path) | Retain Record Path ID Field | put-es-record-retain-id-field | Retain Record Path ID Field |  |
| rename | Index Operation Record Path | Index Operation Record Path | put-es-record-index-op-path | Index Operation Record Path |  |
| rename | Index Record Path | Index Record Path | put-es-record-index-record-path | Index Record Path |  |
| rename | Type Record Path | Type Record Path | put-es-record-type-record-path | Type Record Path |  |
| rename | @timestamp Record Path | Timestamp Record Path | put-es-record-at-timestamp-path | Timestamp Record Path |  |
| rename | Retain @timestamp (Record Path) | Retain Record Timestamp | put-es-record-retain-at-timestamp-field | Retain Record Timestamp |  |
| rename | Script Record Path | Script Record Path | put-es-record-script-path | Script Record Path |  |
| rename | Scripted Upsert Record Path | Scripted Upsert Record Path | put-es-record-scripted-upsert-path | Scripted Upsert Record Path |  |
| rename | Dynamic Templates Record Path | Dynamic Templates Record Path | put-es-record-dynamic-templates-path | Dynamic Templates Record Path |  |
| rename | Date Format | Date Format | put-es-record-at-timestamp-date-format | Date Format |  |
| rename | Time Format | Time Format | put-es-record-at-timestamp-time-format | Time Format |  |
| rename | Timestamp Format | Timestamp Format | put-es-record-at-timestamp-timestamp-format | Timestamp Format |  |
| rename | Log Error Responses | Log Error Responses | put-es-record-log-error-responses | Log Error Responses |  |
| rename | Output Error Responses | Output Error Responses | put-es-output-error-responses | Output Error Responses |  |
| rename | Result Record Writer | Result Record Writer | put-es-record-error-writer | Result Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Treat "Not Found" as Success | Treat Not Found as Success | put-es-not_found-is-error | Treat Not Found as Success |  |
| rename | Group Results by Bulk Error Type | Group Results by Bulk Error Type | put-es-record-bulk-error-groups | Group Results by Bulk Error Type |  |

### PutEmail

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Authorization Mode | Authorization Mode | authorization-mode | Authorization Mode |  |
| rename | OAuth2 Access Token Provider | OAuth2 Access Token Provider | oauth2-access-token-provider | OAuth2 Access Token Provider | org.apache.nifi.oauth2.OAuth2AccessTokenProvider |
| rename | SMTP STARTTLS | SMTP START TLS | SMTP TLS | SMTP START TLS |  |
| rename | Attributes to Send as Headers (Regex) | Attributes to Send as Headers Regular Expression | attribute-name-regex | Attributes to Send as Headers Regular Expression |  |
| rename | Flow file content as message | FlowFile Content as Message | email-ff-content-as-message | FlowFile Content as Message |  |
| rename | Input Character Set | Input Character Set | input-character-set | Input Character Set |  |

### PutFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| rename | Use UTF-8 Encoding | Use UTF-8 Encoding | ftp-use-utf8 | Use UTF-8 Encoding |  |

### PutGCSObject

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Project ID | Project ID | gcp-project-id | Project ID |  |
| rename | Bucket | Bucket | gcs-bucket | Bucket |  |
| rename | Key | Key | gcs-key | Key |  |
| rename | Content Type | Content Type | gcs-content-type | Content Type |  |
| rename | CRC32C Checksum | CRC32C Checksum | gcs-object-crc32c | CRC32C Checksum |  |
| rename | Object ACL | Object ACL | gcs-object-acl | Object ACL |  |
| rename | Server Side Encryption Key | Server Side Encryption Key | gcs-server-side-encryption-key | Server Side Encryption Key |  |
| rename | Overwrite Object | Overwrite Object | gcs-overwrite-object | Overwrite Object |  |
| rename | Content Disposition Type | Content Disposition Type | gcs-content-disposition-type | Content Disposition Type |  |
| rename | GZIP Compression Enabled | GZIP Compression Enabled | gzip.content.enabled | GZIP Compression Enabled |  |
| rename | Storage API URL | Storage API URL | storage-api-url | Storage API URL |  |
| rename | Number of retries | Number of Retries | gcp-retry-count | Number of Retries |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### PutGoogleDrive

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | GCP Credentials Provider Service | GCP Credentials Provider Service | gcp-credentials-provider-service | GCP Credentials Provider Service | org.apache.nifi.gcp.credentials.service.GCPCredentialsService |
| rename | Folder ID | Folder ID | folder-id | Folder ID |  |
| rename | Filename | Filename | file-name | Filename |  |
| rename | Conflict Resolution Strategy | Conflict Resolution Strategy | conflict-resolution-strategy | Conflict Resolution Strategy |  |
| rename | Chunked Upload Threshold | Chunked Upload Threshold | chunked-upload-threshold | Chunked Upload Threshold |  |
| rename | Chunked Upload Size | Chunked Upload Size | chunked-upload-size | Chunked Upload Size |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| rename | Connect Timeout | Connect Timeout | connect-timeout | Connect Timeout |  |
| rename | Read Timeout | Read Timeout | read-timeout | Read Timeout |  |

### PutGridFS

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Client Service | Client Service | gridfs-client-service | Client Service | org.apache.nifi.mongodb.MongoDBClientService |
| rename | Mongo Database Name | Mongo Database Name | gridfs-database-name | Mongo Database Name |  |
| rename | Bucket Name | Bucket Name | gridfs-bucket-name | Bucket Name |  |
| rename | File Name | File Name | gridfs-file-name | File Name |  |
| rename | File Properties Prefix | File Properties Prefix | putgridfs-properties-prefix | File Properties Prefix |  |
| rename | Enforce Uniqueness | Enforce Uniqueness | putgridfs-enforce-uniqueness | Enforce Uniqueness |  |
| rename | Hash Attribute | Hash Attribute | putgridfs-hash-attribute | Hash Attribute |  |
| rename | Chunk Size | Chunk Size | putgridfs-chunk-size | Chunk Size |  |

### PutKinesisFirehose

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| rename | Max message buffer size | Max Message Buffer Size | Max message buffer size | Max Message Buffer Size |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### PutKinesisStream

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### PutLambda

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Amazon Lambda Qualifier (version) | Amazon Lambda Qualifier | Amazon Lambda Qualifier (version) | Amazon Lambda Qualifier |  |
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### PutMongo

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Client Service | Client Service | mongo-client-service | Client Service | org.apache.nifi.mongodb.MongoDBClientService |
| rename | Update Query | Update Query | putmongo-update-query | Update Query |  |
| rename | Update Mode | Update Mode | put-mongo-update-mode | Update Mode |  |

### PutMongoBulkOperations

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Client Service | Client Service | mongo-client-service | Client Service | org.apache.nifi.mongodb.MongoDBClientService |

### PutMongoRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Client Service | Client Service | mongo-client-service | Client Service | org.apache.nifi.mongodb.MongoDBClientService |
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Batch Size | Batch Size | insert_count | Batch Size |  |
| rename | Ordered | Ordered | ordered | Ordered |  |
| rename | Bypass Validation | Bypass Validation | bypass-validation | Bypass Validation |  |
| rename | Update Key Fields | Update Key Fields | update-key-fields | Update Key Fields |  |
| rename | Update Mode | Update Mode | update-mode | Update Mode |  |

### PutRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Reader | Record Reader | put-record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Destination Service | Record Destination Service | put-record-sink | Record Destination Service | org.apache.nifi.record.sink.RecordSinkService |
| rename | Include Zero Record Results | Include Zero Record Results | put-record-include-zero-record-results | Include Zero Record Results |  |

### PutRedisHashRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Redis Connection Pool | Redis Connection Pool | redis-connection-pool | Redis Connection Pool | org.apache.nifi.redis.RedisConnectionPool |
| rename | Hash Value Record Path | Hash Value Record Path | hash-value-record-path | Hash Value Record Path |  |
| rename | Data Record Path | Data Record Path | data-record-path | Data Record Path |  |
| rename | Character Set | Character Set | charset | Character Set |  |

### PutS3Object

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| deleted | Server Side Encryption |  | Server Side Encryption |  |  |
| deleted | Expiration Time Rule |  | Expiration Time Rule |  |  |
| deleted | Write Permission User List |  | Write Permission User List |  |  |
| deleted | Owner |  | Owner |  |  |
| deleted | Signer Override |  | Signer Override |  |  |
| deleted | Custom Signer Class Name |  | Custom Signer Class Name |  |  |
| deleted | Custom Signer Module Location |  | Custom Signer Module Location |  |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### PutSFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### PutSNS

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Amazon Resource Name (ARN) | Amazon Resource Name | Amazon Resource Name (ARN) | Amazon Resource Name |  |
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### PutSQL

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | SQL Statement | SQL Statement | putsql-sql-statement | SQL Statement |  |
| rename | Database Session AutoCommit | Database Session AutoCommit | database-session-autocommit | Database Session AutoCommit |  |
| rename | Rollback On Failure | Rollback On Failure | rollback-on-failure | Rollback On Failure |  |

### PutSQS

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### PutSalesforceObject

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Salesforce Instance URL | Salesforce Instance URL | salesforce-url | Salesforce Instance URL |  |
| rename | API Version | API Version | salesforce-api-version | API Version |  |
| rename | Read Timeout | Read Timeout | read-timeout | Read Timeout |  |
| rename | OAuth2 Access Token Provider | OAuth2 Access Token Provider | oauth2-access-token-provider | OAuth2 Access Token Provider | org.apache.nifi.oauth2.OAuth2AccessTokenProvider |
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |

### PutSmbFile

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | SMB Dialect | SMB Dialect | smb-dialect | SMB Dialect |  |
| rename | Use Encryption | Use Encryption | use-encryption | Use Encryption |  |
| rename | Enable DFS | Enable DFS | enable-dfs | Enable DFS |  |
| rename | Timeout | Timeout | timeout | Timeout |  |

### PutSplunkHTTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | HTTP Event Collector Port | HTTP Event Collector Port | Port | HTTP Event Collector Port |  |
| rename | HTTP Event Collector Token | HTTP Event Collector Token | Token | HTTP Event Collector Token |  |
| rename | Splunk Request Channel | Splunk Request Channel | request-channel | Splunk Request Channel |  |
| rename | Source | Source | source | Source |  |
| rename | Source Type | Source Type | source-type | Source Type |  |
| rename | Host | Host | host | Host |  |
| rename | Index | Index | index | Index |  |
| rename | Content Type | Content Type | content-type | Content Type |  |
| rename | Character Set | Character Set | character-set | Character Set |  |

### PutWebSocket

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | WebSocket Session Id | WebSocket Session Id | websocket-session-id | WebSocket Session Id |  |
| rename | WebSocket ControllerService Id | WebSocket Controller Service Id | websocket-controller-service-id | WebSocket Controller Service Id |  |
| rename | WebSocket Endpoint Id | WebSocket Endpoint Id | websocket-endpoint-id | WebSocket Endpoint Id |  |
| rename | WebSocket Message Type | WebSocket Message Type | websocket-message-type | WebSocket Message Type |  |

### PutZendeskTicket

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Web Client Service Provider | Web Client Service Provider | web-client-service-provider | Web Client Service Provider | org.apache.nifi.web.client.provider.api.WebClientServiceProvider |
| rename | Subdomain Name | Subdomain Name | zendesk-subdomain | Subdomain Name |  |
| rename | User Name | User Name | zendesk-user | User Name |  |
| rename | Authentication Type | Authentication Type | zendesk-authentication-type-name | Authentication Type |  |
| rename | Authentication Credential | Authentication Credential | zendesk-authentication-value-name | Authentication Credential |  |
| rename | Record Reader | Record Reader | zendesk-record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Comment Body | Comment Body | zendesk-comment-body | Comment Body |  |
| rename | Subject | Subject | zendesk-subject | Subject |  |
| rename | Priority | Priority | zendesk-priority | Priority |  |
| rename | Type | Type | zendesk-type | Type |  |

### QueryDatabaseTable

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Database Type | Database Type | db-fetch-db-type | Database Type |  |
| rename | Additional WHERE clause | Additional WHERE Clause | db-fetch-where-clause | Additional WHERE Clause |  |
| rename | Custom Query | Custom Query | db-fetch-sql-query | Custom Query |  |
| rename | Initial Load Strategy | Initial Load Strategy | initial-load-strategy | Initial Load Strategy |  |
| rename | Max Rows Per Flow File | Max Rows Per Flow File | qdbt-max-rows | Max Rows Per Flow File |  |
| rename | Output Batch Size | Output Batch Size | qdbt-output-batch-size | Output Batch Size |  |
| rename | Maximum Number of Fragments | Maximum Number of Fragments | qdbt-max-frags | Maximum Number of Fragments |  |
| rename | Normalize Table/Column Names | Normalize Table and Column Names | dbf-normalize | Normalize Table and Column Names |  |
| rename | Transaction Isolation Level | Transaction Isolation Level | transaction-isolation-level | Transaction Isolation Level |  |
| rename | Use Avro Logical Types | Use Avro Logical Types | dbf-user-logical-types | Use Avro Logical Types |  |
| rename | Default Decimal Precision | Default Decimal Precision | dbf-default-precision | Default Decimal Precision |  |
| rename | Default Decimal Scale | Default Decimal Scale | dbf-default-scale | Default Decimal Scale |  |

### QueryDatabaseTableRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Database Type | Database Type | db-fetch-db-type | Database Type |  |
| rename | Additional WHERE clause | Additional WHERE Clause | db-fetch-where-clause | Additional WHERE Clause |  |
| rename | Custom Query | Custom Query | db-fetch-sql-query | Custom Query |  |
| rename | Record Writer | Record Writer | qdbtr-record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Initial Load Strategy | Initial Load Strategy | initial-load-strategy | Initial Load Strategy |  |
| rename | Max Rows Per Flow File | Max Rows Per Flow File | qdbt-max-rows | Max Rows Per Flow File |  |
| rename | Output Batch Size | Output Batch Size | qdbt-output-batch-size | Output Batch Size |  |
| rename | Maximum Number of Fragments | Maximum Number of Fragments | qdbt-max-frags | Maximum Number of Fragments |  |
| rename | Normalize Table/Column Names | Normalize Table/Column Names | qdbtr-normalize | Normalize Table/Column Names |  |
| rename | Use Avro Logical Types | Use Avro Logical Types | dbf-user-logical-types | Use Avro Logical Types |  |
| rename | Default Decimal Precision | Default Decimal Precision | dbf-default-precision | Default Decimal Precision |  |
| rename | Default Decimal Scale | Default Decimal Scale | dbf-default-scale | Default Decimal Scale |  |

### QueryRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Include Zero Record FlowFiles | Include Zero Record FlowFiles | include-zero-record-flowfiles | Include Zero Record FlowFiles |  |
| rename | Default Decimal Precision | Default Decimal Precision | dbf-default-precision | Default Decimal Precision |  |
| rename | Default Decimal Scale | Default Decimal Scale | dbf-default-scale | Default Decimal Scale |  |

### QuerySalesforceObject

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Salesforce Instance URL | Salesforce Instance URL | salesforce-url | Salesforce Instance URL |  |
| rename | API Version | API Version | salesforce-api-version | API Version |  |
| rename | Query Type | Query Type | query-type | Query Type |  |
| rename | Custom SOQL Query | Custom SOQL Query | custom-soql-query | Custom SOQL Query |  |
| rename | sObject Name | sObject Name | sobject-name | sObject Name |  |
| rename | Field Names | Field Names | field-names | Field Names |  |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Age Field | Age Field | age-field | Age Field |  |
| rename | Initial Age Start Time | Initial Age Start Time | initial-age-filter | Initial Age Start Time |  |
| rename | Age Delay | Age Delay | age-delay | Age Delay |  |
| rename | Custom WHERE Condition | Custom WHERE Condition | custom-where-condition | Custom WHERE Condition |  |
| rename | Include Deleted Records | Include Deleted Records | include-deleted-records | Include Deleted Records |  |
| rename | Read Timeout | Read Timeout | read-timeout | Read Timeout |  |
| rename | Create Zero Record FlowFiles | Create Zero Record FlowFiles | create-zero-record-files | Create Zero Record FlowFiles |  |
| rename | OAuth2 Access Token Provider | OAuth2 Access Token Provider | oauth2-access-token-provider | OAuth2 Access Token Provider | org.apache.nifi.oauth2.OAuth2AccessTokenProvider |

### QuerySplunkIndexingStatus

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | HTTP Event Collector Port | HTTP Event Collector Port | Port | HTTP Event Collector Port |  |
| rename | HTTP Event Collector Token | HTTP Event Collector Token | Token | HTTP Event Collector Token |  |
| rename | Splunk Request Channel | Splunk Request Channel | request-channel | Splunk Request Channel |  |
| rename | Maximum Waiting Time | Maximum Waiting Time | ttl | Maximum Waiting Time |  |
| rename | Maximum Query Size | Maximum Query Size | max-query-size | Maximum Query Size |  |

### ReplaceText

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Search Value | Search Value | Regular Expression | Search Value |  |

### RetryFlowFile

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Retry Attribute | Retry Attribute | retry-attribute | Retry Attribute |  |
| rename | Maximum Retries | Maximum Retries | maximum-retries | Maximum Retries |  |
| rename | Penalize Retries | Penalize Retries | penalize-retries | Penalize Retries |  |
| rename | Fail on Non-numerical Overwrite | Fail on Nonnumerical Overwrite | Fail on Non-numerical Overwrite | Fail on Nonnumerical Overwrite |  |
| rename | Reuse Mode | Reuse Mode | reuse-mode | Reuse Mode |  |

### RunMongoAggregation

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Client Service | Client Service | mongo-client-service | Client Service | org.apache.nifi.mongodb.MongoDBClientService |
| rename | Character Set | Character Set | mongo-charset | Character Set |  |
| rename | Query | Query | mongo-agg-query | Query |  |
| rename | Allow Disk Use | Allow Disk Use | allow-disk-use | Allow Disk Use |  |
| rename | JSON Type | JSON Type | json-type | JSON Type |  |
| rename | Query Output Attribute | Query Output Attribute | mongo-query-attribute | Query Output Attribute |  |
| rename | Results Per FlowFile | Results Per FlowFile | results-per-flowfile | Results Per FlowFile |  |
| rename | Date Format | Date Format | mongo-date-format | Date Format |  |

### SampleRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Sampling Strategy | Sampling Strategy | sample-record-sampling-strategy | Sampling Strategy |  |
| rename | Sampling Interval | Sampling Interval | sample-record-interval | Sampling Interval |  |
| rename | Sampling Range | Sampling Range | sample-record-range | Sampling Range |  |
| rename | Sampling Probability | Sampling Probability | sample-record-probability | Sampling Probability |  |
| rename | Reservoir Size | Reservoir Size | sample-record-reservoir | Reservoir Size |  |
| rename | Random Seed | Random Seed | sample-record-random-seed | Random Seed |  |

### SearchElasticsearch

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Query Definition Style | Query Definition Style | el-rest-query-definition-style | Query Definition Style |  |
| rename | Query | Query | el-rest-query | Query |  |
| rename | Restart On Finish? | Restart On Finish | restart-on-finish | Restart On Finish |  |
| rename | Query Clause | Query Clause | el-rest-query-clause | Query Clause |  |
| rename | Size | Size | es-rest-size | Size |  |
| rename | Sort | Sort | es-rest-query-sort | Sort |  |
| rename | Aggregations | Aggregations | es-rest-query-aggs | Aggregations |  |
| rename | Fields | Fields | es-rest-query-fields | Fields |  |
| rename | Script Fields | Script Fields | es-rest-query-script-fields | Script Fields |  |
| rename | Query Attribute | Query Attribute | el-query-attribute | Query Attribute |  |
| rename | Index | Index | el-rest-fetch-index | Index |  |
| rename | Type | Type | el-rest-type | Type |  |
| rename | Client Service | Client Service | el-rest-client-service | Client Service | org.apache.nifi.elasticsearch.ElasticSearchClientService |
| rename | Search Results Split | Search Results Split | el-rest-split-up-hits | Search Results Split |  |
| rename | Search Results Format | Search Results Format | el-rest-format-hits | Search Results Format |  |
| rename | Aggregation Results Split | Aggregation Results Split | el-rest-split-up-aggregations | Aggregation Results Split |  |
| rename | Aggregation Results Format | Aggregation Results Format | el-rest-format-aggregations | Aggregation Results Format |  |
| rename | Output No Hits | Output No Hits | el-rest-output-no-hits | Output No Hits |  |
| rename | Pagination Type | Pagination Type | el-rest-pagination-type | Pagination Type |  |
| rename | Pagination Keep Alive | Pagination Keep Alive | el-rest-pagination-keep-alive | Pagination Keep Alive |  |

### SendTrapSNMP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | SNMP Manager Host | SNMP Manager Host | snmp-trap-manager-host | SNMP Manager Host |  |
| rename | SNMP Manager Port | SNMP Manager Port | snmp-trap-manager-port | SNMP Manager Port |  |
| rename | SNMP Version | SNMP Version | snmp-version | SNMP Version |  |
| rename | SNMP Community | SNMP Community | snmp-community | SNMP Community |  |
| rename | SNMP Security Level | SNMP Security Level | snmp-security-level | SNMP Security Level |  |
| rename | SNMP Security Name | SNMP Security Name | snmp-security-name | SNMP Security Name |  |
| rename | SNMP Authentication Protocol | SNMP Authentication Protocol | snmp-authentication-protocol | SNMP Authentication Protocol |  |
| rename | SNMP Authentication Passphrase | SNMP Authentication Passphrase | snmp-authentication-passphrase | SNMP Authentication Passphrase |  |
| rename | SNMP Privacy Protocol | SNMP Privacy Protocol | snmp-private-protocol | SNMP Privacy Protocol |  |
| rename | SNMP Privacy Passphrase | SNMP Privacy Passphrase | snmp-private-protocol-passphrase | SNMP Privacy Passphrase |  |
| rename | Number of Retries | Number of Retries | snmp-retries | Number of Retries |  |
| rename | Timeout (ms) | Timeout | snmp-timeout | Timeout |  |
| rename | Enterprise OID | Enterprise OID | snmp-trap-enterprise-oid | Enterprise OID |  |
| rename | SNMP Trap Agent Address | SNMP Trap Agent Address | snmp-trap-agent-address | SNMP Trap Agent Address |  |
| rename | Generic Trap Type | Generic Trap Type | snmp-trap-generic-type | Generic Trap Type |  |
| rename | Specific Trap Type | Specific Trap Type | snmp-trap-specific-type | Specific Trap Type |  |
| rename | Trap OID Value | Trap OID Value | snmp-trap-oid-value | Trap OID Value |  |

### SetSNMP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | SNMP Agent Hostname | SNMP Agent Hostname | snmp-hostname | SNMP Agent Hostname |  |
| rename | SNMP Agent Port | SNMP Agent Port | snmp-port | SNMP Agent Port |  |
| rename | SNMP Version | SNMP Version | snmp-version | SNMP Version |  |
| rename | SNMP Community | SNMP Community | snmp-community | SNMP Community |  |
| rename | SNMP Security Level | SNMP Security Level | snmp-security-level | SNMP Security Level |  |
| rename | SNMP Security Name | SNMP Security Name | snmp-security-name | SNMP Security Name |  |
| rename | SNMP Authentication Protocol | SNMP Authentication Protocol | snmp-authentication-protocol | SNMP Authentication Protocol |  |
| rename | SNMP Authentication Passphrase | SNMP Authentication Passphrase | snmp-authentication-passphrase | SNMP Authentication Passphrase |  |
| rename | SNMP Privacy Protocol | SNMP Privacy Protocol | snmp-private-protocol | SNMP Privacy Protocol |  |
| rename | SNMP Privacy Passphrase | SNMP Privacy Passphrase | snmp-private-protocol-passphrase | SNMP Privacy Passphrase |  |
| rename | Number of Retries | Number of Retries | snmp-retries | Number of Retries |  |
| rename | Timeout (ms) | Timeout | snmp-timeout | Timeout |  |

### SignContentPGP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | File Encoding | File Encoding | file-encoding | File Encoding |  |
| rename | Hash Algorithm | Hash Algorithm | hash-algorithm | Hash Algorithm |  |
| rename | Signing Strategy | Signing Strategy | signing-strategy | Signing Strategy |  |
| rename | Private Key Service | Private Key Service | private-key-service | Private Key Service | org.apache.nifi.pgp.service.api.PGPPrivateKeyService |
| rename | Private Key ID | Private Key ID | private-key-id | Private Key ID |  |

### SplitExcel

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Input File Type |  | Input File Type |  |

### StartAwsPollyJob

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| added |  | Custom Region |  | Custom Region |  |

### StartAwsTextractJob

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| added |  | Custom Region |  | Custom Region |  |

### StartAwsTranscribeJob

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| added |  | Custom Region |  | Custom Region |  |

### StartAwsTranslateJob

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| added |  | Custom Region |  | Custom Region |  |

### StartGcpVisionAnnotateFilesOperation

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | JSON Payload | JSON Payload | json-payload | JSON Payload |  |
| rename | GCP Credentials Provider Service | GCP Credentials Provider Service | gcp-credentials-provider-service | GCP Credentials Provider Service | org.apache.nifi.gcp.credentials.service.GCPCredentialsService |
| rename | Output Bucket | Output Bucket | output-bucket | Output Bucket |  |
| rename | Vision Feature Type | Vision Feature Type | vision-feature-type | Vision Feature Type |  |

### StartGcpVisionAnnotateImagesOperation

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | JSON Payload | JSON Payload | json-payload | JSON Payload |  |
| rename | GCP Credentials Provider Service | GCP Credentials Provider Service | gcp-credentials-provider-service | GCP Credentials Provider Service | org.apache.nifi.gcp.credentials.service.GCPCredentialsService |
| rename | Output Bucket | Output Bucket | output-bucket | Output Bucket |  |
| rename | Vision Feature Type | Vision Feature Type | vision-feature-type | Vision Feature Type |  |

### TagS3Object

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| deleted | Signer Override |  | Signer Override |  |  |
| deleted | Custom Signer Class Name |  | Custom Signer Class Name |  |  |
| deleted | Custom Signer Module Location |  | Custom Signer Module Location |  |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Custom Region |  | Custom Region |  |

### TailFile

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Tailing mode | Tailing Mode | tail-mode | Tailing Mode |  |
| rename | File(s) to Tail | Files to Tail | File to Tail | Files to Tail |  |
| rename | Base directory | Base Directory | tail-base-directory | Base Directory |  |
| rename | State Location | State Location | File Location | State Location |  |
| rename | Recursive lookup | Recursive Lookup | tailfile-recursive-lookup | Recursive Lookup |  |
| rename | Lookup frequency | Lookup Frequency | tailfile-lookup-frequency | Lookup Frequency |  |
| rename | Maximum age | Maximum Age | tailfile-maximum-age | Maximum Age |  |
| rename | Reread when NUL encountered | Reread on NUL Encountered | reread-on-nul | Reread on NUL Encountered |  |
| rename | Pre-Allocated Buffer Size | Preallocated Buffer Size | pre-allocated-buffer-size | Preallocated Buffer Size |  |

### TransformXml

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | XSLT file name | XSLT File Name | XSLT file name | XSLT File Name |  |
| rename | XSLT Lookup | XSLT Lookup | xslt-controller | XSLT Lookup | org.apache.nifi.lookup.StringLookupService |
| rename | XSLT Lookup key | XSLT Lookup Key | xslt-controller-key | XSLT Lookup Key |  |
| rename | Indent | Indent | indent-output | Indent |  |
| rename | Secure processing | Secure Processing | secure-processing | Secure Processing |  |
| rename | Cache size | Cache Size | cache-size | Cache Size |  |
| rename | Cache TTL after last access | Cache Duration | cache-ttl-after-last-access | Cache Duration |  |

### UnpackContent

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Allow Stored Entries With Data Descriptor | Allow Stored Entries With Data Descriptor | allow-stored-entries-wdd | Allow Stored Entries With Data Descriptor |  |

### UpdateAttribute

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Cache Value Lookup Cache Size | Cache Value Lookup Cache Size | canonical-value-lookup-cache-size | Cache Value Lookup Cache Size |  |

### UpdateBoxFileMetadataInstance

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Box Client Service | Box Client Service | box-client-service | Box Client Service | org.apache.nifi.box.controllerservices.BoxClientService |

### UpdateByQueryElasticsearch

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Query Definition Style | Query Definition Style | el-rest-query-definition-style | Query Definition Style |  |
| rename | Query | Query | el-rest-query | Query |  |
| rename | Query Clause | Query Clause | el-rest-query-clause | Query Clause |  |
| rename | Script | Script | el-rest-script | Script |  |
| rename | Query Attribute | Query Attribute | el-query-attribute | Query Attribute |  |
| rename | Index | Index | el-rest-fetch-index | Index |  |
| rename | Type | Type | el-rest-type | Type |  |
| rename | Client Service | Client Service | el-rest-client-service | Client Service | org.apache.nifi.elasticsearch.ElasticSearchClientService |

### UpdateCounter

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Counter Name | Counter Name | counter-name | Counter Name |  |
| rename | Delta | Delta | delta | Delta |  |

### UpdateDatabaseTable

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Database Connection Pooling Service | Database Connection Pooling Service | updatedatabasetable-dbcp-service | Database Connection Pooling Service | org.apache.nifi.dbcp.DBCPService |
| rename | Database Type | Database Type | db-type | Database Type |  |
| rename | Catalog Name | Catalog Name | updatedatabasetable-catalog-name | Catalog Name |  |
| rename | Schema Name | Schema Name | updatedatabasetable-schema-name | Schema Name |  |
| rename | Table Name | Table Name | updatedatabasetable-table-name | Table Name |  |
| rename | Create Table Strategy | Create Table Strategy | updatedatabasetable-create-table | Create Table Strategy |  |
| rename | Primary Key Fields | Primary Key Fields | updatedatabasetable-primary-keys | Primary Key Fields |  |
| rename | Translate Field Names | Translate Field Names | updatedatabasetable-translate-field-names | Translate Field Names |  |
| rename | Update Field Names | Update Field Names | updatedatabasetable-update-field-names | Update Field Names |  |
| rename | Record Writer | Record Writer | updatedatabasetable-record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Quote Table Identifiers | Quote Table Identifiers | updatedatabasetable-quoted-table-identifiers | Quote Table Identifiers |  |
| rename | Quote Column Identifiers | Quote Column Identifiers | updatedatabasetable-quoted-column-identifiers | Quote Column Identifiers |  |
| rename | Query Timeout | Query Timeout | updatedatabasetable-query-timeout | Query Timeout |  |

### ValidateCsv

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Schema | Schema | validate-csv-schema | Schema |  |
| rename | Header | Header | validate-csv-header | Header |  |
| rename | Delimiter character | Delimiter Character | validate-csv-delimiter | Delimiter Character |  |
| rename | Quote character | Quote Character | validate-csv-quote | Quote Character |  |
| rename | End of line symbols | End of Line Symbols | validate-csv-eol | End of Line Symbols |  |
| rename | Validation strategy | Validation Strategy | validate-csv-strategy | Validation Strategy |  |
| rename | Include all violations | Include Violations | validate-csv-violations | Include Violations |  |

### ValidateRecord

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Reader | Record Reader | record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Record Writer for Invalid Records | Record Writer for Invalid Records | invalid-record-writer | Record Writer for Invalid Records | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Schema Access Strategy | Schema Access Strategy | schema-access-strategy | Schema Access Strategy |  |
| rename | Schema Registry | Schema Registry | schema-registry | Schema Registry | org.apache.nifi.schemaregistry.services.SchemaRegistry |
| rename | Schema Name | Schema Name | schema-name | Schema Name |  |
| rename | Schema Branch | Schema Branch | schema-branch | Schema Branch |  |
| rename | Schema Version | Schema Version | schema-version | Schema Version |  |
| rename | Schema Text | Schema Text | schema-text | Schema Text |  |
| rename | Allow Extra Fields | Allow Extra Fields | allow-extra-fields | Allow Extra Fields |  |
| rename | Strict Type Checking | Strict Type Checking | strict-type-checking | Strict Type Checking |  |
| rename | Force Types From Reader's Schema | Force Types From Reader Schema | coerce-types | Force Types From Reader Schema |  |
| rename | Validation Details Attribute Name | Validation Details Attribute Name | validation-details-attribute-name | Validation Details Attribute Name |  |
| rename | Maximum Validation Details Length | Maximum Validation Details Length | maximum-validation-details-length | Maximum Validation Details Length |  |

### VerifyContentMAC

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Message Authentication Code Algorithm | Message Authentication Code Algorithm | mac-algorithm | Message Authentication Code Algorithm |  |
| rename | Message Authentication Code Encoding | Message Authentication Code Encoding | message-authentication-code-encoding | Message Authentication Code Encoding |  |
| rename | Message Authentication Code | Message Authentication Code | message-authentication-code | Message Authentication Code |  |
| rename | Secret Key Encoding | Secret Key Encoding | secret-key-encoding | Secret Key Encoding |  |
| rename | Secret Key | Secret Key | secret-key | Secret Key |  |

### VerifyContentPGP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Public Key Service | Public Key Service | public-key-service | Public Key Service | org.apache.nifi.pgp.service.api.PGPPublicKeyService |

### Wait

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Release Signal Identifier | Release Signal Identifier | release-signal-id | Release Signal Identifier |  |
| rename | Target Signal Count | Target Signal Count | target-signal-count | Target Signal Count |  |
| rename | Signal Counter Name | Signal Counter Name | signal-counter-name | Signal Counter Name |  |
| rename | Wait Buffer Count | Wait Buffer Count | wait-buffer-count | Wait Buffer Count |  |
| rename | Releasable FlowFile Count | Releasable FlowFile Count | releasable-flowfile-count | Releasable FlowFile Count |  |
| rename | Expiration Duration | Expiration Duration | expiration-duration | Expiration Duration |  |
| rename | Distributed Cache Service | Distributed Cache Service | distributed-cache-service | Distributed Cache Service | org.apache.nifi.distributed.cache.client.AtomicDistributedMapCacheClient |
| rename | Attribute Copy Mode | Attribute Copy Mode | attribute-copy-mode | Attribute Copy Mode |  |
| rename | Wait Mode | Wait Mode | wait-mode | Wait Mode |  |
| rename | Wait Penalty Duration | Wait Penalty Duration | wait-penalty-duration | Wait Penalty Duration |  |

## Controller Services

### ADLSCredentialsControllerService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### AWSCredentialsProviderControllerService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Assume Role STS Signer Override |  | Assume Role STS Signer Override |  |  |
| deleted | Custom Signer Class Name |  | Custom Signer Class Name |  |  |
| deleted | Custom Signer Module Location |  | Custom Signer Module Location |  |  |
| added |  | OAuth2 Access Token Provider |  | OAuth2 Access Token Provider | org.apache.nifi.oauth2.OAuth2AccessTokenProvider |

### AmazonGlueSchemaRegistry

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### AmazonMSKConnectionService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | AWS Web Identity Token Provider |  | AWS Web Identity Token Provider | org.apache.nifi.oauth2.OAuth2AccessTokenProvider |
| added |  | AWS Web Identity Session Time |  | AWS Web Identity Session Time |  |
| added |  | AWS Web Identity STS Region |  | AWS Web Identity STS Region |  |
| added |  | AWS Web Identity STS Endpoint |  | AWS Web Identity STS Endpoint |  |
| added |  | AWS Web Identity SSL Context Provider |  | AWS Web Identity SSL Context Provider | org.apache.nifi.ssl.SSLContextProvider |

### AvroReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Schema Access Strategy | Schema Access Strategy | schema-access-strategy | Schema Access Strategy |  |
| rename | Schema Registry | Schema Registry | schema-registry | Schema Registry | org.apache.nifi.schemaregistry.services.SchemaRegistry |
| rename | Schema Name | Schema Name | schema-name | Schema Name |  |
| rename | Schema Version | Schema Version | schema-version | Schema Version |  |
| rename | Schema Branch | Schema Branch | schema-branch | Schema Branch |  |
| rename | Schema Text | Schema Text | schema-text | Schema Text |  |
| rename | Schema Reference Reader | Schema Reference Reader | schema-reference-reader | Schema Reference Reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |
| rename | Cache Size | Cache Size | cache-size | Cache Size |  |

### AvroRecordSetWriter

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Schema Cache | Schema Cache | schema-cache | Schema Cache | org.apache.nifi.serialization.RecordSchemaCacheService |
| rename | Schema Access Strategy | Schema Access Strategy | schema-access-strategy | Schema Access Strategy |  |
| rename | Schema Registry | Schema Registry | schema-registry | Schema Registry | org.apache.nifi.schemaregistry.services.SchemaRegistry |
| rename | Schema Name | Schema Name | schema-name | Schema Name |  |
| rename | Schema Version | Schema Version | schema-version | Schema Version |  |
| rename | Schema Branch | Schema Branch | schema-branch | Schema Branch |  |
| rename | Schema Text | Schema Text | schema-text | Schema Text |  |
| rename | Schema Reference Reader | Schema Reference Reader | schema-reference-reader | Schema Reference Reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |
| rename | Compression Format | Compression Format | compression-format | Compression Format |  |
| rename | Cache Size | Cache Size | cache-size | Cache Size |  |
| rename | Encoder Pool Size | Encoder Pool Size | encoder-pool-size | Encoder Pool Size |  |

### AvroSchemaRegistry

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Validate Field Names | Validate Field Names | avro-reg-validated-field-names | Validate Field Names |  |

### AzureEventHubRecordSink

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Writer | Record Writer | record-sink-record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |

### AzureStorageCredentialsControllerService_v12

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### CEFReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Schema Access Strategy | Schema Access Strategy | schema-access-strategy | Schema Access Strategy |  |
| rename | Schema Registry | Schema Registry | schema-registry | Schema Registry | org.apache.nifi.schemaregistry.services.SchemaRegistry |
| rename | Schema Name | Schema Name | schema-name | Schema Name |  |
| rename | Schema Version | Schema Version | schema-version | Schema Version |  |
| rename | Schema Branch | Schema Branch | schema-branch | Schema Branch |  |
| rename | Schema Text | Schema Text | schema-text | Schema Text |  |
| rename | Schema Reference Reader | Schema Reference Reader | schema-reference-reader | Schema Reference Reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |
| rename | Raw Message Field | Raw Message Field | raw-message-field | Raw Message Field |  |
| rename | Invalid Field | Invalid Field | invalid-message-field | Invalid Field |  |
| rename | DateTime Locale | DateTime Locale | datetime-representation | DateTime Locale |  |
| rename | Inference Strategy | Inference Strategy | inference-strategy | Inference Strategy |  |
| rename | Schema Inference Cache | Schema Inference Cache | schema-inference-cache | Schema Inference Cache | org.apache.nifi.serialization.RecordSchemaCacheService |
| rename | Accept empty extensions | Accept Empty Extensions | accept-empty-extensions | Accept Empty Extensions |  |

### CSVReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Schema Access Strategy | Schema Access Strategy | schema-access-strategy | Schema Access Strategy |  |
| rename | Schema Registry | Schema Registry | schema-registry | Schema Registry | org.apache.nifi.schemaregistry.services.SchemaRegistry |
| rename | Schema Name | Schema Name | schema-name | Schema Name |  |
| rename | Schema Version | Schema Version | schema-version | Schema Version |  |
| rename | Schema Branch | Schema Branch | schema-branch | Schema Branch |  |
| rename | Schema Text | Schema Text | schema-text | Schema Text |  |
| rename | Schema Reference Reader | Schema Reference Reader | schema-reference-reader | Schema Reference Reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |
| rename | CSV Parser | CSV Parser | csv-reader-csv-parser | CSV Parser |  |
| rename | Treat First Line as Header | Treat First Line as Header | Skip Header Line | Treat First Line as Header |  |
| rename | Ignore CSV Header Column Names | Ignore CSV Header Column Names | ignore-csv-header | Ignore CSV Header Column Names |  |
| rename | Character Set | Character Set | csvutils-character-set | Character Set |  |
| rename | Allow Duplicate Header Names | Allow Duplicate Header Names | csvutils-allow-duplicate-header-names | Allow Duplicate Header Names |  |
| rename | Trim double quote | Trim Double Quote | Trim double quote | Trim Double Quote |  |

### CSVRecordLookupService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | CSV File | CSV File | csv-file | CSV File |  |
| rename | Lookup Key Column | Lookup Key Column | lookup-key-column | Lookup Key Column |  |
| rename | Ignore Duplicates | Ignore Duplicates | ignore-duplicates | Ignore Duplicates |  |

### CSVRecordSetWriter

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Schema Cache | Schema Cache | schema-cache | Schema Cache | org.apache.nifi.serialization.RecordSchemaCacheService |
| rename | Schema Access Strategy | Schema Access Strategy | schema-access-strategy | Schema Access Strategy |  |
| rename | Schema Registry | Schema Registry | schema-registry | Schema Registry | org.apache.nifi.schemaregistry.services.SchemaRegistry |
| rename | Schema Name | Schema Name | schema-name | Schema Name |  |
| rename | Schema Version | Schema Version | schema-version | Schema Version |  |
| rename | Schema Branch | Schema Branch | schema-branch | Schema Branch |  |
| rename | Schema Text | Schema Text | schema-text | Schema Text |  |
| rename | Schema Reference Reader | Schema Reference Reader | schema-reference-reader | Schema Reference Reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |
| rename | CSV Writer | CSV Writer | csv-writer | CSV Writer |  |
| rename | Character Set | Character Set | csvutils-character-set | Character Set |  |

### ConfluentSchemaRegistry

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Schema Registry URLs | Schema Registry URLs | url | Schema Registry URLs |  |
| rename | SSL Context Service | SSL Context Service | ssl-context | SSL Context Service | org.apache.nifi.ssl.SSLContextProvider |
| rename | Communications Timeout | Communications Timeout | timeout | Communications Timeout |  |
| rename | Cache Size | Cache Size | cache-size | Cache Size |  |
| rename | Cache Expiration | Cache Expiration | cache-expiration | Cache Expiration |  |
| rename | Authentication Type | Authentication Type | authentication-type | Authentication Type |  |
| rename | Username | Username | username | Username |  |
| rename | Password | Password | password | Password |  |

### DBCPConnectionPool

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Database Driver Location(s) | Database Driver Locations | database-driver-locations | Database Driver Locations |  |
| rename | Kerberos User Service | Kerberos User Service | kerberos-user-service | Kerberos User Service | org.apache.nifi.kerberos.KerberosUserService |
| rename | Validation query | Validation Query | Validation-query | Validation Query |  |
| rename | Minimum Idle Connections | Minimum Idle Connections | dbcp-min-idle-conns | Minimum Idle Connections |  |
| rename | Max Idle Connections | Maximum Idle Connections | dbcp-max-idle-conns | Maximum Idle Connections |  |
| rename | Max Connection Lifetime | Maximum Connection Lifetime | dbcp-max-conn-lifetime | Maximum Connection Lifetime |  |
| rename | Time Between Eviction Runs | Time Between Eviction Runs | dbcp-time-between-eviction-runs | Time Between Eviction Runs |  |
| rename | Minimum Evictable Idle Time | Minimum Evictable Idle Time | dbcp-min-evictable-idle-time | Minimum Evictable Idle Time |  |
| rename | Soft Minimum Evictable Idle Time | Soft Minimum Evictable Idle Time | dbcp-soft-min-evictable-idle-time | Soft Minimum Evictable Idle Time |  |
| added |  | Password Source |  | Password Source |  |
| added |  | Database Password Provider |  | Database Password Provider | org.apache.nifi.dbcp.api.DatabasePasswordProvider |

### DatabaseRecordLookupService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Database Connection Pooling Service | Database Connection Pooling Service | dbrecord-lookup-dbcp-service | Database Connection Pooling Service | org.apache.nifi.dbcp.DBCPService |
| rename | Table Name | Table Name | dbrecord-lookup-table-name | Table Name |  |
| rename | Lookup Key Column | Lookup Key Column | dbrecord-lookup-key-column | Lookup Key Column |  |
| rename | Lookup Value Columns | Lookup Value Columns | dbrecord-lookup-value-columns | Lookup Value Columns |  |
| rename | Cache Size | Cache Size | dbrecord-lookup-cache-size | Cache Size |  |
| rename | Clear Cache on Enabled | Clear Cache on Enabled | dbrecord-lookup-clear-cache-on-enabled | Clear Cache on Enabled |  |
| rename | Default Decimal Precision | Default Decimal Precision | dbf-default-precision | Default Decimal Precision |  |
| rename | Default Decimal Scale | Default Decimal Scale | dbf-default-scale | Default Decimal Scale |  |

### DatabaseRecordSink

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Database Connection Pooling Service | Database Connection Pooling Service | db-record-sink-dcbp-service | Database Connection Pooling Service | org.apache.nifi.dbcp.DBCPService |
| rename | Catalog Name | Catalog Name | db-record-sink-catalog-name | Catalog Name |  |
| rename | Schema Name | Schema Name | db-record-sink-schema-name | Schema Name |  |
| rename | Table Name | Table Name | db-record-sink-table-name | Table Name |  |
| rename | Translate Field Names | Translate Field Names | db-record-sink-translate-field-names | Translate Field Names |  |
| rename | Unmatched Field Behavior | Unmatched Field Behavior | db-record-sink-unmatched-field-behavior | Unmatched Field Behavior |  |
| rename | Unmatched Column Behavior | Unmatched Column Behavior | db-record-sink-unmatched-column-behavior | Unmatched Column Behavior |  |
| rename | Quote Column Identifiers | Quote Column Identifiers | db-record-sink-quoted-identifiers | Quote Column Identifiers |  |
| rename | Quote Table Identifiers | Quote Table Identifiers | db-record-sink-quoted-table-identifiers | Quote Table Identifiers |  |
| rename | Max Wait Time | Max Wait Time | db-record-sink-query-timeout | Max Wait Time |  |

### DistributedMapCacheLookupService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Distributed Cache Service | Distributed Cache Service | distributed-map-cache-service | Distributed Cache Service | org.apache.nifi.distributed.cache.client.DistributedMapCacheClient |
| rename | Character Encoding | Character Encoding | character-encoding | Character Encoding |  |

### ElasticSearchClientServiceImpl

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | HTTP Hosts | HTTP Hosts | el-cs-http-hosts | HTTP Hosts |  |
| rename | Path Prefix | Path Prefix | el-cs-path-prefix | Path Prefix |  |
| rename | Authorization Scheme | Authorization Scheme | authorization-scheme | Authorization Scheme |  |
| rename | Username | Username | el-cs-username | Username |  |
| rename | Password | Password | el-cs-password | Password |  |
| rename | API Key ID | API Key ID | api-key-id | API Key ID |  |
| rename | API Key | API Key | api-key | API Key |  |
| rename | JWT Shared Secret | JWT Shared Secret | jwt-shared-secret | JWT Shared Secret |  |
| rename | OAuth2 Access Token Provider | OAuth2 Access Token Provider | el-cs-oauth2-token-provider | OAuth2 Access Token Provider | org.apache.nifi.oauth2.OAuth2AccessTokenProvider |
| rename | Run As User | Run As User | el-cs-run-as-user | Run As User |  |
| rename | SSL Context Service | SSL Context Service | el-cs-ssl-context-service | SSL Context Service | org.apache.nifi.ssl.SSLContextProvider |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| rename | Connect timeout | Connect Timeout | el-cs-connect-timeout | Connect Timeout |  |
| rename | Read timeout | Read Timeout | el-cs-socket-timeout | Read Timeout |  |
| rename | Charset | Character Set | el-cs-charset | Character Set |  |
| rename | Suppress Null/Empty Values | Suppress Null and Empty Values | el-cs-suppress-nulls | Suppress Null and Empty Values |  |
| rename | Enable Compression | Enable Compression | el-cs-enable-compression | Enable Compression |  |
| rename | Send Meta Header | Send Meta Header | el-cs-send-meta-header | Send Meta Header |  |
| rename | Strict Deprecation | Strict Deprecation | el-cs-strict-deprecation | Strict Deprecation |  |
| rename | Node Selector | Node Selector | el-cs-node-selector | Node Selector |  |
| rename | Sniff Cluster Nodes | Sniff Cluster Nodes | el-cs-sniff-cluster-nodes | Sniff Cluster Nodes |  |
| rename | Sniffer Interval | Sniffer Interval | el-cs-sniffer-interval | Sniffer Interval |  |
| rename | Sniffer Request Timeout | Sniffer Request Timeout | el-cs-sniffer-request-timeout | Sniffer Request Timeout |  |
| rename | Sniff on Failure | Sniff on Failure | el-cs-sniff-failure | Sniff on Failure |  |
| rename | Sniffer Failure Delay | Sniffer Failure Delay | el-cs-sniffer-failure-delay | Sniffer Failure Delay |  |

### ElasticSearchLookupService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Schema Access Strategy | Schema Access Strategy | schema-access-strategy | Schema Access Strategy |  |
| rename | Schema Registry | Schema Registry | schema-registry | Schema Registry | org.apache.nifi.schemaregistry.services.SchemaRegistry |
| rename | Schema Name | Schema Name | schema-name | Schema Name |  |
| rename | Schema Version | Schema Version | schema-version | Schema Version |  |
| rename | Schema Branch | Schema Branch | schema-branch | Schema Branch |  |
| rename | Schema Text | Schema Text | schema-text | Schema Text |  |
| rename | Client Service | Client Service | el-rest-client-service | Client Service | org.apache.nifi.elasticsearch.ElasticSearchClientService |
| rename | Index | Index | el-lookup-index | Index |  |
| rename | Type | Type | el-lookup-type | Type |  |

### ElasticSearchStringLookupService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Client Service | Client Service | el-rest-client-service | Client Service | org.apache.nifi.elasticsearch.ElasticSearchClientService |
| rename | Index | Index | el-lookup-index | Index |  |
| rename | Type | Type | el-lookup-type | Type |  |

### EmailRecordSink

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | From | From | from | From |  |
| rename | To | To | to | To |  |
| rename | CC | CC | cc | CC |  |
| rename | BCC | BCC | bcc | BCC |  |
| rename | Subject | Subject | subject | Subject |  |
| rename | SMTP Hostname | SMTP Hostname | smtp-hostname | SMTP Hostname |  |
| rename | SMTP Port | SMTP Port | smtp-port | SMTP Port |  |
| rename | SMTP Auth | SMTP Auth | smtp-auth | SMTP Auth |  |
| rename | SMTP Username | SMTP Username | smtp-username | SMTP Username |  |
| rename | SMTP Password | SMTP Password | smtp-password | SMTP Password |  |
| rename | SMTP STARTTLS | SMTP STARTTLS | smtp-starttls | SMTP STARTTLS |  |
| rename | SMTP SSL | SMTP SSL | smtp-ssl | SMTP SSL |  |
| rename | SMTP X-Mailer Header | SMTP X-Mailer Header | smtp-xmailer-header | SMTP X-Mailer Header |  |
| rename | Record Writer | Record Writer | record-sink-record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |

### EmbeddedHazelcastCacheManager

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Hazelcast Cluster Name | Hazelcast Cluster Name | hazelcast-cluster-name | Hazelcast Cluster Name |  |
| rename | Hazelcast Port | Hazelcast Port | hazelcast-port | Hazelcast Port |  |
| rename | Hazelcast Clustering Strategy | Hazelcast Clustering Strategy | hazelcast-clustering-strategy | Hazelcast Clustering Strategy |  |
| rename | Hazelcast Instances | Hazelcast Instances | hazelcast-instances | Hazelcast Instances |  |

### ExcelReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Schema Access Strategy | Schema Access Strategy | schema-access-strategy | Schema Access Strategy |  |
| rename | Schema Registry | Schema Registry | schema-registry | Schema Registry | org.apache.nifi.schemaregistry.services.SchemaRegistry |
| rename | Schema Name | Schema Name | schema-name | Schema Name |  |
| rename | Schema Version | Schema Version | schema-version | Schema Version |  |
| rename | Schema Branch | Schema Branch | schema-branch | Schema Branch |  |
| rename | Schema Text | Schema Text | schema-text | Schema Text |  |
| rename | Schema Reference Reader | Schema Reference Reader | schema-reference-reader | Schema Reference Reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |

### ExternalHazelcastCacheManager

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Hazelcast Cluster Name | Hazelcast Cluster Name | hazelcast-cluster-name | Hazelcast Cluster Name |  |
| rename | Hazelcast Server Address | Hazelcast Server Address | hazelcast-server-address | Hazelcast Server Address |  |
| rename | Hazelcast Initial Backoff | Hazelcast Initial Backoff | hazelcast-retry-backoff-initial | Hazelcast Initial Backoff |  |
| rename | Hazelcast Maximum Backoff | Hazelcast Maximum Backoff | hazelcast-retry-backoff-maximum | Hazelcast Maximum Backoff |  |
| rename | Hazelcast Backoff Multiplier | Hazelcast Backoff Multiplier | hazelcast-retry-backoff-multiplier | Hazelcast Backoff Multiplier |  |
| rename | Hazelcast Connection Timeout | Hazelcast Connection Timeout | hazelcast-connection-timeout | Hazelcast Connection Timeout |  |

### GCPCredentialsControllerService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Use Application Default Credentials |  | application-default-credentials |  |  |
| deleted | Use Compute Engine Credentials |  | compute-engine-credentials |  |  |
| rename | Service Account JSON File | Service Account JSON File | service-account-json-file | Service Account JSON File |  |
| rename | Service Account JSON | Service Account JSON | service-account-json | Service Account JSON |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Authentication Strategy |  | Authentication Strategy |  |
| added |  | Audience |  | Audience |  |
| added |  | Scope |  | Scope |  |
| added |  | STS Token Endpoint |  | STS Token Endpoint |  |
| added |  | Subject Token Provider |  | Subject Token Provider | org.apache.nifi.oauth2.OAuth2AccessTokenProvider |
| added |  | Subject Token Type |  | Subject Token Type |  |

### GCSFileResourceService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | GCP Credentials Provider Service | GCP Credentials Provider Service | gcp-credentials-provider-service | GCP Credentials Provider Service | org.apache.nifi.gcp.credentials.service.GCPCredentialsService |

### GrokReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Schema Access Strategy | Schema Access Strategy | schema-access-strategy | Schema Access Strategy |  |
| rename | Schema Registry | Schema Registry | schema-registry | Schema Registry | org.apache.nifi.schemaregistry.services.SchemaRegistry |
| rename | Schema Name | Schema Name | schema-name | Schema Name |  |
| rename | Schema Version | Schema Version | schema-version | Schema Version |  |
| rename | Schema Branch | Schema Branch | schema-branch | Schema Branch |  |
| rename | Schema Text | Schema Text | schema-text | Schema Text |  |
| rename | Schema Reference Reader | Schema Reference Reader | schema-reference-reader | Schema Reference Reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |
| rename | Grok Patterns | Grok Patterns | Grok Pattern File | Grok Patterns |  |
| rename | Grok Expressions | Grok Expressions | Grok Expression | Grok Expressions |  |
| rename | No Match Behavior | No Match Behavior | no-match-behavior | No Match Behavior |  |

### HazelcastMapCacheClient

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Hazelcast Cache Manager | Hazelcast Cache Manager | hazelcast-cache-manager | Hazelcast Cache Manager | org.apache.nifi.hazelcast.services.cachemanager.HazelcastCacheManager |
| rename | Hazelcast Cache Name | Hazelcast Cache Name | hazelcast-cache-name | Hazelcast Cache Name |  |
| rename | Hazelcast Entry Lifetime | Hazelcast Entry Lifetime | hazelcast-entry-ttl | Hazelcast Entry Lifetime |  |

### HikariCPConnectionPool

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Database Connection URL | Database Connection URL | hikaricp-connection-url | Database Connection URL |  |
| rename | Database Driver Class Name | Database Driver Class Name | hikaricp-driver-classname | Database Driver Class Name |  |
| rename | Database Driver Location(s) | Database Driver Locations | hikaricp-driver-locations | Database Driver Locations |  |
| rename | Kerberos User Service | Kerberos User Service | hikaricp-kerberos-user-service | Kerberos User Service | org.apache.nifi.kerberos.KerberosUserService |
| rename | Database User | Database User | hikaricp-username | Database User |  |
| rename | Password | Password | hikaricp-password | Password |  |
| rename | Max Wait Time | Max Wait Time | hikaricp-max-wait-time | Max Wait Time |  |
| rename | Max Total Connections | Max Total Connections | hikaricp-max-total-conns | Max Total Connections |  |
| rename | Validation Query | Validation Query | hikaricp-validation-query | Validation Query |  |
| rename | Minimum Idle Connections | Minimum Idle Connections | hikaricp-min-idle-conns | Minimum Idle Connections |  |
| rename | Max Connection Lifetime | Max Connection Lifetime | hikaricp-max-conn-lifetime | Max Connection Lifetime |  |

### HttpRecordSink

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Writer | Record Writer | record-sink-record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |

### IPLookupService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | MaxMind Database File | MaxMind Database File | database-file | MaxMind Database File |  |
| rename | Lookup Geo Enrichment | Lookup Geo Enrichment | lookup-city | Lookup Geo Enrichment |  |
| rename | Lookup ISP | Lookup ISP | lookup-isp | Lookup ISP |  |
| rename | Lookup Domain Name | Lookup Domain Name | lookup-domain | Lookup Domain Name |  |
| rename | Lookup Connection Type | Lookup Connection Type | lookup-connection-type | Lookup Connection Type |  |
| rename | Lookup Anonymous IP Information | Lookup Anonymous IP Information | lookup-anonymous-ip | Lookup Anonymous IP Information |  |

### JMSConnectionFactoryProvider

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | JMS Connection Factory Implementation Class | JMS Connection Factory Implementation Class | cf | JMS Connection Factory Implementation Class |  |
| rename | JMS Client Libraries | JMS Client Libraries | cflib | JMS Client Libraries |  |
| rename | JMS Broker URI | JMS Broker URI | broker | JMS Broker URI |  |
| rename | JMS SSL Context Service | JMS SSL Context Service | SSL Context Service | JMS SSL Context Service | org.apache.nifi.ssl.SSLContextService |

### JettyWebSocketServer

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Users Properties File | Users Properties File | users-properties-file | Users Properties File |  |

### JndiJmsConnectionFactoryProvider

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | JNDI Initial Context Factory Class | JNDI Initial Context Factory Class | java.naming.factory.initial | JNDI Initial Context Factory Class |  |
| rename | JNDI Provider URL | JNDI Provider URL | java.naming.provider.url | JNDI Provider URL |  |
| rename | JNDI Name of the Connection Factory | JNDI Name of the Connection Factory | connection.factory.name | JNDI Name of the Connection Factory |  |
| rename | JNDI / JMS Client Libraries | JNDI / JMS Client Libraries | naming.factory.libraries | JNDI / JMS Client Libraries |  |
| rename | JNDI Principal | JNDI Principal | java.naming.security.principal | JNDI Principal |  |
| rename | JNDI Credentials | JNDI Credentials | java.naming.security.credentials | JNDI Credentials |  |

### JsonConfigBasedBoxClientService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Account ID | Account ID | box-account-id | Account ID |  |
| rename | App Config File | App Config File | app-config-file | App Config File |  |
| rename | App Config JSON | App Config JSON | app-config-json | App Config JSON |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### JsonPathReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Schema Access Strategy | Schema Access Strategy | schema-access-strategy | Schema Access Strategy |  |
| rename | Schema Registry | Schema Registry | schema-registry | Schema Registry | org.apache.nifi.schemaregistry.services.SchemaRegistry |
| rename | Schema Name | Schema Name | schema-name | Schema Name |  |
| rename | Schema Version | Schema Version | schema-version | Schema Version |  |
| rename | Schema Branch | Schema Branch | schema-branch | Schema Branch |  |
| rename | Schema Text | Schema Text | schema-text | Schema Text |  |
| rename | Schema Reference Reader | Schema Reference Reader | schema-reference-reader | Schema Reference Reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |

### JsonRecordSetWriter

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Schema Cache | Schema Cache | schema-cache | Schema Cache | org.apache.nifi.serialization.RecordSchemaCacheService |
| rename | Schema Access Strategy | Schema Access Strategy | schema-access-strategy | Schema Access Strategy |  |
| rename | Schema Registry | Schema Registry | schema-registry | Schema Registry | org.apache.nifi.schemaregistry.services.SchemaRegistry |
| rename | Schema Name | Schema Name | schema-name | Schema Name |  |
| rename | Schema Version | Schema Version | schema-version | Schema Version |  |
| rename | Schema Branch | Schema Branch | schema-branch | Schema Branch |  |
| rename | Schema Text | Schema Text | schema-text | Schema Text |  |
| rename | Schema Reference Reader | Schema Reference Reader | schema-reference-reader | Schema Reference Reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |
| rename | Suppress Null Values | Suppress Null Values | suppress-nulls | Suppress Null Values |  |
| rename | Output Grouping | Output Grouping | output-grouping | Output Grouping |  |
| rename | Compression Format | Compression Format | compression-format | Compression Format |  |
| rename | Compression Level | Compression Level | compression-level | Compression Level |  |

### JsonTreeReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Schema Access Strategy | Schema Access Strategy | schema-access-strategy | Schema Access Strategy |  |
| rename | Schema Registry | Schema Registry | schema-registry | Schema Registry | org.apache.nifi.schemaregistry.services.SchemaRegistry |
| rename | Schema Name | Schema Name | schema-name | Schema Name |  |
| rename | Schema Version | Schema Version | schema-version | Schema Version |  |
| rename | Schema Branch | Schema Branch | schema-branch | Schema Branch |  |
| rename | Schema Text | Schema Text | schema-text | Schema Text |  |
| rename | Schema Reference Reader | Schema Reference Reader | schema-reference-reader | Schema Reference Reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |
| rename | Schema Inference Cache | Schema Inference Cache | schema-inference-cache | Schema Inference Cache | org.apache.nifi.serialization.RecordSchemaCacheService |
| rename | Starting Field Strategy | Starting Field Strategy | starting-field-strategy | Starting Field Strategy |  |
| rename | Starting Field Name | Starting Field Name | starting-field-name | Starting Field Name |  |
| rename | Schema Application Strategy | Schema Application Strategy | schema-application-strategy | Schema Application Strategy |  |

### LoggingRecordSink

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Writer | Record Writer | record-sink-record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Log Level | Log Level | logsink-log-level | Log Level |  |

### MapCacheServer

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Maximum Read Size | Maximum Read Size | maximum-read-size | Maximum Read Size |  |

### MongoDBLookupService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Schema Access Strategy | Schema Access Strategy | schema-access-strategy | Schema Access Strategy |  |
| rename | Schema Registry | Schema Registry | schema-registry | Schema Registry | org.apache.nifi.schemaregistry.services.SchemaRegistry |
| rename | Schema Name | Schema Name | schema-name | Schema Name |  |
| rename | Schema Version | Schema Version | schema-version | Schema Version |  |
| rename | Schema Branch | Schema Branch | schema-branch | Schema Branch |  |
| rename | Schema Text | Schema Text | schema-text | Schema Text |  |
| rename | Client Service | Client Service | mongo-lookup-client-service | Client Service | org.apache.nifi.mongodb.MongoDBClientService |
| rename | Mongo Database Name | Mongo Database Name | mongo-db-name | Mongo Database Name |  |
| rename | Mongo Collection Name | Mongo Collection Name | mongo-collection-name | Mongo Collection Name |  |
| rename | Lookup Value Field | Lookup Value Field | mongo-lookup-value-field | Lookup Value Field |  |
| rename | Projection | Projection | mongo-lookup-projection | Projection |  |

### PropertiesFileLookupService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Configuration File | Configuration File | configuration-file | Configuration File |  |

### ProtobufReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Schema Access Strategy | Schema Access Strategy | schema-access-strategy | Schema Access Strategy |  |
| rename | Schema Registry | Schema Registry | schema-registry | Schema Registry | org.apache.nifi.schemaregistry.services.SchemaRegistry |
| rename | Schema Name | Schema Name | schema-name | Schema Name |  |
| rename | Schema Version | Schema Version | schema-version | Schema Version |  |
| rename | Schema Branch | Schema Branch | schema-branch | Schema Branch |  |
| rename | Schema Text | Schema Text | schema-text | Schema Text |  |
| rename | Schema Reference Reader | Schema Reference Reader | schema-reference-reader | Schema Reference Reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |

### RedisDistributedMapCacheClientService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Redis Connection Pool | Redis Connection Pool | redis-connection-pool | Redis Connection Pool | org.apache.nifi.redis.RedisConnectionPool |
| rename | TTL | TTL | redis-cache-ttl | TTL |  |

### RestLookupService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | URL | URL | rest-lookup-url | URL |  |
| rename | Record Reader | Record Reader | rest-lookup-record-reader | Record Reader | org.apache.nifi.serialization.RecordReaderFactory |
| rename | Record Path | Record Path | rest-lookup-record-path | Record Path |  |
| rename | Response Handling Strategy | Response Handling Strategy | rest-lookup-response-handling-strategy | Response Handling Strategy |  |
| rename | SSL Context Service | SSL Context Service | rest-lookup-ssl-context-service | SSL Context Service | org.apache.nifi.ssl.SSLContextProvider |
| rename | Authentication Strategy | Authentication Strategy | rest-lookup-authentication-strategy | Authentication Strategy |  |
| rename | OAuth2 Access Token Provider | OAuth2 Access Token Provider | rest-lookup-oauth2-access-token-provider | OAuth2 Access Token Provider | org.apache.nifi.oauth2.OAuth2AccessTokenProvider |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| rename | Basic Authentication Username | Basic Authentication Username | rest-lookup-basic-auth-username | Basic Authentication Username |  |
| rename | Basic Authentication Password | Basic Authentication Password | rest-lookup-basic-auth-password | Basic Authentication Password |  |
| rename | Use Digest Authentication | Use Digest Authentication | rest-lookup-digest-auth | Use Digest Authentication |  |
| rename | Connection Timeout | Connection Timeout | rest-lookup-connection-timeout | Connection Timeout |  |
| rename | Read Timeout | Read Timeout | rest-lookup-read-timeout | Read Timeout |  |

### S3FileResourceService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | AWS Credentials Provider service | AWS Credentials Provider Service | AWS Credentials Provider service | AWS Credentials Provider Service | org.apache.nifi.processors.aws.credentials.provider.AwsCredentialsProviderService |
| added |  | Custom Region |  | Custom Region |  |

### SetCacheServer

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Maximum Read Size | Maximum Read Size | maximum-read-size | Maximum Read Size |  |

### SimpleCsvFileLookupService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | CSV File | CSV File | csv-file | CSV File |  |
| rename | Lookup Key Column | Lookup Key Column | lookup-key-column | Lookup Key Column |  |
| rename | Ignore Duplicates | Ignore Duplicates | ignore-duplicates | Ignore Duplicates |  |
| rename | Lookup Value Column | Lookup Value Column | lookup-value-column | Lookup Value Column |  |

### SimpleDatabaseLookupService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Database Connection Pooling Service | Database Connection Pooling Service | dbrecord-lookup-dbcp-service | Database Connection Pooling Service | org.apache.nifi.dbcp.DBCPService |
| rename | Table Name | Table Name | dbrecord-lookup-table-name | Table Name |  |
| rename | Lookup Key Column | Lookup Key Column | dbrecord-lookup-key-column | Lookup Key Column |  |
| rename | Lookup Value Column | Lookup Value Column | lookup-value-column | Lookup Value Column |  |
| rename | Cache Size | Cache Size | dbrecord-lookup-cache-size | Cache Size |  |
| rename | Clear Cache on Enabled | Clear Cache on Enabled | dbrecord-lookup-clear-cache-on-enabled | Clear Cache on Enabled |  |

### SimpleRedisDistributedMapCacheClientService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Redis Connection Pool | Redis Connection Pool | redis-connection-pool | Redis Connection Pool | org.apache.nifi.redis.RedisConnectionPool |
| rename | TTL | TTL | redis-cache-ttl | TTL |  |

### SiteToSiteReportingRecordSink

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Record Writer | Record Writer | record-sink-record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Transport Protocol | Transport Protocol | s2s-transport-protocol | Transport Protocol |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### SlackRecordSink

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | API URL | API URL | api-url | API URL |  |
| rename | Access Token | Access Token | access-token | Access Token |  |
| rename | Channel ID | Channel ID | channel-id | Channel ID |  |
| rename | Input Character Set | Input Character Set | input-character-set | Input Character Set |  |
| rename | Record Writer | Record Writer | record-sink-record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Web Service Client Provider | Web Service Client Provider | web-service-client-provider | Web Service Client Provider | org.apache.nifi.web.client.provider.api.WebClientServiceProvider |

### SmbjClientProviderService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Hostname | Hostname | hostname | Hostname |  |
| rename | Port | Port | port | Port |  |
| rename | Share | Share | share | Share |  |
| rename | Username | Username | username | Username |  |
| rename | Password | Password | password | Password |  |
| rename | Domain | Domain | domain | Domain |  |
| rename | SMB Dialect | SMB Dialect | smb-dialect | SMB Dialect |  |
| rename | Use Encryption | Use Encryption | use-encryption | Use Encryption |  |
| rename | Enable DFS | Enable DFS | enable-dfs | Enable DFS |  |
| rename | Timeout | Timeout | timeout | Timeout |  |

### StandardDropboxCredentialService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | App Key | App Key | app-key | App Key |  |
| rename | App Secret | App Secret | app-secret | App Secret |  |
| rename | Access Token | Access Token | access-token | Access Token |  |
| rename | Refresh Token | Refresh Token | refresh-token | Refresh Token |  |

### StandardFileResourceService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | File Path | File Path | file-path | File Path |  |

### StandardHashiCorpVaultClientService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Configuration Strategy | Configuration Strategy | configuration-strategy | Configuration Strategy |  |

### StandardOauth2AccessTokenProvider

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Client secret | Client Secret | Client secret | Client Secret |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| added |  | Default Expiration Time |  | Default Expiration Time |  |

### StandardPGPPrivateKeyService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Keyring File | Keyring File | keyring-file | Keyring File |  |
| rename | Keyring | Keyring | keyring | Keyring |  |
| rename | Key Password | Key Password | key-password | Key Password |  |

### StandardPGPPublicKeyService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Keyring File | Keyring File | keyring-file | Keyring File |  |
| rename | Keyring | Keyring | keyring | Keyring |  |

### StandardPrivateKeyService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Key File | Key File | key-file | Key File |  |
| rename | Key | Key | key | Key |  |
| rename | Key Password | Key Password | key-password | Key Password |  |

### StandardProtobufReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Schema Access Strategy | Schema Access Strategy | schema-access-strategy | Schema Access Strategy |  |
| rename | Schema Registry | Schema Registry | schema-registry | Schema Registry | org.apache.nifi.schemaregistry.services.SchemaRegistry |
| rename | Schema Name | Schema Name | schema-name | Schema Name |  |
| rename | Schema Version | Schema Version | schema-version | Schema Version |  |
| rename | Schema Branch | Schema Branch | schema-branch | Schema Branch |  |
| rename | Schema Text | Schema Text | schema-text | Schema Text |  |
| rename | Schema Reference Reader | Schema Reference Reader | schema-reference-reader | Schema Reference Reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |

### StandardProxyConfigurationService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Proxy Type | Proxy Type | proxy-type | Proxy Type |  |
| rename | SOCKS Version | SOCKS Version | socks-version | SOCKS Version |  |
| rename | Proxy Server Host | Proxy Server Host | proxy-server-host | Proxy Server Host |  |
| rename | Proxy Server Port | Proxy Server Port | proxy-server-port | Proxy Server Port |  |
| rename | Proxy User Name | Proxy User Name | proxy-user-name | Proxy User Name |  |
| rename | Proxy User Password | Proxy User Password | proxy-user-password | Proxy User Password |  |

### StandardRestrictedSSLContextService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Key Password | Key Password | key-password | Key Password |  |
| rename | TLS Protocol | TLS Protocol | SSL Protocol | TLS Protocol |  |

### StandardS3EncryptionService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Key ID or Key Material |  | Key ID or Key Material |  |  |
| deleted | KMS Region |  | KMS Region |  |  |
| added |  | KMS Key ID |  | KMS Key ID |  |
| added |  | Key Material |  | Key Material |  |

### StandardSSLContextService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Key Password | Key Password | key-password | Key Password |  |
| rename | TLS Protocol | TLS Protocol | SSL Protocol | TLS Protocol |  |

### StandardWebClientServiceProvider

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |

### Syslog5424Reader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Raw message | Raw Message | syslog-5424-reader-raw-message | Raw Message |  |

### SyslogReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Raw message | Raw Message | syslog-5424-reader-raw-message | Raw Message |  |

### UDPEventRecordSink

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Hostname | Hostname | hostname | Hostname |  |
| rename | Port | Port | port | Port |  |
| rename | Record Writer | Record Writer | record-sink-record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Sender Threads | Sender Threads | sender-threads | Sender Threads |  |

### VolatileSchemaCache

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Maximum Cache Size | Maximum Cache Size | max-cache-size | Maximum Cache Size |  |

### XMLFileLookupService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Configuration File | Configuration File | configuration-file | Configuration File |  |

### XMLReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Schema Access Strategy | Schema Access Strategy | schema-access-strategy | Schema Access Strategy |  |
| rename | Schema Registry | Schema Registry | schema-registry | Schema Registry | org.apache.nifi.schemaregistry.services.SchemaRegistry |
| rename | Schema Name | Schema Name | schema-name | Schema Name |  |
| rename | Schema Version | Schema Version | schema-version | Schema Version |  |
| rename | Schema Branch | Schema Branch | schema-branch | Schema Branch |  |
| rename | Schema Text | Schema Text | schema-text | Schema Text |  |
| rename | Schema Reference Reader | Schema Reference Reader | schema-reference-reader | Schema Reference Reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |
| rename | Parse XML Attributes | Parse XML Attributes | parse_xml_attributes | Parse XML Attributes |  |
| rename | Schema Inference Cache | Schema Inference Cache | schema-inference-cache | Schema Inference Cache | org.apache.nifi.serialization.RecordSchemaCacheService |
| rename | Expect Records as Array | Expect Records as Array | record_format | Expect Records as Array |  |
| rename | Attribute Prefix | Attribute Prefix | attribute_prefix | Attribute Prefix |  |
| rename | Field Name for Content | Field Name for Content | content_field_name | Field Name for Content |  |

### XMLRecordSetWriter

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Schema Cache | Schema Cache | schema-cache | Schema Cache | org.apache.nifi.serialization.RecordSchemaCacheService |
| rename | Schema Access Strategy | Schema Access Strategy | schema-access-strategy | Schema Access Strategy |  |
| rename | Schema Registry | Schema Registry | schema-registry | Schema Registry | org.apache.nifi.schemaregistry.services.SchemaRegistry |
| rename | Schema Name | Schema Name | schema-name | Schema Name |  |
| rename | Schema Version | Schema Version | schema-version | Schema Version |  |
| rename | Schema Branch | Schema Branch | schema-branch | Schema Branch |  |
| rename | Schema Text | Schema Text | schema-text | Schema Text |  |
| rename | Schema Reference Reader | Schema Reference Reader | schema-reference-reader | Schema Reference Reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |
| rename | Suppress Null Values | Suppress Null Values | suppress_nulls | Suppress Null Values |  |
| rename | Pretty Print XML | Pretty Print XML | pretty_print_xml | Pretty Print XML |  |
| rename | Omit XML Declaration | Omit XML Declaration | omit_xml_declaration | Omit XML Declaration |  |
| rename | Name of Root Tag | Name of Root Tag | root_tag_name | Name of Root Tag |  |
| rename | Name of Record Tag | Name of Record Tag | record_tag_name | Name of Record Tag |  |
| rename | Wrap Elements of Arrays | Wrap Elements of Arrays | array_wrapping | Wrap Elements of Arrays |  |
| rename | Array Tag Name | Array Tag Name | array_tag_name | Array Tag Name |  |

### YamlTreeReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Schema Access Strategy | Schema Access Strategy | schema-access-strategy | Schema Access Strategy |  |
| rename | Schema Registry | Schema Registry | schema-registry | Schema Registry | org.apache.nifi.schemaregistry.services.SchemaRegistry |
| rename | Schema Name | Schema Name | schema-name | Schema Name |  |
| rename | Schema Version | Schema Version | schema-version | Schema Version |  |
| rename | Schema Branch | Schema Branch | schema-branch | Schema Branch |  |
| rename | Schema Text | Schema Text | schema-text | Schema Text |  |
| rename | Schema Reference Reader | Schema Reference Reader | schema-reference-reader | Schema Reference Reader | org.apache.nifi.schemaregistry.services.SchemaReferenceReader |
| rename | Schema Inference Cache | Schema Inference Cache | schema-inference-cache | Schema Inference Cache | org.apache.nifi.serialization.RecordSchemaCacheService |
| rename | Starting Field Strategy | Starting Field Strategy | starting-field-strategy | Starting Field Strategy |  |
| rename | Starting Field Name | Starting Field Name | starting-field-name | Starting Field Name |  |
| rename | Schema Application Strategy | Schema Application Strategy | schema-application-strategy | Schema Application Strategy |  |

### ZendeskRecordSink

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Web Client Service Provider | Web Client Service Provider | web-client-service-provider | Web Client Service Provider | org.apache.nifi.web.client.provider.api.WebClientServiceProvider |
| rename | Subdomain Name | Subdomain Name | zendesk-subdomain | Subdomain Name |  |
| rename | User Name | User Name | zendesk-user | User Name |  |
| rename | Authentication Type | Authentication Type | zendesk-authentication-type-name | Authentication Type |  |
| rename | Authentication Credential | Authentication Credential | zendesk-authentication-value-name | Authentication Credential |  |
| rename | Comment Body | Comment Body | zendesk-comment-body | Comment Body |  |
| rename | Subject | Subject | zendesk-subject | Subject |  |
| rename | Priority | Priority | zendesk-priority | Priority |  |
| rename | Type | Type | zendesk-type | Type |  |
| rename | Cache Size | Cache Size | cache-size | Cache Size |  |
| rename | Cache Expiration | Cache Expiration | cache-expiration | Cache Expiration |  |

## Reporting Tasks

### AzureLogAnalyticsReportingTask

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Process group ID(s) | Process Group IDs | Process group ID(s) | Process Group IDs |  |

### ControllerStatusReportingTask

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Reporting Granularity | Reporting Granularity | reporting-granularity | Reporting Granularity |  |

### SiteToSiteBulletinReportingTask

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Transport Protocol | Transport Protocol | s2s-transport-protocol | Transport Protocol |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Include Null Values | Include Null Values | include-null-values | Include Null Values |  |

### SiteToSiteMetricsReportingTask

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Transport Protocol | Transport Protocol | s2s-transport-protocol | Transport Protocol |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Include Null Values | Include Null Values | include-null-values | Include Null Values |  |
| rename | Hostname | Hostname | s2s-metrics-hostname | Hostname |  |
| rename | Application ID | Application ID | s2s-metrics-application-id | Application ID |  |
| rename | Output Format | Output Format | s2s-metrics-format | Output Format |  |

### SiteToSiteProvenanceReportingTask

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Transport Protocol | Transport Protocol | s2s-transport-protocol | Transport Protocol |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Include Null Values | Include Null Values | include-null-values | Include Null Values |  |
| rename | Event Type to Include | Event Type to Include | s2s-prov-task-event-filter | Event Type to Include |  |
| rename | Event Type to Exclude | Event Type to Exclude | s2s-prov-task-event-filter-exclude | Event Type to Exclude |  |
| rename | Component Type to Include | Component Type to Include | s2s-prov-task-type-filter | Component Type to Include |  |
| rename | Component Type to Exclude | Component Type to Exclude | s2s-prov-task-type-filter-exclude | Component Type to Exclude |  |
| rename | Component ID to Include | Component ID to Include | s2s-prov-task-id-filter | Component ID to Include |  |
| rename | Component ID to Exclude | Component ID to Exclude | s2s-prov-task-id-filter-exclude | Component ID to Exclude |  |
| rename | Component Name to Include | Component Name to Include | s2s-prov-task-name-filter | Component Name to Include |  |
| rename | Component Name to Exclude | Component Name to Exclude | s2s-prov-task-name-filter-exclude | Component Name to Exclude |  |
| rename | Start Position | Start Position | start-position | Start Position |  |

### SiteToSiteStatusReportingTask

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| rename | Transport Protocol | Transport Protocol | s2s-transport-protocol | Transport Protocol |  |
| rename | Proxy Configuration Service | Proxy Configuration Service | proxy-configuration-service | Proxy Configuration Service | org.apache.nifi.proxy.ProxyConfigurationService |
| rename | Record Writer | Record Writer | record-writer | Record Writer | org.apache.nifi.serialization.RecordSetWriterFactory |
| rename | Include Null Values | Include Null Values | include-null-values | Include Null Values |  |
