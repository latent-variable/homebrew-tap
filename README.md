# latent-variable/homebrew-tap

<a href="https://github.com/latent-variable/Yap"><img src="https://raw.githubusercontent.com/latent-variable/Yap/main/docs/yap-hero.svg" width="100%" alt="Yap: a person talks to a robot, and the robot talks back"></a>

Homebrew tap for [Yap](https://github.com/latent-variable/Yap). Talk and your Mac types it. Highlight text and your Mac reads it aloud. Free, open source, and it all runs on your Mac.

```bash
brew install --cask latent-variable/tap/yap
```

Needs macOS 14 or later on Apple Silicon.

## Update

```bash
brew update && brew upgrade --cask yap
```

If Homebrew refuses because the tap is untrusted, allow Yap once and upgrade again:

```bash
brew trust --cask latent-variable/tap/yap
```

## Coming from Murmur?

Yap replaces it, and Murmur no longer gets updates.

```bash
brew uninstall --cask murmur
brew install --cask latent-variable/tap/yap
```
