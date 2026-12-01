# Pull Request: Add resizable thumbnails

## Summary
Implements requesting different sized thumbnails. Adds new query parameter `?size=thumbnail|normal|original`.

## Changes
- Added GET /api/v1/photos/<photo_key>?size=thumbnail|normal|original; resizes to 400px / 1200px, caches variants, never upscales, and enforces photo visibility.
- Submission responses now include thumbnail_url and photo_url; map, gallery, plant, and moderation endpoints use the appropriate size.
- Added Pillow/HEIC support and tests. Full suite: 98 tests passed.

## Context
~260 LOC. Related issue: #24.