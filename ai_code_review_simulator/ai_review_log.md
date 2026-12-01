## AI Review Log

### Inline Comments
- (submissions/views.py:121) photo_key has no model index, so loading a grid of thumbnails can cause repeated full-table scans. Add an index and use a narrower existence/visibility lookup.
- (submissions/views.py:128) Each request checks the original and then the variant in storage. Repeated image loads also repeat the database check. Consider a safe caching strategy that respects signed-URL expiry.
- (submissions/views.py:136) Submission validation checks the upload size but not decoded dimensions; a small compressed image can require hundreds of megabytes to process.
- (submissions/views.py:137) The broad catch also hides storage failures, invalid configuration, and unexpected bugs as “unsupported format,” then returns a success-shaped redirect to the original.

### Global Feedback
- The visibility and owner checks are a good boundary for serving stored photos.
- The main gap is protecting the synchronous image-decoding path against oversized decoded images.
- The variant tests cover normal dimensions and access control, but not malformed or high-pixel-count images, concurrent generation, or storage failures.
- First-time resizing is synchronous and may run more than once for simultaneous cache misses.