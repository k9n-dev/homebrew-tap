# k9n-dev Homebrew Tap

Homebrew casks for apps by [k9n-dev](https://github.com/k9n-dev).

```bash
brew install --cask k9n-dev/tap/nailcue
```

| Cask | App |
|---|---|
| `nailcue` | [NailCue](https://nailcue.k9n.dev): gentle habit-awareness reminders using local camera detection |

Casks are updated automatically by the release workflow of each app. Please report app issues in the app's own repository.

NailCue is not signed with an Apple Developer ID. Its cask removes the quarantine attribute after installation so the app opens without a Gatekeeper prompt. That means macOS skips its Gatekeeper check for NailCue: you trust this tap and the GitHub release. Details: https://github.com/k9n-dev/nail-cue#install
