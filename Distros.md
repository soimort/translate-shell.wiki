# Distribution-maintained packages

[![Packaging status](https://repology.org/badge/tiny-repos/translate-shell.svg)](https://repology.org/project/translate-shell/versions)   [![latest packaged version(s)](https://repology.org/badge/latest-versions/translate-shell.svg)](https://repology.org/project/translate-shell/versions)

* [GNU/Linux](#gnulinux)
  * [Alpine](#alpine-linux)
  * [ALT Linux](#alt-linux)
  * [Arch](#arch-linux)
  * [Debian / Ubuntu](#debian--ubuntu)
  * [Fedora](#fedora-linux)
  * [Gentoo](#gentoo)
  * [GNU Guix](#gnu-guix)
  * [Mageia](#mageia)
  * [Nix](#nixos--nixpkgs)
  * [openSUSE](#opensuse-152-and-tumbleweed)
  * [Solus](#solus)
  * [Source Mage](#source-mage-gnulinux)
  * [Void Linux](#void-linux)

* [Unix-like](#unix-like)
  * [DragonFlyBSD](#dragonflybsd)
  * [FreeBSD](#freebsd)
  * [pkgsrc](#pkgsrc)
* [MacOS](#macos)
  * [Homebrew](#homebrew)
  * [MacPorts](#macports)

Please feel free to add to this list :smile:

## GNU/Linux

### Alpine Linux

[![Alpine Linux 3.12 package](https://repology.org/badge/version-for-repo/alpine_3_12/translate-shell.svg)](https://pkgs.alpinelinux.org/packages?name=translate-shell&branch=v3.12)   [![Alpine Linux Edge package](https://repology.org/badge/version-for-repo/alpine_edge/translate-shell.svg)](https://pkgs.alpinelinux.org/packages?name=translate-shell&branch=edge)

Available in the Community repository since version 3.11:

```console
apk add translate-shell
```

### ALT Linux

[![ALT Sisyphus package](https://repology.org/badge/version-for-repo/altsisyphus/translate-shell.svg)](https://packages.altlinux.org/en/sisyphus/srpms/translate-shell)

Available in Sisyphus and stable repositories since p9:

```console
apt-get install translate-shell
```

### Arch Linux

[![Arch package](https://repology.org/badge/version-for-repo/arch/translate-shell.svg)](https://archlinux.org/packages/community/any/translate-shell/)

Available in official repositories:

```console
sudo pacman -S translate-shell
```

### Debian / Ubuntu

[![Debian Stable Backports package](https://repology.org/badge/version-for-repo/debian_stable_backports/translate-shell.svg)](https://packages.debian.org/buster-backports/translate-shell)   [![Ubuntu 20.10 package](https://repology.org/badge/version-for-repo/ubuntu_20_10/translate-shell.svg)](https://packages.ubuntu.com/groovy/translate-shell)

Available in Debian (in Jessie and later) and in Ubuntu (in 15.10 "Wily Werewolf" and later):

```console
sudo apt install translate-shell
```

### Fedora Linux

[![Fedora 33 package](https://repology.org/badge/version-for-repo/fedora_33/translate-shell.svg)](https://src.fedoraproject.org/rpms/translate-shell)

```console
dnf install translate-shell
```

### Gentoo

[![Gentoo package](https://repology.org/badge/version-for-repo/gentoo/translate-shell.svg)](https://packages.gentoo.org/packages/app-i18n/translate-shell)

Available in official repositories:

```console
emerge --ask app-i18n/translate-shell
```

### GNU Guix

[![GNU Guix package](https://repology.org/badge/version-for-repo/gnuguix/translate-shell.svg)](https://guix.gnu.org/en/packages/translate-shell-0.9.6.12/)

Available in official repositories:

```console
guix package -i translate-shell
```

### Mageia

[![Mageia 7 package](https://repology.org/badge/version-for-repo/mageia_7/translate-shell.svg)](https://madb.mageia.org/package/show/name/translate-shell/application/0/arch/x86_64)

Available in official repositories:

```console
urpmi translate-shell
```

### NixOS / Nixpkgs

[![nixpkgs stable package](https://repology.org/badge/version-for-repo/nix_stable/translate-shell.svg)](https://search.nixos.org/packages?channel=20.09&from=0&size=30&sort=relevance&query=translate-shell)   [![nixpkgs unstable package](https://repology.org/badge/version-for-repo/nix_unstable/translate-shell.svg)](https://search.nixos.org/packages?channel=unstable&from=0&size=30&sort=relevance&query=translate-shell)

In the official channels:

```console
nix-env -iA nixos.translate-shell
```

If using Nix as a package manager on top of another distro:

```console
nix-env -iA nixpkgs.translate-shell
```

### OpenSUSE (15.2 and Tumbleweed)

[![openSUSE Leap 15.2 package](https://repology.org/badge/version-for-repo/opensuse_leap_15_2/translate-shell.svg)](https://build.opensuse.org/package/show/openSUSE%3ALeap%3A15.2/translate-shell)   [![openSUSE Tumbleweed package](https://repology.org/badge/version-for-repo/opensuse_tumbleweed/translate-shell.svg)](https://build.opensuse.org/package/show/openSUSE%3AFactory/translate-shell)

```console
zypper in translate-shell
```

### Solus

[![Solus package](https://repology.org/badge/version-for-repo/solus/translate-shell.svg)](https://repology.org/project/translate-shell/versions)

```console
sudo eopkg install translate-shell
```

### Source Mage GNU/Linux

Available in `test` grimoire:

```console
cast translate-shell
```

### Void Linux

[![Void Linux package](https://repology.org/badge/version-for-repo/void_x86_64/translate-shell.svg)](https://repology.org/project/translate-shell/versions)

```console
xbps-install -S translate-shell
```

## Unix-like

### DragonFlyBSD

[![DPorts package](https://repology.org/badge/version-for-repo/dports/google-translate-cli.svg)](https://github.com/DragonFlyBSD/DPorts/tree/master/textproc/google-translate-cli)

Available in DPorts collection:

```console
pkg install google-translate-cli
```

### FreeBSD

[![FreeBSD port](https://repology.org/badge/version-for-repo/freebsd/google-translate-cli.svg)](https://www.freshports.org/textproc/google-translate-cli)

Available in FreeBSD Ports collection and as package:

```console
cd /usr/ports/textproc/translate-shell
make && make install
```

Also available as a binary package:

```console
pkg install translate-shell
```

### pkgsrc

[![pkgsrc current package](https://repology.org/badge/version-for-repo/pkgsrc_current/translate-shell.svg)](http://cdn.netbsd.org/pub/pkgsrc/current/pkgsrc/textproc/translate-shell/README.html)

Available in pkgsrc:

```console
cd /usr/pkgsrc/textproc/translate-shell
make install
```

## macOS

### Homebrew

[![Homebrew package](https://repology.org/badge/version-for-repo/homebrew/translate-shell.svg)](https://formulae.brew.sh/formula/translate-shell#default)

Available as a Homebrew formula:

```console
brew install translate-shell
```

### MacPorts

[![MacPorts package](https://repology.org/badge/version-for-repo/macports/translate-shell.svg)](https://ports.macports.org/port/translate-shell/summary)

Available in MacPorts Ports collection:

```console
sudo port install translate-shell
```
