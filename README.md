# AetherOS OTA

Updates for AetherOS.

Structure:

- `builds/<device>.json` - update metadata for each device.
- `builds/vanilla/<device>.json` - updates without GMS (vanilla builds).

## JSON format

```json
{
  "response": [
    {
      "datetime": 1700000000,
      "filename": "aether-23.2-20260808-RELEASE-<device>.zip",
      "id": "<sha256 of zip>",
      "romtype": "RELEASE",
      "size": 0,
      "url": "https://example.com/aether-23.2-20260808-RELEASE-<device>.zip",
      "version": "23.2"
    }
  ]
}
```

- `id` must be the sha256 of the update file (without `sha256:` prefix).
- `url` must start with `https://`.
- `romtype` is compared with `ro.aether.releasetype`.
- `version` is compared with `ro.aether.build.version`.

OTA zips themselves can be hosted anywhere (GitHub Releases, your own server).
