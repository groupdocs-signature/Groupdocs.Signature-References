---
title: password property
second_title: GroupDocs.Signature for Python via .NET API References
description: "The password used to save the signed document with password protection."
type: docs
url: /python-net/groupdocs.signature.options/saveoptions/password/
is_root: false
weight: 2030
---


## password property

The password used to save the signed document with password protection. Not supported for Image documents.

For PDF documents this is the open (user) password, and it applies to digital signatures as well.

The owner password is [`PdfSaveOptions.PermissionsPassword`](/signature/python-net/groupdocs.signature.options/pdfsaveoptions/permissions_password/), or a random one when it is not set.

A PDF document that already has digital signatures and is signed with digital signatures only keeps its current protection, because changing it would break the existing signatures.

### Definition:
```python
@property
def password(self):
    ...
@password.setter
def password(self, value):
    ...
```

### See Also
* class [`SaveOptions`](/signature/python-net/groupdocs.signature.options/saveoptions/)
