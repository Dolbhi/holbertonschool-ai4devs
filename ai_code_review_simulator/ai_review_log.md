## AI Review Log

### Inline Comments
- (submissions/views.py:136) Submission validation checks the upload size but not decoded dimensions; a small compressed image can require hundreds of megabytes to process.
- (submissions/views.py:121) photo_key has no model index, so loading a grid of thumbnails can cause repeated full-table scans. Add an index and use a narrower existence/visibility lookup.

### Global Feedback
- The variant tests cover normal dimensions and access control, but not malformed or high-pixel-count images, concurrent generation, or storage failures.
- First-time resizing is synchronous and may run more than once for simultaneous cache misses.