# Apache NiFi 2.10.0 Component Properties Delta

## Summary

| Metric | Count |
|--------|------:|
| Total changes | 18 |
| Renamed properties | 0 |
| Deleted properties | 4 |
| Added properties | 14 |
| Renamed controller service references | 0 |
| Deleted controller service references | 0 |
| Added controller service references | 0 |
| Affected components | 11 |

### Changes by Component Type

| Component Type | Renamed | Deleted | Added | CS Ref Renamed | CS Ref Deleted | CS Ref Added | Total |
|----------------|--------:|--------:|------:|---------------:|---------------:|-------------:|------:|
| Processors | 0 | 1 | 10 | 0 | 0 | 0 | 11 |
| Controller Services | 0 | 3 | 4 | 0 | 0 | 0 | 7 |
| Reporting Tasks | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

## Processors

### JSLTTransformJSON

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Input Format |  | Input Format |  |

### PublishAMQP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Delivery Guarantee |  | Delivery Guarantee |  |

### PutBigQuery

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Unmatched Field Behavior |  | Unmatched Field Behavior |  |

### PutElasticsearchJson

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Retain Identifier Field |  | Retain Identifier Field |  |
| added |  | Index Field |  | Index Field |  |
| added |  | Retain Index Field |  | Retain Index Field |  |
| added |  | Timestamp Field |  | Timestamp Field |  |
| added |  | Retain Timestamp Field |  | Retain Timestamp Field |  |

### PutSmbFile

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Port |  | Port |  |

### TransformXml

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | XSLT File Name |  | XSLT File Name |  |  |
| added |  | XSLT Document |  | XSLT Document |  |

## Controller Services

### AwsRdsIamDatabasePasswordProvider

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Token Request Endpoint |  | Token Request Endpoint |  |

### JsonPathReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Allow Comments |  | Allow Comments |  |  |
| added |  | Parsing Strategy |  | Parsing Strategy |  |

### JsonRecordSetWriter

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Serialized JSON Input Handling |  | Serialized JSON Input Handling |  |

### JsonTreeReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Allow Comments |  | Allow Comments |  |  |
| added |  | Parsing Strategy |  | Parsing Strategy |  |

### YamlTreeReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Allow Comments |  | Allow Comments |  |  |

## Reporting Tasks

_No changes detected._

