---
title: __init__ constructor
second_title: GroupDocs.Signature for Python via .NET API References
description: "Initializes a default SignatureSettings instance with default values."
type: docs
url: /python-net/groupdocs.signature/signaturesettings/__init__/
is_root: false
weight: 10
---


## __init__

Initializes a default SignatureSettings instance with default values.

```python
def __init__(self):
    ...
```

## __init__ {#logger}

Initializes a default SignatureSettings instance with the provided logger implementation.

```python
def __init__(self, logger):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| logger | `ILogger` | Logger implementation used for capturing signature operation messages. |

### Example

```python
from groupdocs.signature import Signature, SignatureSettings
from groupdocs.signature.logging import LogLevel
from groupdocs.signature.options import TextSignOptions


class CollectingLogger:
    """Any object with trace, warning and error methods is a logger."""

    def __init__(self):
        self.entries = []

    def trace(self, message):
        self.entries.append(("trace", message))

    def warning(self, message):
        self.entries.append(("warning", message))

    def error(self, message, exception):
        self.entries.append(("error", message))


logger = CollectingLogger()
settings = SignatureSettings(logger)
settings.log_level = LogLevel.ALL

with Signature("sample.pdf", settings) as signature:
    signature.sign("signed.pdf", TextSignOptions("John Smith"))
print(f"Log entries: {len(logger.entries)}")
```

### See Also
* class [`SignatureSettings`](/signature/python-net/groupdocs.signature/signaturesettings/)
