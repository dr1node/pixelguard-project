# Testing Strategy

## Test groups
1. **Unit:** file validation, metadata mapping, and export option rules.
2. **Integration:** inspect → process → export → re-scan.
3. **Browser compatibility:** target desktop and mobile browsers.
4. **Quality checks:** dimensions, transparency, file size, and visual inspection.
5. **Privacy checks:** confirm that the local workflow makes no network upload.

## Test file matrix
- JPEG with and without EXIF.
- PNG with transparency.
- WebP.
- Images without metadata.
- Large files within the product's configured limits.
- Corrupted files or extensions that do not match file content.

Use self-created test files or assets with clear licenses. Do not commit personal photos or real location metadata to the repository.

## MVP acceptance criteria
- Valid images can be previewed.
- Supported metadata is displayed with clear status information.
- Users can choose export options.
- Exported files can be reopened.
- The summary distinguishes metadata detected, removed, and not verifiable.
- Errors are handled without freezing the page.
