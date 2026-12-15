---
title: error method
second_title: GroupDocs.Signature for Python via .NET API References
description: "Writes an error log message."
type: docs
url: /python-net/groupdocs.signature.logging/ilogger/error/
is_root: false
weight: 1010
---


## error {#message-ex}

Writes an error log message. Error log messages provide information about unrecoverable events in the application flow.

```python
def error(self, message, ex):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| message | `str` | The error message. |
| ex | `Exception` | The exception. |

### Aliases

These names call `error` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `error_file` | `error_file(message, ex)` |
| `error_string` | `error_string(message, ex)` |

### See Also
* class [`ILogger`](/signature/python-net/groupdocs.signature.logging/ilogger/)
