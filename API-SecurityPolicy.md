# SecurityPolicy & BookKitException

## `SecurityPolicy` (`dev.synthetiq.bookkit.policy`)

| Method | Description |
| --- | --- |
| `isAllowedHost(host, allowedHosts): Boolean` | Matches exact hostnames and `*.domain` wildcards (case-insensitive). |
| `isSameBaseDomain(hostA, hostB): Boolean` | Compares last two DNS labels for same-domain mirror redirects. |
| `assertAllowedUrl(rawUrl, allowedHosts, enforceHostAllowlist): URI` | Enforces `http`/`https` scheme and host allowlist. |
| `sha256Hex(bytes)` / `sha256Hex(text)` | Computes lowercase hex SHA-256 digest. |
| `verifySha256(bytes, expectedSha256, label)` | Throws `BookKitException(ErrorCode.HASH_MISMATCH)` on mismatch. |
| `validateCatalogIndex(index)` / `validateManifest(manifest)` | Validates required fields and `contractVersion == 1`. |

## `BookKitException` & `ErrorCode` (`dev.synthetiq.bookkit`)

```kotlin
enum class ErrorCode {
    INVALID_INDEX,
    INVALID_MANIFEST,
    HASH_MISMATCH,
    HOST_NOT_ALLOWED,
    CAPABILITY_REQUIRED,
    UNSUPPORTED_HANDLER,
    PAGE_BRIDGE_REQUIRED,
    SCRIPT_TOO_LARGE,
    RESPONSE_TOO_LARGE,
    TIMEOUT,
    NETWORK_ERROR,
    MODULE_ERROR,
    BAD_RESULT,
    NOT_FOUND,
    CANCELLED,
}
```
