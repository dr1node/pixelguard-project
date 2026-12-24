# PixelGuard — Documentation Repository

> Planning and technical documentation only. This repository does **not** contain a working application.

PixelGuard is a proposed privacy-first web tool for inspecting image metadata and exporting images with clear processing choices.

## Project status
- Stage: Planning / pre-implementation
- Documentation version: 0.3
- Architecture decisions: Proposed; subject to validation through prototypes

## MVP direction
1. Load images locally in the browser.
2. Inspect supported metadata.
3. Offer explicit processing and export options.
4. Let users remove selected privacy-related metadata where technically supported.
5. Re-scan exported files and provide a processing summary.

PixelGuard is not intended to remove invisible AI watermarks, bypass AI detectors, or misrepresent edited images as untouched originals.

## Where to start
1. [Project overview](docs/01-project/overview.md)
2. [Scope and non-goals](docs/01-project/scope.md)
3. [Architecture proposal](docs/02-architecture/overview.md)
4. [Image processing pipeline](docs/02-architecture/image-pipeline.md)
5. [Proposed application repository structure](docs/03-design/proposed-app-structure.md)
6. [Roadmap](docs/05-planning/roadmap.md)

## Important note
All technology choices and architecture described here are initial hypotheses. Validate browser capabilities, format support, output quality, and metadata behavior before committing to an implementation.
