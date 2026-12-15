---
title: __init__ constructor
second_title: GroupDocs.Signature for Python via .NET API References
description: "Initializes a logger that writes to the console."
type: docs
url: /python-net/groupdocs.signature.logging/consolelogger/__init__/
is_root: false
weight: 10
---


## __init__

Initializes a logger that writes to the console.

```python
def __init__(self):
    ...
```

### Example

```python
from groupdocs.signature import Signature, SignatureSettings
from groupdocs.signature.logging import ConsoleLogger, LogLevel
from groupdocs.signature.options import TextSignOptions

settings = SignatureSettings(ConsoleLogger())
settings.log_level = LogLevel.WARNING | LogLevel.ERROR

with Signature("sample.pdf", settings) as signature:
    result = signature.sign("signed.pdf", TextSignOptions("John Smith"))
    print(f"Signatures added: {len(result.succeeded)}")
```

### See Also
* class [`ConsoleLogger`](/signature/python-net/groupdocs.signature.logging/consolelogger/)
