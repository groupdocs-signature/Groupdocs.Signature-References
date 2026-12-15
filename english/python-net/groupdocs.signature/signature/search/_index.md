---
title: search method
second_title: GroupDocs.Signature for Python via .NET API References
description: "Searches for signatures in a document using a list of SearchOptions."
type: docs
url: /python-net/groupdocs.signature/signature/search/
is_root: false
weight: 1060
---


## search {#search_options_list}

Searches for signatures in a document using a list of [`SearchOptions`](/signature/python-net/groupdocs.signature.options/searchoptions/).

Learn more

- More about search electronic signatures in a documents using GroupDocs.Signature: https://docs.groupdocs.com/signature/python-net/search-for-electronic-signatures-in-document/

```python
def search(self, search_options_list):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| search_options_list | `List[SearchOptions]` | The search options collection. |

**Returns:** `SearchResult` containing the list of found signatures.

### Example

```python
from groupdocs.signature import Signature
from groupdocs.signature.options import TextSearchOptions

def search_document_for_signatures():
    with Signature("signed.pdf") as signature:
        # Look for text signatures on every page
        result = signature.search([TextSearchOptions()])
        for found in result.signatures:
            print(f"Text signature '{found.text}' on page {found.page_number}")

if __name__ == "__main__":
    search_document_for_signatures()
```

## search {#search_options_list-predicate}

Searches for signatures in the document using the provided search options and filters the results based on the specified predicate.

Learn more
- More about search electronic signatures in a documents using GroupDocs.Signature: https://docs.groupdocs.com/signature/python-net/search-for-electronic-signatures-in-document/

```python
def search(self, search_options_list, predicate):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| search_options_list | `List[SearchOptions]` | A list of SearchOptions instances defining the criteria for searching signatures. |
| predicate | `Func[BaseSignature, bool]` | The filter predicate to apply on the list of found signatures. |

**Returns:** SearchResult: Contains the signatures that match the specified search options and satisfy the predicate.

## search {#search_options}

```python
def search(self, search_options):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| search_options | `SearchOptions` |  |

## search {#signature_type}

```python
def search(self, signature_type):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| signature_type | `SignatureType` |  |

## search {#signature_types}

Searches for specified signature types in the document by `SignatureType` value.

Learn more

- More about search electronic signatures in a documents using GroupDocs.Signature: https://docs.groupdocs.com/signature/python-net/search-for-electronic-signatures-in-document/

```python
def search(self, signature_types):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| signature_types | `list[SignatureType]` | One or several types of signatures to find. |

**Returns:** SearchResult: Instance containing the list of found signatures.

### Example

```python
from groupdocs.signature import Signature
from groupdocs.signature.options import TextSearchOptions

def search_document_for_signatures():
    with Signature("signed.pdf") as signature:
        # Look for text signatures on every page
        result = signature.search([TextSearchOptions()])
        for found in result.signatures:
            print(f"Text signature '{found.text}' on page {found.page_number}")

if __name__ == "__main__":
    search_document_for_signatures()
```

## search {#predicate}

Searches for signatures in the document using all available search options and filters the results based on the specified predicate.

Learn more

- More about search electronic signatures in a documents using GroupDocs.Signature: [How to search for electronic signatures inside document using C#](https://docs.groupdocs.com/signature/python-net/search-for-electronic-signatures-in-document/)

```python
def search(self, predicate):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| predicate | `Func[BaseSignature, bool]` | The filter predicate to apply on the list of found signatures. |

**Returns:** list[BaseSignature]: A list of `BaseSignature` instances that satisfy the provided predicate.

### Example

```python
from groupdocs.signature import Signature
from groupdocs.signature.options import TextSearchOptions


def search_document_for_signatures():
    with Signature("signed.pdf") as signature:
        # Look for text signatures on every page
        result = signature.search([TextSearchOptions()])
        for found in result.signatures:
            print(f"Text signature '{found.text}' on page {found.page_number}")


if __name__ == "__main__":
    search_document_for_signatures()
```

### Aliases

These names call `search` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `search_list` | `search_list(search_options_list)`<br>`search_list(search_options_list, predicate)` |
| `search_search_options` | `search_search_options(search_options)` |
| `search_signature_type` | `search_signature_type(signature_type)`<br>`search_signature_type(signature_types)` |
| `search_func` | `search_func(predicate)` |

### See Also
* class [`Signature`](/signature/python-net/groupdocs.signature/signature/)
