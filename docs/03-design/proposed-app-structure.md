# Proposed Application Repository Structure

This is a **proposal for a future application repository**, not an implemented codebase.

```text
pixelguard/
├── README.md
├── package.json
├── next.config.ts
├── tsconfig.json
├── public/
│   └── icons/
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── privacy/
│   │       └── page.tsx
│   ├── components/
│   │   ├── upload/
│   │   ├── preview/
│   │   ├── metadata/
│   │   ├── export/
│   │   └── shared/
│   ├── features/
│   │   ├── image-inspection/
│   │   ├── image-processing/
│   │   ├── metadata-privacy/
│   │   └── export-report/
│   ├── domain/
│   │   ├── image.ts
│   │   ├── metadata.ts
│   │   └── export-options.ts
│   ├── lib/
│   │   ├── browser/
│   │   ├── metadata/
│   │   └── validation/
│   ├── workers/
│   │   └── image.worker.ts
│   └── styles/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
└── docs/
```

## Directory responsibilities
- `app/`: routing and page composition.
- `components/`: reusable UI components.
- `features/`: feature-level use cases connecting UI and domain logic.
- `domain/`: core types and rules without UI dependencies.
- `lib/`: adapters for external libraries and browser APIs.
- `workers/`: tasks moved off the main thread.
- `tests/`: unit tests, integration tests, and safe test fixtures.

## Dependency guidelines
- `domain/` must not import React or UI components.
- `components/` should not contain complex metadata parsing logic.
- `features/` orchestrates use cases.
- `lib/` wraps external libraries so they can be replaced more easily.
- Workers communicate through typed messages.
