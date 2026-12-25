# Apache NiFi 2.13.0 Component Properties Delta

## Summary

| Metric | Count |
|--------|------:|
| Total changes | 20 |
| Renamed properties | 0 |
| Deleted properties | 3 |
| Added properties | 15 |
| Renamed controller service references | 0 |
| Deleted controller service references | 0 |
| Added controller service references | 2 |
| Affected components | 12 |

### Changes by Component Type

| Component Type | Renamed | Deleted | Added | CS Ref Renamed | CS Ref Deleted | CS Ref Added | Total |
|----------------|--------:|--------:|------:|---------------:|---------------:|-------------:|------:|
| Processors | 0 | 3 | 9 | 0 | 0 | 2 | 14 |
| Controller Services | 0 | 0 | 6 | 0 | 0 | 0 | 6 |
| Reporting Tasks | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

## Processors

### EvaluateXPath

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Maximum General Entity Size |  | Maximum General Entity Size |  |
| added |  | Maximum Total Entity Size |  | Maximum Total Entity Size |  |

### GetSmbFile

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Connection Validation |  | Connection Validation |  |

### GetSplunk

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Security Protocol |  | Security Protocol |  |  |

### ListenFTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Passive Port Selection |  | Passive Port Selection |  |
| added |  | Passive Port Range |  | Passive Port Range |  |

### PutElasticsearchJson

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Pipeline |  | Pipeline |  |
| added |  | Pipeline Field |  | Pipeline Field |  |
| added |  | Retain Pipeline Field |  | Retain Pipeline Field |  |

### PutSmbFile

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Connection Validation |  | Connection Validation |  |

### PutSplunkHTTP

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Security Protocol |  | Security Protocol |  |  |
| added |  | SSL Context Service |  | SSL Context Service | org.apache.nifi.ssl.SSLContextProvider |

### QuerySplunkIndexingStatus

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| deleted | Security Protocol |  | Security Protocol |  |  |
| added |  | SSL Context Service |  | SSL Context Service | org.apache.nifi.ssl.SSLContextProvider |

## Controller Services

### AmazonMSKConnectionService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Max Partition Fetch Size |  | Max Partition Fetch Size |  |
| added |  | Max Fetch Size |  | Max Fetch Size |  |

### ExcelReader

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Ignore Cells Beyond Header |  | Ignore Cells Beyond Header |  |

### Kafka3ConnectionService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Max Partition Fetch Size |  | Max Partition Fetch Size |  |
| added |  | Max Fetch Size |  | Max Fetch Size |  |

### SmbjClientProviderService

| Change Type | Old Display Name | New Display Name | Old Api Name | New Api Name | Controller Service Reference |
|-------------|------------------|------------------|--------------|--------------|------------------------------|
| added |  | Connection Validation |  | Connection Validation |  |

## Reporting Tasks

_No changes detected._

