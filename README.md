# OhAuthCat CLI

`ohauthcat` is the command-line tool for [OhAuthCat](https://ohauthcat.com), enterprise SSO (SAML 2.0 and OIDC) and SCIM directory sync as a service for B2B SaaS. Sign in, manage organizations, connections and directories, migrate from other providers, forward webhooks to your machine, test sign-ins and tail events, from your terminal or CI.

This repository holds releases only: signed binaries for macOS, Linux and Windows are attached to each [release](https://github.com/ohauthcat/cli/releases). The source is not published here.

## Install

macOS and Linux:

```sh
curl -fsSL https://ohauthcat.com/install.sh | sh
```

Homebrew (macOS and Linux):

```sh
brew install ohauthcat/tap/ohauthcat
```

Windows (PowerShell):

```powershell
irm https://ohauthcat.com/install.ps1 | iex
```

Node.js 20 or newer, without installing:

```sh
npx @ohauthcat/cli --help     # or: npm install -g @ohauthcat/cli
```

Or download the archive for your platform from the [latest release](https://github.com/ohauthcat/cli/releases/latest): `ohauthcat_<version>_<os>_<arch>.tar.gz` (Windows: `.zip`) for `darwin`, `linux` (`amd64`, `arm64`) and `windows` (`amd64`). The `ohauthcat` binary sits at the root of the archive. There is no Windows on Arm build: on Windows 11 on Arm, use the x64 `windows_amd64` zip. macOS binaries are signed with an Apple Developer ID and notarized.

Then sign in:

```sh
ohauthcat login        # or set OHAUTHCAT_API_KEY in CI
ohauthcat --help
```

## Verify a download

Every release has a `checksums.txt` (SHA-256) and its cosign signature `checksums.txt.sig`. With the OhAuthCat public key from https://ohauthcat.com/cli/cosign.pub:

```sh
cosign verify-blob --key cosign.pub --signature checksums.txt.sig --insecure-ignore-tlog=true checksums.txt
sha256sum --ignore-missing -c checksums.txt     # macOS: shasum -a 256 --ignore-missing -c checksums.txt
```

You need cosign 2.6 or later. Our key signs `checksums.txt` directly and nothing is uploaded to the public transparency log, so `--insecure-ignore-tlog=true` tells cosign not to look there; the signature itself is still checked. cosign prints a warning about the flag, then `Verified OK`.

## Documentation

https://docs.ohauthcat.com

## Licence

Proprietary. See [LICENSE](LICENSE). Each archive also carries `THIRD_PARTY_LICENSES` for the open-source components it includes.

## Support and security

- Support: support@ohauthcat.com
- Security issues: security@ohauthcat.com (policy: https://ohauthcat.com/security/disclosure, https://ohauthcat.com/.well-known/security.txt). Please do not open public issues for vulnerabilities.
