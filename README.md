# Homebrew tap for n1scan

[n1scan](https://github.com/alex00010/n1scan) finds N+1 and slow queries by watching your app's PostgreSQL traffic.

```sh
brew install alex00010/tap/n1scan
```

macOS and Linux, Intel and ARM. The formula installs the official release binaries and checks their SHA-256 from the release's `checksums.txt`.

The `update` workflow regenerates the formula from the latest n1scan release every hour, installs it on macOS and Linux, and commits it when it changed. If a new release has not arrived yet, run the workflow by hand (Actions → update → Run workflow).
