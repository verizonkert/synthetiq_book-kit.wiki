# Repository JSON Format

## `index.json`

```json
{
  "schemaVersion": 1,
  "generatedAt": "2026-12-16T09:30:59Z",
  "modules": [
    {
      "id": "weebcentral-v2",
      "familyID": "weebcentral-v2",
      "name": "WeebCentral",
      "version": "4.1.7",
      "language": "en",
      "contentType": "pageImages",
      "contentRating": "suggestive",
      "releaseTrack": "stable",
      "status": "active",
      "manifest": {
        "path": "modules/weebcentral/manifest.json",
        "sha256": "..."
      },
      "icon": {
        "path": "modules/weebcentral/icon.png",
        "sha256": "..."
      }
    }
  ]
}
```

## `manifest.json`

```json
{
  "contractVersion": 1,
  "id": "weebcentral-v2",
  "name": "WeebCentral",
  "version": "4.1.7",
  "language": "en",
  "contentType": "pageImages",
  "baseURL": "https://weebcentral.com",
  "capabilities": ["popular", "latest", "search", "details", "chapters", "images", "discovery"],
  "allowedHosts": ["weebcentral.com", "*.weebcentral.com"],
  "entry": {
    "path": "modules/weebcentral/index.js",
    "sha256": "..."
  },
  "limits": {
    "maxConcurrentRequests": 2,
    "maxResponseBytes": 16777216,
    "maxScriptBytes": 524288,
    "timeoutMilliseconds": 30000
  }
}
```
