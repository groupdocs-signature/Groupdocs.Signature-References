---
title: GifSaveOptions class
second_title: GroupDocs.Signature for Python via .NET API References
description: "Represents GIF format save options for image documents."
type: docs
url: /python-net/groupdocs.signature.options/gifsaveoptions/
is_root: false
weight: 190
---


## GifSaveOptions class

Represents GIF format save options for image documents.

The GifSaveOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/signature/python-net/groupdocs.signature.options/gifsaveoptions/__init__/) | Initializes GifSaveOptions with default values. |

### Properties
| Property | Description |
| :- | :- |
| [background_color_index](/signature/python-net/groupdocs.signature.options/gifsaveoptions/background_color_index/) | The GIF background color index. |
| [color_resolution](/signature/python-net/groupdocs.signature.options/gifsaveoptions/color_resolution/) | The GIF color resolution. |
| [do_palette_correction](/signature/python-net/groupdocs.signature.options/gifsaveoptions/do_palette_correction/) | The palette correction is always applied; image colors are analyzed to build the best matching palette. |
| [has_trailer](/signature/python-net/groupdocs.signature.options/gifsaveoptions/has_trailer/) | The flag indicating whether the GIF includes a trailer. |
| [interlaced](/signature/python-net/groupdocs.signature.options/gifsaveoptions/interlaced/) | The image is interlaced when set to True. |
| [is_palette_sorted](/signature/python-net/groupdocs.signature.options/gifsaveoptions/is_palette_sorted/) | The value indicating whether palette entries are sorted. |
| [pixel_aspect_ratio](/signature/python-net/groupdocs.signature.options/gifsaveoptions/pixel_aspect_ratio/) | The GIF pixel aspect ratio. |
| [add_missing_extenstion](/signature/python-net/groupdocs.signature.options/saveoptions/add_missing_extenstion/) | The flag that determines whether to automatically add an extension when it is missing in the output file path. Default value is False. (inherited from [`SaveOptions`](/signature/python-net/groupdocs.signature.options/saveoptions/)) |
| [file_format](/signature/python-net/groupdocs.signature.options/imagesaveoptions/file_format/) | The file format of the signed document. (inherited from [`ImageSaveOptions`](/signature/python-net/groupdocs.signature.options/imagesaveoptions/)) |
| [overwrite_existing_files](/signature/python-net/groupdocs.signature.options/saveoptions/overwrite_existing_files/) | The flag indicating whether to overwrite an existing file with the new output file. (inherited from [`SaveOptions`](/signature/python-net/groupdocs.signature.options/saveoptions/)) |
| [password](/signature/python-net/groupdocs.signature.options/saveoptions/password/) | The password used to save the signed document with password protection. Not supported for Image documents. (inherited from [`SaveOptions`](/signature/python-net/groupdocs.signature.options/saveoptions/)) |
| [use_original_password](/signature/python-net/groupdocs.signature.options/saveoptions/use_original_password/) | The flag indicating whether to use the password from [`LoadOptions`](/signature/python-net/groupdocs.signature.options/loadoptions/) when saving the signed document as protected. The default value is True. Not supported for Image documents. (inherited from [`SaveOptions`](/signature/python-net/groupdocs.signature.options/saveoptions/)) |

### See Also
* module [`groupdocs.signature.options`](/signature/python-net/groupdocs.signature.options/)
