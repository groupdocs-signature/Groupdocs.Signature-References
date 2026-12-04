---
title: GroupDocs.Signature.Domain
second_title: GroupDocs.Signature for .NET API Reference
description: The namespace provides classes for working with document representation.
type: docs
weight: 20
url: /net/groupdocs.signature.domain/
---

The namespace provides classes for working with document representation.

## Classes

| Class | Description |
| --- | --- |
| [Background](./background) | Represents background appearance |
| [BarcodeSignature](./barcodesignature) | Contains Barcode Signature properties. |
| [BarcodeType](./barcodetype) | Specifies Barcode type properties. |
| [BarcodeTypes](./barcodetypes) | Barcode Types container. |
| [BaseSignature](./basesignature) | Describes base class for signatures. |
| [Border](./border) | Represents border appearance |
| [CertificateMetadataSignature](./certificatemetadatasignature) | Contains Certificate Metadata Signature properties. |
| [CheckboxFormFieldSignature](./checkboxformfieldsignature) | Contains check-box input form field signature properties. |
| [ComboboxFormFieldSignature](./comboboxformfieldsignature) | Contains combo-box input form field signature properties. |
| [Corners](./corners) | Represents corners of a square graphical object. |
| [DeleteResult](./deleteresult) | Result of signature(s) deletion from the document. |
| [DigitalFormFieldSignature](./digitalformfieldsignature) | Contains digital signature input form field properties for Pdf Documents. |
| [DigitalSignature](./digitalsignature) | Contains Digital signature properties. |
| [DocumentInfo](./documentinfo) | Defines document description properties. |
| [DocumentResultSignature](./documentresultsignature) | Result of processing archive document signing process for document with newly created signatures. |
| [FileType](./filetype) | Represents file type. |
| [FormFieldSignature](./formfieldsignature) | Contains Form field signature properties. |
| [ImageMetadataSignature](./imagemetadatasignature) | Contains Image Metadata signature properties. |
| [ImageSignature](./imagesignature) | Contains Image signature properties. |
| [MetadataSignature](./metadatasignature) | Contains Metadata signature properties. |
| [MetadataSignatureCollection](./metadatasignaturecollection) | Collection of Metadata signature objects. |
| [Padding](./padding) | Represents padding or margin information associated with element. |
| [PageInfo](./pageinfo) | Document page description class |
| [PdfDigitalSignature](./pdfdigitalsignature) | Contains Pdf Digital signature properties. |
| [PdfMetadataSignature](./pdfmetadatasignature) | Contains Pdf Metadata signature properties. |
| [PdfMetadataSignatures](./pdfmetadatasignatures) | Contains standard Metadata signatures to be used for Pdf document Metadata Signature Options. |
| [PresentationMetadataSignature](./presentationmetadatasignature) | Contains Presentation metadata signature properties. |
| [ProcessLog](./processlog) | Represents document process details. |
| [QrCodeSignature](./qrcodesignature) | Contains QR-code signature properties. |
| [QrCodeType](./qrcodetype) | Specify QRCode type properties. |
| [QrCodeTypes](./qrcodetypes) | QRCode Types container. |
| [RadioButtonFormFieldSignature](./radiobuttonformfieldsignature) | Contains radio-button input form field signature properties. |
| [SearchResult](./searchresult) | Result of searching for signatures in specified document. |
| [SignatureFont](./signaturefont) | Creates instance of SignatureFont class to specify Font properties. |
| [SignResult](./signresult) | Result of signing process for document with newly created signatures. |
| [SpreadsheetMetadataSignature](./spreadsheetmetadatasignature) | Contains Spreadsheet Metadata Signature properties. |
| [SquareBorder](./squareborder) | Instance to keep Border line properties for square stamp line. |
| [StampLine](./stampline) | Specify Stamp line properties. |
| [StampType](./stamptype) | Specify stamp type properties. |
| [StampTypes](./stamptypes) | Stamp types container. |
| [TextFormFieldSignature](./textformfieldsignature) | Contains text input form field signature properties for Pdf Document |
| [TextSignature](./textsignature) | Contains Text signature properties. |
| [UpdateResult](./updateresult) | Result of modification of signatures in the document. |
| [VerificationResult](./verificationresult) | Instance to keep results of verification process. |
| [WordProcessingMetadataSignature](./wordprocessingmetadatasignature) | Contains WordProcessing Metadata Signature properties. |
## Structures

| Structure | Description |
| --- | --- |
| [TimeStamp](./timestamp) | Represents data to get time stamp from third-party site. |
## Interfaces

