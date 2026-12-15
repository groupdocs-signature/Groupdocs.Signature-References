---
title: ConsoleLogger class
second_title: GroupDocs.Signature for Python via .NET API References
description: "Writes log messages to the file."
type: docs
url: /python-net/groupdocs.signature.logging/consolelogger/
is_root: false
weight: 10
---


## ConsoleLogger class

Writes log messages to the file.

The ConsoleLogger type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/signature/python-net/groupdocs.signature.logging/consolelogger/__init__/) | Initializes a logger that writes to the console. |

### Methods
| Method | Description |
| :- | :- |
| [error](/signature/python-net/groupdocs.signature.logging/consolelogger/error/#message-ex) | Writes an error message to the console. |
| [trace](/signature/python-net/groupdocs.signature.logging/consolelogger/trace/#message) | Writes a trace message to the console. |
| [warning](/signature/python-net/groupdocs.signature.logging/consolelogger/warning/#message) | Writes warning message to the console; warning log messages provide information about unexpected and recoverable events in the application flow. |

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
* module [`groupdocs.signature.logging`](/signature/python-net/groupdocs.signature.logging/)
