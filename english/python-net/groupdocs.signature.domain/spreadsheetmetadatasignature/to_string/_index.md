---
title: to_string method
second_title: GroupDocs.Signature for Python via .NET API References
description: "Converts the metadata signature value to a string using the overridden ToString method."
type: docs
url: /python-net/groupdocs.signature.domain/spreadsheetmetadatasignature/to_string/
is_root: false
weight: 1020
---


## to_string

Converts the metadata signature value to a string using the overridden `ToString` method.

Converts a boolean property into `True` or `False`. For other data types, the default data format provider is used.

```python
def to_string(self):
    ...
```

**Returns:** str: The metadata signature value as a string.

## to_string {#format-provider}

Converts the metadata signature to a string using the specified format.

Converts a boolean property into "True" or "False".

```python
def to_string(self, format, provider):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| format | `str` | Data format string. |
| provider | `System.IFormatProvider` | Format data provider to use with data conversion operations. |

**Returns:** str: The metadata signature value as a string.

### Aliases

These names call `to_string` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `to_string_file` | `to_string_file(format, provider)` |
| `to_string_string` | `to_string_string(format, provider)` |

### See Also
* class [`SpreadsheetMetadataSignature`](/signature/python-net/groupdocs.signature.domain/spreadsheetmetadatasignature/)
