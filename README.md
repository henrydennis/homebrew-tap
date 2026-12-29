# henrydennis/tap

Homebrew casks for [Petal](https://github.com/henrydennis/petal), a fast, exact disk-space explorer for macOS.

```sh
brew install --cask henrydennis/tap/petal
```

The current version of Petal requires an Apple silicon Mac running macOS 15 or later. For macOS 13 or 14, download [Petal 0.5.1](https://github.com/henrydennis/petal/releases/tag/v0.5.1).

Petal isn't notarized by Apple yet, so macOS blocks it the first time it opens. Open it once and click **Done**. Then go to **System Settings › Privacy & Security** and click **Open Anyway** next to the message about Petal.

Update with `brew upgrade --cask petal`. To remove Petal and its settings, run `brew uninstall --zap --cask petal`.

## Releasing a new version

Once the release and its DMG are on GitHub, update the cask's `version` and `sha256`:

```sh
brew bump-cask-pr --version <version> henrydennis/tap/petal
```

Or edit `Casks/petal.rb` by hand. The checksum is in the release notes, or from `shasum -a 256 Petal-<version>.dmg`.
