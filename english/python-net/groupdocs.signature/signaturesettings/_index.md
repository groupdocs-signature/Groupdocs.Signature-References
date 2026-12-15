---
title: SignatureSettings class
second_title: GroupDocs.Signature for Python via .NET API References
description: "Defines settings for customizing Signature behavior."
type: docs
url: /python-net/groupdocs.signature/signaturesettings/
is_root: false
weight: 140
---


## SignatureSettings class

Defines settings for customizing [`Signature`](/signature/python-net/groupdocs.signature/signature/) behavior.

The SignatureSettings type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/signature/python-net/groupdocs.signature/signaturesettings/__init__/) | Initializes a default SignatureSettings instance with default values. |
| [__init__](/signature/python-net/groupdocs.signature/signaturesettings/__init__/#logger) | Initializes a default SignatureSettings instance with the provided logger implementation. |

### Properties
| Property | Description |
| :- | :- |
| [default_culture](/signature/python-net/groupdocs.signature/signaturesettings/default_culture/) | The default culture used during document processing. Default value is "en-US". |
| [include_standard_metadata_signatures](/signature/python-net/groupdocs.signature/signaturesettings/include_standard_metadata_signatures/) | The flag that determines whether standard document metadata signatures (e.g., Author, Owner, creation date, modified date) are included in the metadata list. |
| [log_level](/signature/python-net/groupdocs.signature/signaturesettings/log_level/) | The log level determines which kinds of messages are passed to the logger. It is a set of `LogLevel` flags that can be combined, e.g., `LogLevel.Error \| LogLevel.Warning`. `LogLevel.None` logs nothing. The default is `LogLevel.All` (errors, warnings, and traces). |
| [logger](/signature/python-net/groupdocs.signature/signaturesettings/logger/) | The logger implementation used for logging (Errors, Warnings, Traces). [`ILogger`](/signature/python-net/groupdocs.signature.logging/ilogger/) |
| [save_document_on_empty_delete](/signature/python-net/groupdocs.signature/signaturesettings/save_document_on_empty_delete/) | The flag that determines whether the source document is re‑saved when the Delete method has no signatures to remove. |
| [save_document_on_empty_update](/signature/python-net/groupdocs.signature/signaturesettings/save_document_on_empty_update/) | The flag that determines whether the source document is re‑saved when the `Update` method has no signatures to update. |
| [show_deleted_signatures_info](/signature/python-net/groupdocs.signature/signaturesettings/show_deleted_signatures_info/) | The flag that includes deleted signatures in the Document Info result. |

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
* module [`groupdocs.signature`](/signature/python-net/groupdocs.signature/)
