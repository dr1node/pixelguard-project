# Proposed Image Processing Pipeline

## Proposed workflow
1. **Select:** the user chooses a file.
2. **Validate:** check MIME type, extension, size, and decode support.
3. **Inspect:** read metadata supported by the selected parser.
4. **Preview:** show the image and metadata by category.
5. **Configure:** the user chooses export settings and privacy-related metadata options.
6. **Decode:** decode the image into a browser-processable representation.
7. **Process:** apply selected operations, such as re-encoding or optional resizing.
8. **Export:** create a new file in the selected format and quality.
9. **Verify:** reopen the output and inspect metadata and dimensions.
10. **Report:** show a summary and provide the download.

## Conceptual contracts

```ts
type ImageInput = {
  file: File;
  name: string;
  mimeType: string;
  sizeBytes: number;
};

type ExportOptions = {
  format: "image/jpeg" | "image/png" | "image/webp";
  quality?: number;
  removePrivateMetadata: boolean;
  resize?: {
    maxWidth?: number;
    maxHeight?: number;
  };
};

type ProcessingReport = {
  input: { name: string; sizeBytes: number; mimeType: string };
  output: { name: string; sizeBytes: number; mimeType: string };
  metadataFound: string[];
  metadataRemoved: string[];
  warnings: string[];
};
```

These snippets document possible types; they are not a complete implementation.

## Quality policy
- Do not promise lossless output for lossy formats such as JPEG.
- Test PNG transparency and conversion behavior.
- Test WebP browser support and visual output.
- Compare dimensions and file sizes before and after processing.
- Consider a before/after preview.

## Failure cases to handle
- Corrupted or undecodable files.
- Unsupported formats.
- Files that exceed the configured size limit.
- Browser does not support the selected encoder.
- Export MIME type differs from the requested type.
- Metadata cannot be read or the scan is incomplete.
