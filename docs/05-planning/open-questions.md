# Open Questions

The following decisions are not final.

## Product
- Should the MVP process one image at a time or support batches?
- Should resizing be included in the MVP or postponed?
- Should users be able to download a privacy report?

## Technology
- Should Canvas API or WebCodecs be the primary processing path?
- Which metadata library is the best fit after testing?
- What should the initial file size limit be?
- Which browsers and devices are in the support target?

## Privacy
- Should re-encoding remove all metadata, or should users control categories individually?
- How should the UI explain metadata that cannot be verified?
- Is offline/PWA support worth exploring?

## Quality
- Which metrics and visual inspection methods are sufficient for the MVP?
- How should color profiles and EXIF orientation be handled?
- How should transparency be communicated when an export format does not support it?
