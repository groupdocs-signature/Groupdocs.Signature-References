---
title: QrCodeTextEncoding class
second_title: GroupDocs.Signature for Python via .NET API References
description: "QrCodeTextEncoding enum — GroupDocs.Signature for Python via .NET API reference."
type: docs
url: /python-net/groupdocs.signature.domain/qrcodetextencoding/
is_root: false
weight: 560
---


## QrCodeTextEncoding class

The QrCodeTextEncoding type exposes the following members:

### Fields
| Field | Description |
| :- | :- |
| [AUTO](/signature/python-net/groupdocs.signature.domain/qrcodetextencoding/auto/) | The compact encoding. Text with a character that is neither Latin-1 nor Shift_JIS, such as an em dash or an emoji, is written as UTF-8 with an ECI header. |
| [UTF8](/signature/python-net/groupdocs.signature.domain/qrcodetextencoding/utf8/) | Text with any non-ASCII character is written as UTF-8 with an ECI header. Phone and other readers read it more reliably; the code can be larger. Not supported by Micro QR. |

### See Also
* module [`groupdocs.signature.domain`](/signature/python-net/groupdocs.signature.domain/)
