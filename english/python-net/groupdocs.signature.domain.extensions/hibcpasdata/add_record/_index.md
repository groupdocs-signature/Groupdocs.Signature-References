---
title: add_record method
second_title: GroupDocs.Signature for Python via .NET API References
description: "Adds a new HIBCPASRecord with the given data type and data."
type: docs
url: /python-net/groupdocs.signature.domain.extensions/hibcpasdata/add_record/
is_root: false
weight: 1010
---


## add_record {#data_type-data}

Adds a new [`HIBCPASRecord`](/signature/python-net/groupdocs.signature.domain.extensions/hibcpasrecord/) with the given data type and data.

```python
def add_record(self, data_type, data):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| data_type | `HIBCPASDataType` | Record data type. |
| data | `str` | Record data. |

## add_record {#record}

Adds a new record.

```python
def add_record(self, record):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| record | `HIBCPASRecord` | Record to be added. |

**Returns:** Reference to the instance itself.

### Aliases

These names call `add_record` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `add_record_hibcpas_data_type` | `add_record_hibcpas_data_type(data_type, data)` |
| `add_record_file` | `add_record_file(data_type, data)` |
| `add_record_string` | `add_record_string(data_type, data)` |
| `add_record_hibcpas_record` | `add_record_hibcpas_record(record)` |

### See Also
* class [`HIBCPASData`](/signature/python-net/groupdocs.signature.domain.extensions/hibcpasdata/)
