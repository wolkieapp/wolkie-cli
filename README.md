# Wolkie CLI

Official release mirror and public issue tracker for the [Wolkie](https://wolkie.app) CLI.

Wolkie is a European sovereign PaaS for coding agents and small teams. This repository distributes prebuilt CLI release binaries, `SHA256SUMS` manifests, and release notes alongside `https://wolkie.app/releases/`.

## Install

### Shell installer

```bash
curl -fsSL https://wolkie.app/install.sh | sh
```

### Homebrew

```bash
brew install wolkieapp/tap/wolkie
```

### npm

Run directly with `npx` or install globally (uses platform `optionalDependencies` with zero `postinstall` scripts):

```bash
npx @wolkie/cli --help
npm install -g @wolkie/cli
```

### mise

```bash
mise use github:wolkieapp/wolkie-cli
```

## Verify Release Checksums

Download `SHA256SUMS` alongside your platform tarball from [Releases](https://github.com/wolkieapp/wolkie-cli/releases) or `https://wolkie.app/releases/<version>/`, then verify:

```bash
sha256sum -c --ignore-missing SHA256SUMS
```

On macOS:

```bash
shasum -a 256 -c --ignore-missing SHA256SUMS
```

## Quickstart

```bash
wolkie login
wolkie deploy
wolkie --help
```

## Documentation and Support

- CLI documentation: [https://wolkie.app/docs/cli](https://wolkie.app/docs/cli)
- Bug reports and feature requests: [https://github.com/wolkieapp/wolkie-cli/issues](https://github.com/wolkieapp/wolkie-cli/issues)
- Security disclosures: [https://wolkie.app/security](https://wolkie.app/security)
