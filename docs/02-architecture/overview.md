# Proposed Architecture

## Initial approach
A **client-side-first** architecture: files are processed on the user's device through the browser. A backend is not required for the core MVP workflow.

## Conceptual flow

```mermaid
flowchart TD
    A[User selects image] --> B[File validation]
    B --> C[Metadata inspection]
    C --> D[Preview and user choices]
    D --> E[Decode image]
    E --> F[Optional resize / re-encode]
    F --> G[Metadata privacy policy]
    G --> H[Export file]
    H --> I[Re-scan and quality checks]
    I --> J[Download and summary]
```

## Suggested layers
1. **Presentation:** pages, UI components, and process states.
2. **Application:** use cases such as inspect, process, and export.
3. **Domain:** metadata types, privacy rules, and export options.
4. **Infrastructure:** metadata parser and browser API adapters.

## Candidate technology stack
| Area | Candidate | Notes |
|---|---|---|
| Framework | Next.js + React | Initial option, not a final decision |
| Language | TypeScript | Types for files, options, and results |
| Styling | Tailwind CSS | Optional |
| Metadata | Exifr | Validate its support and limitations |
| Processing | Canvas API / WebCodecs | Choose based on compatibility and quality tests |
| Background work | Web Workers | For potentially expensive tasks |
| Hosting | Vercel or static hosting | Suitable if the app remains client-side |
| Backend | None for the MVP | Revisit only if a real need emerges |

## Design principles
- Keep metadata parsing separate from the UI.
- Never modify the source file in place.
- Create a new file for every export.
- Show format, dimensions, file size, and export settings.
- Handle decode and encode failures explicitly.
- Do not send files to a server by default.

## Architecture risks
- Browser APIs differ across browsers.
- Format and metadata support is inconsistent.
- Large files can exhaust available memory.
- Canvas may affect color profiles or transparency if the pipeline is not tested.
