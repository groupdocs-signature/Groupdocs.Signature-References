---
title: custom_sign_hash method
second_title: GroupDocs.Signature for Python via .NET API References
description: "Signs the given hash using a custom signing implementation."
type: docs
url: /python-net/groupdocs.signature.options/icustomsignhash/custom_sign_hash/
is_root: false
weight: 1010
---


## custom_sign_hash {#signable_hash-hash_algorithm-signature_context}

Signs the given hash using a custom signing implementation.

signable_hash is already a digest, computed with hash_algorithm (32 bytes for `HashAlgorithm.sha256`). Sign it as it is, for example with:

```csharp
RSA.SignHash(signableHash, HashAlgorithmName.SHA256, RSASignaturePadding.Pkcs1)
```

Do not pass it to a method that hashes its input, such as `RSA.SignData`: the document would then carry a signature over the wrong value and fail verification.

```python
def custom_sign_hash(self, signable_hash, hash_algorithm, signature_context):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| signable_hash | `list[int]` | The hash value to be signed; a digest, not the data. |
| hash_algorithm | `HashAlgorithm` | The hash algorithm used to generate the hash. |
| signature_context | `SignatureContext` | The context providing additional signature-related options. |

**Returns:** bytes: The signed hash as a byte array.

### Example

```python
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import padding, utils
from cryptography.hazmat.primitives.serialization import pkcs12

from groupdocs.signature import Signature
from groupdocs.signature.domain import HashAlgorithm
from groupdocs.signature.options import DigitalSignOptions

with open("certificate.pfx", "rb") as f:
    key, certificate, _ = pkcs12.load_key_and_certificates(f.read(), b"1234567890")


class KeySigner:
    """Signs the digest the engine computed; call a key vault or an HSM here instead."""

    def custom_sign_hash(self, signable_hash, hash_algorithm, signature_context):
        return key.sign(signable_hash, padding.PKCS1v15(), utils.Prehashed(hashes.SHA256()))


with Signature("sample.pdf") as signature:
    options = DigitalSignOptions("certificate.pfx")
    options.password = "1234567890"
    options.hash_algorithm = HashAlgorithm.SHA256
    options.custom_sign_hash = KeySigner()
    signature.sign("signed.pdf", options)
```

### Aliases

These names call `custom_sign_hash` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `custom_sign_hash_bytes` | `custom_sign_hash_bytes(signable_hash, hash_algorithm, signature_context)` |

### See Also
* class [`ICustomSignHash`](/signature/python-net/groupdocs.signature.options/icustomsignhash/)
