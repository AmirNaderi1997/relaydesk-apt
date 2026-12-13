# Relaydesk Hub · Public APT repository

Install [Relaydesk Hub](https://github.com/AmirNaderi1997/proxyHUB) on **Debian 12+ or Ubuntu 24.04+ (amd64)**. This repository is maintained by the project. You only need to add it once. Run the following in a terminal as a regular user with sudo access.

```sh
sudo apt-get update && sudo apt-get install -y ca-certificates wget
(
  set -e
  work=$(mktemp -d)
  trap 'rm -rf "$work"' EXIT
  wget -O "$work/relaydesk.gpg" https://amirnaderi1997.github.io/relaydesk-apt/relaydesk.gpg
  echo "5811a640bbd36803bb3c93c2bca7771d4a3ccdda662cf5a85f2addcac283ffaa  $work/relaydesk.gpg" | sha256sum -c -
  sudo install -d -m 0755 /etc/apt/keyrings
  sudo install -m 0644 "$work/relaydesk.gpg" /etc/apt/keyrings/relaydesk.gpg
  echo 'deb [arch=amd64 signed-by=/etc/apt/keyrings/relaydesk.gpg] https://amirnaderi1997.github.io/relaydesk-apt/ stable main' | sudo tee /etc/apt/sources.list.d/relaydesk.list
  sudo apt-get update
  sudo apt-get install relaydesk
)
```

Launch with `relaydesk` as a regular user. Visit http://127.0.0.1:8787 on that computer. For private access from another machine see section 14 in the [web guide](https://proxy.nsip.cam/). This is the 2.0 desktop release with local accounts.

The signing key fingerprint is `61983085A5208D572502C62566AA2FC2B7C0B6CB`. The install commands verify the public key and scope trust to this repository. Do not ignore signature errors.

## Update

```sh
sudo apt update && sudo apt install --only-upgrade relaydesk
```

## Remove the package and repository

```sh
sudo apt remove relaydesk
sudo rm -f /etc/apt/sources.list.d/relaydesk.list /etc/apt/keyrings/relaydesk.gpg
sudo apt update
```

This leaves your personal workspace intact.

## نصب روی دبیان و اوبونتو

برای نصب روی معماری amd64، دستورهای بخش اول را در ترمینال اجرا کنید. پس از نصب، با حساب معمولی دستور relaydesk را اجرا کنید. برای استفاده روی سرور، بخش ۱۴ راهنمای سایت را بخوانید.
