## AI Review Log

### Inline comments
- (submissions/views.py:136) Bound image dimensions/pixel count before decoding. At this commit, submission validation checks the upload size but not decoded dimensions; a small compressed image can require hundreds of megabytes to process. An authenticated uploader can trigger this endpoint even before submitting the photo, potentially exhausting a server worker.
- (submissions/views.py:121) This query runs for every photo request and materializes every matching submission. photo_key has no model index, so loading a grid of thumbnails can cause repeated full-table scans. Add an index and use a narrower existence/visibility lookup.
- (submissions/views.py:128) Each request checks the original and then the variant in storage; that’s two HEAD calls even when the variant is cached. Since variant URLs route through this endpoint, repeated image loads also repeat the database check. Consider a safe caching strategy that respects signed-URL expiry.
- (core/storage.py:73) This adds a second save method alongside the existing write, but local save writes directly to the destination while write uses an atomic replacement. Concurrent cold requests can expose a partial JPEG. Reuse or consolidate the existing storage write API.
- (submissions/views.py:137) The broad catch also hides storage failures, invalid configuration, and unexpected bugs as “unsupported format,” then returns a success-shaped redirect to the original. Catch expected image-decoding errors specifically and let operational failures surface.

### Global feedback
- Security: The visibility and owner checks are a good boundary for serving stored photos. The main gap is protecting the synchronous image-decoding path against oversized decoded images.
- Performance: First-time resizing is synchronous and may run more than once for simultaneous cache misses. Combined with the unindexed authorization lookup and repeated storage checks, this can make image-heavy responses expensive.
- Maintainability: The variant tests cover normal dimensions and access control, but not malformed or high-pixel-count images, concurrent generation, or storage failures. I’d address the resource limit and storage behavior before merging. Recommendation: request changes