| Interface | Description |
| --- | --- |
| [IAlignment](./ialignment) | Describes signature area alignment on a document page. |
| [IDocumentInfo](./idocumentinfo) | Defines document description properties. |
| [IRectangle](./irectangle) | Defines interface properties for signature area on a document page. |
| [IResult](./iresult) | Common interface for signature process result. |
| [IRotation](./irotation) | Defines properties for signature rotation. |
| [ITextAlignment](./itextalignment) | Defines alignment properties for text on text signatures. |
| [ITransparency](./itransparency) | Define Transparency property for different objects appearances |
## Enumeration

| Enumeration | Description |
| --- | --- |
| [CodeTextAlignment](./codetextalignment) | Alignment of code text for Barcodes and QR-codes. |
| [DashStyle](./dashstyle) | Represents style of dash drawing lines on documents. |
| [DocumentType](./documenttype) | Defines the Document type. |
| [FormFieldType](./formfieldtype) | Specifies Form Field type. |
| [FormTextFieldType](./formtextfieldtype) | Defines types of text for WordsProcessing document form fields. |
| [HashAlgorithm](./hashalgorithm) | Specifies the hash algorithm used for cryptographic signing. |
| [HorizontalAlignment](./horizontalalignment) | Specifies horizontal alignment of element on a document page. |
| [ImageSaveFileFormat](./imagesavefileformat) | Defines different save file formats. |
| [MeasureType](./measuretype) | Specifies measure units of signature on a document page. |
| [MetadataType](./metadatatype) | Specifies the supported Metadata signature data type of the value. |
| [OoxmlCompliance](./ooxmlcompliance) | Specifies the OOXML compliance level for WordProcessing documents. When set on save, overrides the original document's compliance; otherwise the loaded document's compliance is preserved on save. |
| [PdfDigitalSignatureType](./pdfdigitalsignaturetype) | Describes enumeration of PDF digital signature type. |
| [PdfSaveFileFormat](./pdfsavefileformat) | Defines different save file formats. |
| [PdfTextAnnotationBorderEffect](./pdftextannotationbordereffect) | Describes effect which should be applied to the border of the PDF text annotations. |
| [PdfTextStickerIcon](./pdftextstickericon) | Describes enumeration of PDF Text annotation sticker icon appearance. |
| [PdfTextStickerState](./pdftextstickerstate) | Describes enumeration of PDF text annotation sticker states. |
| [PresentationSaveFileFormat](./presentationsavefileformat) | Defines different save file formats. |
| [ProcessStatus](./processstatus) | Specifies status of signing and verification processes. |
| [ProcessType](./processtype) | Defines supported process with documents like Info, Preview, Sign, Verify, Search, Update, Delete |
| [QrCodeTextEncoding](./qrcodetextencoding) | How the text of a QR code is encoded. |
| [ShapePosition](./shapeposition) | Specifies shape position in the document layout |
| [SignatureType](./signaturetype) | Defines supported types of signatures for various processes like Sign, Verify, Search, Update, Delete |
| [SpreadsheetSaveFileFormat](./spreadsheetsavefileformat) | Defines different save formats for Spreadsheet documents. |
| [StampBackgroundCropType](./stampbackgroundcroptype) | Specifies crop type of background layer on Stamp elements. |
| [StampTextRepeatType](./stamptextrepeattype) | Specifies type of text repeat for stamp lines. |
| [StretchMode](./stretchmode) | Represents stretch mode of signature area on a document page. |
| [TextHorizontalAlignment](./texthorizontalalignment) | Specifies text horizontal alignment inside a signature. |
| [TextMatchType](./textmatchtype) | Specifies text match type in string. |
| [TextShapeType](./textshapetype) | Specifies types of text shapes. |
| [TextSignatureImplementation](./textsignatureimplementation) | Specifies type of implementation for PDF text signature. |
| [TextVerticalAlignment](./textverticalalignment) | Specifies text vertical alignment inside a signature. |
| [VerticalAlignment](./verticalalignment) | Specifies vertical alignment of element on a document page. |
| [WordProcessingSaveFileFormat](./wordprocessingsavefileformat) | Defines different save file formats for WordProcessing documents. |
| [WordProcessingTextSignatureImplementation](./wordprocessingtextsignatureimplementation) | Specifies type of text signature implementation for WordProcessing documents. |
| [XAdESType](./xadestype) | Type of XML Advanced Electronic Signature (XAdES). |

<!-- DO NOT EDIT: generated by xmldocmd for GroupDocs.Signature.dll -->
