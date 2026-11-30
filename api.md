# GitHub Actions cache service API

GitHub.com retired the v1 cache service on April 15, 2025 and uses v2.
GitHub's Actions toolkit still selects v1 on GitHub Enterprise Server.
This Go client supports both protocols.
[GitHub's shutdown announcement](https://github.blog/changelog/2025-03-20-notification-of-upcoming-breaking-changes-in-github-actions/)

## Service selection and authentication

`TryEnv` reads the runner environment. When `ACTIONS_CACHE_SERVICE_V2` parses
as true, it selects v2 and reads `ACTIONS_RESULTS_URL`. Otherwise it selects
v1 and reads `ACTIONS_CACHE_URL`. This selection also applies on GitHub
Enterprise Server. This library also accepts
`ACTIONS_CACHE_API_FORCE_VERSION=v1` or `v2` to override that choice in tests.
Callers that construct a client with `New` supply the URL and version directly.
[Toolkit service selection](https://github.com/actions/toolkit/blob/main/packages/cache/src/internal/config.ts)

The runner supplies `ACTIONS_RUNTIME_TOKEN` to actions. Cache service requests
send it in the `Authorization: Bearer <token>` header. The token grants access
to specific repository scopes. Blob downloads and v2 uploads use the signed
URLs returned by the service. Treat those URLs as credentials.
Inline shell steps may need an action to expose the runner environment.
[GitHub runtime environment action](https://github.com/crazy-max/ghaction-github-runtime)

Both protocols use a cache key and a cache version. The `version` field is a
namespace for compatible cache contents, independent of the service version.
This client sends one fixed cache version for lookup and save. A save reserves
a new entry, uploads its contents, then finalizes it. Reserving the same key
and version again in the same scope fails because cache entries are immutable.
[GitHub Actions caching documentation](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching)

## v1 artifact cache service

All paths below are relative to `$ACTIONS_CACHE_URL/_apis/artifactcache/`.
The client sends `Accept: application/json;api-version=6.0-preview.1`.
[Toolkit v1 HTTP client](https://github.com/actions/toolkit/blob/main/packages/cache/src/internal/cacheHttpClient.ts)

### Restore

`GET cache` takes a comma-separated list of `keys` in lookup order and a
`version`. Keys may match by prefix. A hit returns the full `cacheKey`, its
`scope`, and an `archiveLocation` URL for downloading the bytes. An empty
response means a miss.

### Save

1. `POST caches` with a JSON object containing `key` and `version`. The
   response supplies the numeric `cacheId` for the remaining requests.
2. `PATCH caches/{cacheId}` for each chunk. Send the raw bytes as
   `application/octet-stream` with `Content-Range: bytes <start>-<end>/*`.
   Both offsets are inclusive.
3. `POST caches/{cacheId}` with `{"size": N}`, where `N` is the total number
   of uploaded bytes. This commits the entry.

## v2 results service

The client sends JSON by HTTP POST to methods under
`$ACTIONS_RESULTS_URL/twirp/github.actions.results.api.v1.CacheService/`.
The `v1` in that path is part of the Twirp service name used by cache v2.
The field names below are the JSON names used by this Go client.
[Toolkit cache client](https://github.com/actions/toolkit/blob/main/packages/cache/src/cache.ts)

### Restore

`GetCacheEntryDownloadURL` takes `key`, `restore_keys`, and `version`.
The Go client uses the first lookup key as `key` and sends the full ordered
list as `restore_keys` for prefix matching. On a hit, `matched_key` identifies
the entry and `signed_download_url` authorizes the blob download. The client
treats a successful HTTP response with `ok: false` as a miss.

### Save

1. Call `CreateCacheEntry` with `key` and `version`. A successful response
   contains `ok: true` and a `signed_upload_url`.
2. Upload the bytes to that URL using the Azure Blob Storage client.
3. Call `FinalizeCacheEntryUpload` with the reserved `key`, the same
   `version`, and the total byte count in `size_bytes`. Check `ok` to
   confirm the entry was committed.
