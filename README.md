# Zeref releases

[Latest release](https://github.com/getcortexlabs/zeref-releases/releases/latest) · [English guide](https://zeref.getcortexlabs.com/guide/) · [Guia em português](https://zeref.getcortexlabs.com/pt-BR/guide/)

Zeref runs containers and routes HTTP and HTTPS traffic on Linux. Each package includes `zeref-agent`, `zeref-proxy` and their systemd units. Choose the **.tar.gz** asset matching your server. GitHub’s automatic source archives contain only the release documentation.

**Usa o Orbit?** Em um servidor novo, [escolha o Zeref no instalador](https://orbit.getcortexlabs.com/pt-BR/guide/install#native-install). O Orbit baixa o pacote correto. Para instalar o Zeref separadamente, confira a arquitetura com `uname -m` e valide o arquivo antes de extrair.

## Linux 1.1.0

| Processor | `uname -m` | Download |
|---|---|---|
| Intel / AMD 64-bit | `x86_64` | [Linux AMD64](https://github.com/getcortexlabs/zeref-releases/releases/download/v1.1.0/zeref-1.1.0-x86_64-unknown-linux-gnu.tar.gz) |
| ARM 64-bit | `aarch64` | [Linux ARM64](https://github.com/getcortexlabs/zeref-releases/releases/download/v1.1.0/zeref-1.1.0-aarch64-unknown-linux-gnu.tar.gz) |

[Release notes](https://github.com/getcortexlabs/zeref-releases/releases/tag/v1.1.0) · [SHA-256 checksums](https://github.com/getcortexlabs/zeref-releases/releases/download/v1.1.0/zeref-1.1.0.sha256)

## Download and verify

Run in an empty directory on Linux with glibc 2.35 or later. This checks the selected archive and prints both versions. It leaves running services unchanged.

```sh
(
  set -eu
  version=1.1.0
  base="https://github.com/getcortexlabs/zeref-releases/releases/download/v$version"
  package="zeref-$version-$(uname -m)-unknown-linux-gnu"
  curl -fsSLO "$base/$package.tar.gz"
  curl -fsSLO "$base/zeref-$version.sha256"
  awk -v file="$package.tar.gz" '$2 == file' "zeref-$version.sha256" | sha256sum -c -
  tar -xzf "$package.tar.gz"
  cd "$package"
  ./zeref-agent --version
  ./zeref-proxy --version
)
```

For a standalone setup, see [installation and upgrades](https://zeref.getcortexlabs.com/guide/install). For a new Orbit server, [choose Zeref during installation](https://orbit.getcortexlabs.com/guide/install#native-install). Upgrading Orbit preserves your existing engine and Zeref binaries.
