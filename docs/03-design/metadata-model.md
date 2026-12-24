# Metadata Model

## Purpose
Present metadata in an understandable way without assuming every field is always available.

## Conceptual model

```ts
type MetadataCategory = "EXIF" | "GPS" | "IPTC" | "XMP" | "TECHNICAL";

type MetadataEntry = {
  key: string;
  label: string;
  category: MetadataCategory;
  value: string | number | boolean | null;
  sensitive: boolean;
  readable: boolean;
};

type MetadataScanResult = {
  supported: boolean;
  entries: MetadataEntry[];
  warnings: string[];
};
```

## UI guidance
- Use human-readable labels, not only technical field names.
- Mark location and time categories as potentially sensitive.
- Distinguish “not found” from “could not be inspected.”
- Avoid showing exact coordinates in the default summary view.
- Explain that scan results depend on parser support.
