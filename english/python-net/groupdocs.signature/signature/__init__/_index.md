---
title: __init__ constructor
second_title: GroupDocs.Signature for Python via .NET API References
description: "Initializes a new instance of Signature class with document provided by stream."
type: docs
url: /python-net/groupdocs.signature/signature/__init__/
is_root: false
weight: 10
---


## __init__ {#document}

Initializes a new instance of [`Signature`](/signature/python-net/groupdocs.signature/signature/) class with document provided by stream.

```python
def __init__(self, document):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | The document content stream. Learn more - More about GroupDocs.Signature for Python via .NET features: https://docs.groupdocs.com/signature/python-net/developer-guide/ |

## __init__ {#document-load_options}

Initializes a new instance of [`Signature`](/signature/python-net/groupdocs.signature/signature/) with a document provided by a stream and load options [`Signature.load_options`](/signature/python-net/groupdocs.signature/signature/).

- More about GroupDocs.Signature for Python via .NET features: Developer Guide (https://docs.groupdocs.com/signature/python-net/developer-guide/)

```python
def __init__(self, document, load_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | The document content stream. |
| load_options | `LoadOptions` | The document load options. |

## __init__ {#document-settings}

Initializes a new [`Signature`](/signature/python-net/groupdocs.signature/signature/) instance with a document stream and optional signature settings.

```python
def __init__(self, document, settings):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | The document content stream. |
| settings | `SignatureSettings` | The signature settings. Learn more: - More about GroupDocs.Signature for Python via .NET features: [Developer Guide](https://docs.groupdocs.com/signature/python-net/developer-guide/) |

## __init__ {#document-load_options-settings}

Initializes new instance of [`Signature`](/signature/python-net/groupdocs.signature/signature/) class with a document stream, load options, and signature settings.

- More about GroupDocs.Signature for Python via .NET features: Developer Guide (https://docs.groupdocs.com/signature/python-net/developer-guide/)

```python
def __init__(self, document, load_options, settings):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | The document content stream. |
| load_options | `LoadOptions` | The document load options. |
| settings | `SignatureSettings` | The signature settings. |

## __init__ {#file_path}

Initializes a new [`Signature`](/signature/python-net/groupdocs.signature/signature/) instance with the document provided by a file path.

Learn more:

- More about GroupDocs.Signature for Python via .NET features: https://docs.groupdocs.com/signature/python-net/developer-guide/

```python
def __init__(self, file_path):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | Absolute or relative file path. |

### Example

```python
from groupdocs.signature import Signature

def open_document():
    with Signature("signed.pdf") as signature:
        # Use the signature object for operations such as search or verify
        pass
```

## __init__ {#file_path-load_options}

Initializes a new [`Signature`](/signature/python-net/groupdocs.signature/signature/) instance with the document provided by a file path and optional load options.

- More about GroupDocs.Signature for Python via .NET features: <https://docs.groupdocs.com/signature/python-net/developer-guide/>

```python
def __init__(self, file_path, load_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | Absolute or relative file path. |
| load_options | `LoadOptions` | The document load options. |

## __init__ {#file_path-settings}

Initializes a new instance of [`Signature`](/signature/python-net/groupdocs.signature/signature/) with a document provided by file path and [`SignatureSettings`](/signature/python-net/groupdocs.signature/signaturesettings/).

- More about GroupDocs.Signature for Python via .NET features: Developer Guide (https://docs.groupdocs.com/signature/python-net/developer-guide/)

```python
def __init__(self, file_path, settings):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | Absolute or relative file path. |
| settings | `SignatureSettings` | The signature settings. |

## __init__ {#file_path-load_options-settings}

Initializes a new [`Signature`](/signature/python-net/groupdocs.signature/signature/) instance with the document provided by a file path, load options, and signature settings.

Learn more:

- More about GroupDocs.Signature for Python via .NET features: [Developer Guide](https://docs.groupdocs.com/signature/python-net/developer-guide/)

```python
def __init__(self, file_path, load_options, settings):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | Absolute or relative file path. |
| load_options | `LoadOptions` | The document load options. |
| settings | `SignatureSettings` | The signature settings. |

### See Also
* class [`Signature`](/signature/python-net/groupdocs.signature/signature/)
