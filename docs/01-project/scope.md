# Scope, Non-Goals, and MVP Boundaries

## In scope
- Image file validation and size limits.
- Image preview.
- Inspection of metadata supported by the chosen parser.
- Metadata categories such as EXIF, GPS, IPTC, XMP, and technical fields where available.
- Image re-encoding through supported browser APIs.
- JPEG, PNG, and WebP export where browser support allows.
- User-controlled removal of privacy-related metadata.
- Re-inspection of exported files.
- A user-readable processing summary.

## Out of scope
- Removing or disguising invisible AI watermarks.
- Bypassing AI detectors or authenticity checks.
- Altering images to conceal their origin.
- Claiming an edited export is an untouched camera original.
- Cloud storage, accounts, payments, and collaboration in the MVP.
- Full RAW/HEIC support without technical validation.

## Limitations to communicate in the UI
- Not all metadata can necessarily be read by every browser or library.
- Re-encoding may change compression, color, file size, and detail.
- Metadata unknown to the parser may go undetected.
- Metadata removal is not the same as removing a watermark embedded in image pixels.
