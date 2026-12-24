# Planning Roadmap

This roadmap is indicative. Timelines may change after technical validation.

| Phase | Focus | Expected outcome |
|---|---|---|
| 0 | Discovery | requirements, constraints, user flow |
| 1 | Technical spike | test Canvas/WebCodecs, Exifr, browser formats |
| 2 | UX prototype | upload, metadata, and export wireframes |
| 3 | Core pipeline | validation, decode, encode, and download |
| 4 | Metadata privacy | scan, cleanup policy, and re-scan |
| 5 | Quality and privacy | quality tests, compatibility, network checks |
| 6 | MVP review | documentation, known issues, release decision |

## Decision gates
Before full implementation:
- Confirm which metadata fields can actually be read.
- Test whether re-encoding removes or preserves each metadata category.
- Measure performance with large files.
- Define minimum browser support.
- Document unsupported formats.
