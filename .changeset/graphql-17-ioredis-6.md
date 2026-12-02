---
'@requence/socketql': minor
---

Added support for `graphql` 17 and `ioredis` 6. The peer dependency ranges are now `^16.11.0 || ^17.0.0` for `graphql` and `^5.9.3 || ^6.0.0` for `ioredis`, so existing setups keep working. The `@n1ru4l/*` live query packages were updated to their latest releases, which is required for live queries on root fields without arguments to be invalidated correctly under `graphql` 17.
