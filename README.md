# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets.

| Preset | Reference | Behaviour |
|---|---|---|
| `default.json` | `github>xenofex7/renovate-config` | patch and minor updates grouped into one pull request per week, majors wait for approval on the Dependency Dashboard, no automerge |
| `automerge.json` | `github>xenofex7/renovate-config:automerge` | same as `default`, plus automerge for the routine group; only for repositories whose CI runs on pull requests |

Usage in a repository, `renovate.json` in the root:

```json
{ "extends": ["github>xenofex7/renovate-config"] }
```
