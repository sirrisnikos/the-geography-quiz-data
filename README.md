# The Geography Quiz: photos and data

What The Geography Quiz app downloads without a store update.

- `manifest.json`: every synced JSON file and its version (a content hash).
- `postcards/index.json`: every postcard photo with its clues and full
  attribution.
- `postcards/img/<id>.webp`: the photo (360° ones up to 5760 px wide, flat
  ones 1600 px), and `<id>_s.webp` (480 px).
- `LICENSE-photos.md`: the author and the licence of every photo.

The photos belong to their authors and keep their own licences: see
`LICENSE-photos.md` before using one. Faces are blurred.

The files are written by scripts. A photo is never changed in place: a new
version gets a new id, because the CDN caches photos for a long time.
