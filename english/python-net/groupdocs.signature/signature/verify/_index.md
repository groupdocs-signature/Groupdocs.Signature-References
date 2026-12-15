---
title: verify method
second_title: GroupDocs.Signature for Python via .NET API References
description: "Verifies the document signatures with given VerifyOptions data."
type: docs
url: /python-net/groupdocs.signature/signature/verify/
is_root: false
weight: 1090
---


## verify {#verify_options}

Verifies the document signatures with given VerifyOptions data.

- More about electronically signed documents verification using GroupDocs.Signature: https://docs.groupdocs.com/signature/python-net/verify-document-for-signatures/

```python
def verify(self, verify_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| verify_options | `VerifyOptions` | The signature verification options. |

**Returns:** VerificationResult. The `is_valid` property of the result is `True` when the verification process succeeds.

### Example

```python
from groupdocs.signature import Signature
from groupdocs.signature.options import TextVerifyOptions


def verify_text_signature():
    with Signature("signed.pdf") as signature:
        options = TextVerifyOptions("John Smith")
        result = signature.verify(options)
        print(f"Document is signed by John Smith: {result.is_valid}")


if __name__ == "__main__":
    verify_text_signature()
```

## verify {#verify_options-predicate}

Verifies the document signatures using the provided verification options and filters the results based on the specified predicate.

- More about electronically signed documents verification using GroupDocs.Signature: How to verify document is electronically signed https://docs.groupdocs.com/signature/python-net/verify-document-for-signatures/

```python
def verify(self, verify_options, predicate):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| verify_options | `VerifyOptions` | The signature verification options. |
| predicate | `Func[BaseSignature, bool]` | A callable that receives a `BaseSignature` and returns `bool`, used to filter which signatures should be verified. |

**Returns:** list[BaseSignature]: Signatures that satisfy the provided predicate.

### Example

```python
from groupdocs.signature import Signature
from groupdocs.signature.options import TextVerifyOptions

def verify_text_signature():
    with Signature("signed.pdf") as signature:
        options = TextVerifyOptions("John Smith")
        signatures = signature.verify(options, lambda s: True)
        print(f"Found {len(signatures)} matching signature(s).")

if __name__ == "__main__":
    verify_text_signature()
```

## verify {#verify_options_list}

Verifies the document signatures with list of VerifyOptions data.

Learn more

- More about electronically signed documents verification using GroupDocs.Signature: https://docs.groupdocs.com/signature/python-net/verify-document-for-signatures/

```python
def verify(self, verify_options_list):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| verify_options_list | `List[VerifyOptions]` | The signature verification options collection. Instance of `GroupDocs.Signature.Options.VerifyOptionsCollection`. |

**Returns:** VerificationResult: Instance of `VerificationResult`. Property `VerificationResult.is_valid` returns True if verification process was successful.

### Example

```python
from groupdocs.signature import Signature
from groupdocs.signature.options import TextVerifyOptions

def verify_text_signature():
    with Signature("signed.pdf") as signature:
        options = TextVerifyOptions("John Smith")
        result = signature.verify(options)
        print(f"Document is signed by John Smith: {result.is_valid}")

if __name__ == "__main__":
    verify_text_signature()
```

## verify {#verify_options_list-predicate}

Verifies document signatures using the provided verification options and filters the results with the given predicate.

- More about electronically signed documents verification using GroupDocs.Signature: [How to verify document is electronically signed in C#](https://docs.groupdocs.com/signature/python-net/verify-document-for-signatures/)

```python
def verify(self, verify_options_list, predicate):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| verify_options_list | `List[VerifyOptions]` | The signature verification options collection. |
| predicate | `Func[BaseSignature, bool]` | The filter predicate to determine which signatures should be verified. |

**Returns:** list[`BaseSignature`]: List of signatures that satisfy the provided predicate.

### Aliases

These names call `verify` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `verify_verify_options` | `verify_verify_options(verify_options)`<br>`verify_verify_options(verify_options, predicate)` |
| `verify_list` | `verify_list(verify_options_list)`<br>`verify_list(verify_options_list, predicate)` |

### See Also
* class [`Signature`](/signature/python-net/groupdocs.signature/signature/)
