# Project Overview

## Summary
PixelGuard is a proposed web utility that helps creators inspect image metadata and make informed privacy choices before sharing images.

## Problem
Image files may contain additional information such as capture time, device model, orientation, location coordinates, or application metadata. Users may want to review this information before sharing a file.

## Intended users
- Content creators
- Casual photographers
- People who frequently share images online

## Product principles
- **Privacy-first:** browser-side processing is the initial preference.
- **User control:** users choose which metadata categories to remove.
- **Transparency:** explain what was detected and what changed.
- **Quality awareness:** explain that re-encoding may affect quality or color profiles.
- **No misleading claims:** never describe an edited export as an untouched original.

## Early success criteria
- Users can understand the metadata that was detected.
- Users can export a file and review a summary of changes.
- The MVP workflow does not require uploading images to a server.
- Exported files can be reopened and inspected.
