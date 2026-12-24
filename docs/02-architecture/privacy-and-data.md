# Privacy and Data Handling

## Planned defaults
- Core processing runs in the browser.
- The MVP does not upload images to a server.
- User files are not retained after the page session ends.
- Do not include filenames or sensitive metadata in analytics or logs.

## Metadata categories to inspect
- EXIF: capture time, camera/device, orientation, and camera settings.
- GPS: coordinates or location information, if present.
- IPTC: descriptions, credits, and creator information.
- XMP: additional metadata from applications or workflows.
- Technical metadata: dimensions, format, and color profile where readable.

## User choices
Show metadata categories and explain the consequences of removal. Do not silently remove information. If the initial implementation can only remove metadata through re-encoding, clearly disclose that limitation.

## Content credentials and provenance
Do not claim that metadata cleanup preserves all provenance information. If a format or processing pipeline affects Content Credentials, show a warning and document the observed behavior.

## Privacy checklist
- [ ] Files are not sent to a server without clear consent and a real need.
- [ ] Telemetry does not contain image content or sensitive metadata.
- [ ] Object URLs and buffers are released when no longer needed.
- [ ] Error logs do not expose filenames or metadata.
- [ ] The privacy policy explains the limits of local processing.
