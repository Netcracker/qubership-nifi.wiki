# qubership-nifi 2.10.2 upgrade notes

qubership-nifi 2.10.2 upgrades the json-schema-validator library from 1.0.43 to 1.5.9.

## JSON Schema validation changes in ValidateJson and JsonContentValidator

This changes two things that existing flows can observe: the text of the `_errors` entries that `ValidateJson` writes to invalid
FlowFiles, and which `$schema` values `ValidateJson` and `JsonContentValidator` accept.

### Error text in `_errors`

The text of `details` changes for the keywords below, the validation type in `title` changes for date-time values, and
a failed `oneOf` adds an entry. A flow that matches on these strings, for example with RouteOnContent, a regular
expression, or a JOLT or script transformation, needs its patterns updated.

| Keyword | Field | Before upgrade | After upgrade |
| --- | --- | --- | --- |
| `required`, root property | `details` | `name: is missing but it is required` | `$: required property 'name' not found` |
| `required`, nested property | `details` | `address.city: is missing but it is required` | `address: required property 'city' not found` |
| `required`, array element | `details` | `_items[0].state: is missing but it is required` | `_items[0]: required property 'state' not found` |
| `additionalProperties` | `details` | `extra: is not defined in the schema and the schema does not allow additional properties` | `$: property 'extra' is not defined in the schema and the schema does not allow additional properties` |
| `enum` | `details` | `status: does not have a value in the enumeration [Active, Closed]` | `status: does not have a value in the enumeration ["Active", "Closed"]` |
| `format: date-time` | `title` | `Validation error 'date-time' in 'Customer' Business Entity '$.updated'` | `Validation error 'format' in 'Customer' Business Entity '$.updated'` |
| `format: date-time` | `details` | `updated: 2018-02-31T11:27:38.795Z is an invalid date-time` | `updated: does not match the date-time pattern must be a valid RFC 3339 date-time` |
| `oneOf` | entries | One `type` entry per branch | The same `type` entries, plus one `oneOf` entry: `value: must be valid to one and only one schema, but 0 are valid` |

#### Examples

For a missing nested property, `details` changes, and `title` and `source.path` stay the same as before upgrade. With
the schema

```json
{
  "properties": {
    "address": {"type": "object", "required": ["city"]}
  }
}
```

and the input

```json
{"_sourceId": "S1", "_businessEntityType": "Customer", "address": {}}
```

the `_errors` entry was:

```json
{
  "code": "ME-JV-0002",
  "title": "Validation error 'required' in 'Customer' Business Entity 'address.city'",
  "details": "address.city: is missing but it is required",
  "source": {"_sourceId": "S1", "path": "address.city"}
}
```

and is now:

```json
{
  "code": "ME-JV-0002",
  "title": "Validation error 'required' in 'Customer' Business Entity 'address.city'",
  "details": "address: required property 'city' not found",
  "source": {"_sourceId": "S1", "path": "address.city"}
}
```

For a value that matches no branch of a `oneOf`, the `_errors` array gets one more entry. A flow that counts the
entries, or reads only the first one, gets a different result. With the schema

```json
{
  "properties": {
    "value": {"oneOf": [{"type": "string"}, {"type": "integer"}]}
  }
}
```

and the input

```json
{"_sourceId": "S1", "_businessEntityType": "Customer", "value": true}
```

the `_errors` array was:

```json
[
  {
    "code": "ME-JV-0002",
    "title": "Validation error 'type' in 'Customer' Business Entity '$.value'",
    "details": "value: boolean found, string expected",
    "source": {"_sourceId": "S1", "path": "value"}
  },
  {
    "code": "ME-JV-0002",
    "title": "Validation error 'type' in 'Customer' Business Entity '$.value'",
    "details": "value: boolean found, integer expected",
    "source": {"_sourceId": "S1", "path": "value"}
  }
]
```

and is now:

```json
[
  {
    "code": "ME-JV-0002",
    "title": "Validation error 'type' in 'Customer' Business Entity '$.value'",
    "details": "value: boolean found, string expected",
    "source": {"_sourceId": "S1", "path": "value"}
  },
  {
    "code": "ME-JV-0002",
    "title": "Validation error 'type' in 'Customer' Business Entity '$.value'",
    "details": "value: boolean found, integer expected",
    "source": {"_sourceId": "S1", "path": "value"}
  },
  {
    "code": "ME-JV-0002",
    "title": "Validation error 'oneOf' in 'Customer' Business Entity '$.value'",
    "details": "value: must be valid to one and only one schema, but 0 are valid",
    "source": {"_sourceId": "S1", "path": "value"}
  }
]
```

### Supported `$schema` values

A schema without `$schema` is still read as JSON Schema draft 4. A schema that declares another draft is now accepted,
and its rules are applied:

| `$schema` | Before upgrade | After upgrade |
| --- | --- | --- |
| None | Read as draft 4 | Read as draft 4 |
| `http://json-schema.org/draft-04/schema#` | Accepted | Accepted |
| `http://json-schema.org/draft-06/schema#`, `http://json-schema.org/draft-07/schema#` | `ValidateJson` fails to start, `JsonContentValidator` fails to enable | Accepted, draft 6 or draft 7 rules applied |
| `https://json-schema.org/draft/2019-09/schema`, `https://json-schema.org/draft/2020-12/schema` | Fails to start or enable | Accepted, 2019-09 or 2020-12 rules applied |
| `http://json-schema.org/draft-03/schema#` | Fails to start or enable | Fails to start or enable, with a different error |

Before upgrade, a draft 7 schema failed with:

```text
com.networknt.schema.JsonSchemaException: Unknown MetaSchema: https://json-schema.org/draft-07/schema
```

After upgrade, the same schema works. Keywords that differ between drafts follow the declared draft. For example,
with `"$schema": "http://json-schema.org/draft-07/schema#"`, the property `"count": {"exclusiveMaximum": 10}` rejects
`{"count": 10}`. A draft 4 schema expects a boolean `exclusiveMaximum` and applies no limit from a numeric one.

A draft 3 schema still fails, and the error is now:

```text
com.networknt.schema.InvalidSchemaException: Failed to load meta-schema 'http://json-schema.org/draft-03/schema#'
```

A `$schema` that names a custom meta-schema URL failed with `Unknown MetaSchema` before upgrade. Now the meta-schema
is downloaded from that URL when `ValidateJson` starts or `JsonContentValidator` is enabled, so the NiFi host needs
access to it. If the URL cannot be reached, startup fails with the same `Failed to load meta-schema '<url>'` error.