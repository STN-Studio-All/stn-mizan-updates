# Stn Mizan: updates

The Stn Mizan app for Android reads [`version.json`](version.json) to find out whether a newer version is ready.

| Field | Meaning |
| --- | --- |
| `latest_build_number` | Number of the newest version |
| `latest_version` | Version people see, such as `1.0.28` |
| `min_supported_build_number` | Older versions than this have to update |
| `force_update` | `true` when everyone has to update |
| `update_url` | Page to download from. While it is empty, the app shows nothing |
| `release_notes` | What is new, by language |

[Privacy policy](privacy-policy.md)
