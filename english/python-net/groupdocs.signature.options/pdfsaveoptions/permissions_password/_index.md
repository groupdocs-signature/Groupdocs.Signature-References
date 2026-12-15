---
title: permissions_password property
second_title: GroupDocs.Signature for Python via .NET API References
description: "The permissions password (the primary password) required to change permission settings."
type: docs
url: /python-net/groupdocs.signature.options/pdfsaveoptions/permissions_password/
is_root: false
weight: 2030
---


## permissions_password property

The permissions password (the primary password) required to change permission settings.

This is the owner password of the PDF document. Setting it on its own also protects the document, without an open password. When it is not set and the document is protected ([`SaveOptions.password`](/signature/python-net/groupdocs.signature.options/saveoptions/password/) or [`PdfSaveOptions.permissions`](/signature/python-net/groupdocs.signature.options/pdfsaveoptions/permissions/)), a random owner password is used: the open password then gives access within the permissions, and nobody can change the permissions later.

### Definition:
```python
@property
def permissions_password(self):
    ...
@permissions_password.setter
def permissions_password(self, value):
    ...
```

### See Also
* class [`PdfSaveOptions`](/signature/python-net/groupdocs.signature.options/pdfsaveoptions/)
