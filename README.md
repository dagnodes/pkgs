# DagNodes RPM Package Repository

Signed DNF/YUM repository for [DagNodes](https://github.com/dagnodes/) projects, served from **https://pkgs.dagnodes.org/**.

## Install

```bash
# 1. Import the org signing key — verify its fingerprint out of band first (see below)
sudo rpm --import \
  https://pkgs.dagnodes.org/RPM-GPG-KEY-dagnodes-org

# 2. Install the repository definition (package `dagnodes-org-release`)
sudo dnf install \
  https://pkgs.dagnodes.org/dagnodes-org-release-latest.noarch.rpm          # EL 9, EL 10
sudo dnf install \
  https://pkgs.dagnodes.org/fedora/dagnodes-org-release-latest.noarch.rpm   # Fedora
```

`dagnodes-org-release` is signed by the org key, so `dnf` verifies its signature before installing it —
importing the key first (step 1) is what satisfies that check, since the package that would
otherwise install the key has not run yet. The package then drops `dagnodes-org.repo` and the signing
key `RPM-GPG-KEY-dagnodes-org` for every later `dnf install`, and carries subkey rotations forward as
an ordinary `dnf upgrade`. It is built per family — the `.repo` it ships names the family's tree
(`el/` or `fedora/`) — so step 2 is one of the two lines, for the family of the host.

Both commands fetch over HTTPS — **verify the public key fingerprint** out of band (DNS) before
importing, so the served copy never vouches for itself:

```bash
# Confirm RPM-GPG-KEY-dagnodes-org public key fingerprint over DNS
# "v=dagnodes-gpg1; fpr=DA96EBDF01A6A635B1B4C28E4979D56134061DC2"
dig +short TXT _dagnodes-gpg.dagnodes.org
```

|                  | RPM-GPG-KEY-dagnodes-org                             |
|:-----------------|:-----------------------------------------------------|
| **Short ID:**    | `rsa4096/34061DC2`                                   |
| **Long ID:**     | `rsa4096/4979D56134061DC2`                           |
| **Fingerprint:** | `DA96 EBDF 01A6 A635 B1B4  C28E 4979 D561 3406 1DC2` |
| **UID:**         | `DagNodes Package Signing <tools@dagnodes.org>`      |
| **Expires:**     | `2036-11-30` (10y)                                   |
| **Issued:**      | `2026-12-03`                                         |

`dagnodes-org-release` repo source and payload: [`dagnodes/pkgs-dagnodes-org-release`](https://github.com/dagnodes/pkgs-dagnodes-org-release).

### Manual install

```bash
# Download the served `.repo` (dagnodes-org-fedora.repo on Fedora)
sudo curl -fsSL -o /etc/yum.repos.d/dagnodes-org.repo \
  https://pkgs.dagnodes.org/dagnodes-org.repo
# Verify the served key fingerprint before importing
curl -fsSL https://pkgs.dagnodes.org/RPM-GPG-KEY-dagnodes-org | gpg --show-keys
# dnf imports it on first use (gpgkey= above); to import it into rpm yourself:
sudo rpm --import \
  https://pkgs.dagnodes.org/RPM-GPG-KEY-dagnodes-org
# Confirm it landed in the rpm keyring:
rpm -q gpg-pubkey --qf '%{version}-%{release} %{summary}\n' | grep -i dagnodes
# -> 34061dc2-6b10c1ad DagNodes Package Signing <tools@dagnodes.org> public key
#    (key id 34061dc2 == the published 34061DC2; stable across subkey rotation)
```

```ini
# /etc/yum.repos.d/dagnodes-org.repo
[dagnodes-org]
name=DagNodes Package Repository for EL (RPMs)
baseurl=https://pkgs.dagnodes.org/el/$releasever/$basearch/
gpgkey=https://pkgs.dagnodes.org/RPM-GPG-KEY-dagnodes-org
gpgcheck=1
repo_gpgcheck=1
metadata_expire=6h
priority=10
enabled=1
```

**Important**: Manually created `dagnodes-org.repo` imports the public key once over HTTPS on first use
(`dnf` prompts with its fingerprint), and will not pick up a rotated signing subkey automatically.
Prefer the recommended installation with dnf package `dagnodes-org-release`, which installs `dagnodes-org.repo` and the public key in one step.

The repository serves every Enterprise Linux major, Fedora 44, and both arches: `$releasever` selects `el/9` or `el/10`,
`$basearch` the arch tree. The served `dagnodes-org-fedora.repo` is the same file with `fedora/$releasever/$basearch/` as its
`baseurl`, which `$releasever` resolves to `fedora/44` on a Fedora 44 host.
`gpgcheck=1` verifies each package signature, `repo_gpgcheck=1` verifies the repository metadata;
both against the org key [RPM-GPG-KEY-dagnodes-org](https://pkgs.dagnodes.org/RPM-GPG-KEY-dagnodes-org).
`priority=10` gives DagNodes packages precedence over the base repositories (in dnf the lower priority number wins; the default is 99).

## Signing key

Every package and the repository metadata are signed with the DagNodes **signing subkey**;
the served `RPM-GPG-KEY-dagnodes-org` **public key** carries it together with the certify-only primary key that is
the org's signing identity and lives offline — GitHub CI holds only the subkey.

Verify the primary fingerprint before your first import — don't let the copy the repo serves vouch
for itself. `pkgs.dagnodes.org` is a DNS-only record in a Cloudflare zone, pointing at GitHub Pages,
which terminates TLS. Whoever controls that zone could repoint the name at a host serving another
`RPM-GPG-KEY-dagnodes-org` and rewrite the `_dagnodes-gpg` TXT record, which lives in the same zone.
This README rendered on GitHub is an independent trust root outside that zone, so the fingerprint
table and key block here are a third channel a zone-level compromise cannot reach. Cross-check the
fingerprint across at least two independent channels before importing:

- **served key** — `curl -fsSL https://pkgs.dagnodes.org/RPM-GPG-KEY-dagnodes-org | gpg --show-keys`
- **DNS TXT** — `dig +short TXT _dagnodes-gpg.dagnodes.org`
- **this README on GitHub** — [`dagnodes/pkgs`](https://github.com/dagnodes/pkgs/blob/main/README.md#signing-key) (the table above and key block below)

<!-- publish.yml derives the same identity block from the subkey at publish time
     and heads the served RPM-GPG-KEY-dagnodes-org with it; these values must match.
     The primary fingerprint is stable across subkey rotation and expiry extension. -->

The served public key is exported from the signing secret by CI and prefixed with the identity block
below, in the exact format `publish.yml` emits during publish.

### Public key contents
```text
DagNodes RPM GPG Public Key

This public key is used to verify RPM packages and repository
metadata signed by DagNodes. Packages and the repomd.xml index
are signed with the signing subkey this key carries; the
primary key is certify-only.

Import this key to enable gpgcheck and repo_gpgcheck for the
DagNodes repositories.

Key valid for 10 years. Questions: tools@dagnodes.org

pub   4096R/34061DC2 2026-12-03
      Key fingerprint = DA96 EBDF 01A6 A635 B1B4  C28E 4979 D561 3406 1DC2
uid                  DagNodes Package Signing <tools@dagnodes.org>

-----BEGIN PGP PUBLIC KEY BLOCK-----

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
WmplXxs8Py+S
=/Hxa
-----END PGP PUBLIC KEY BLOCK-----
```

**Rotation.** The primary key is long-lived — one identity across the EL-major lifecycle, as
Rocky and Alma do — its validity is extended in place, keeping the same fingerprint. A
leaked CI secret burns only the subkey: the offline primary revokes it and certifies a
replacement, the republished `RPM-GPG-KEY-dagnodes-org` keeps the fingerprint above, affected
releases are re-cut so every served package is signed by the live subkey (the publish
pipeline's verify step drops any that aren't). A brand-new identity is published only if the
primary itself is compromised: the new key and fingerprint are announced here.

## Served repository layout

```
https://pkgs.dagnodes.org/
├── RPM-GPG-KEY-dagnodes-org              # org public signing key (packages + metadata)
├── dagnodes-org-release-latest.noarch.rpm # EL bootstrap package (stable alias to the newest build)
├── dagnodes-org.repo                      # manual .repo drop-in, EL
├── dagnodes-org-fedora.repo               # manual .repo drop-in, Fedora
├── el/
│   ├── dagnodes-org-release-latest.noarch.rpm   # the same alias, under its family
│   ├── 9/{x86_64,aarch64}/repodata/…
│   └── 10/{x86_64,aarch64}/repodata/…
└── fedora/
    ├── dagnodes-org-release-latest.noarch.rpm   # Fedora bootstrap package
    └── 44/{x86_64,aarch64}/repodata/…
```

A package lands in the tree its dist tag names (`.el9`, `.el10`, `.fc44`), and the set of served
trees is the `SERVED_TREES` list in `publish.yml`: a release built for a tree that is not listed is
dropped with a warning, so a new distribution is an edit there. Packages are `noarch`; each is
published into every supported `$basearch` tree so a client's `$basearch` baseurl resolves. This is
the *served* tree — `main` holds only the workflow, this README, and `projects.txt`; no RPMs live
in git.

## How it is published

This repository is the single publisher. Projects build and **sign** their own RPMs in their
own release workflow, publish them as GitHub Releases, then notify this repo
via `repository_dispatch` (event `publish-rpm`). `.github/workflows/publish.yml` rebuilds the whole
repository **statelessly** from the releases listed in `projects.txt` (the source of truth):
it downloads each retained release's signed RPMs, re-verifies them against the org key, regenerates
metadata with `createrepo_c`, detached-signs `repomd.xml`, and deploys via GitHub Pages. A
`rpm-repository` concurrency group serializes concurrent releases. Manual rebuild/backfill:
**Actions → Publish RPM repository → Run workflow**.

History is bounded by a version floor so the repo does not carry retired lines: for each package
it serves the latest patch of every `MAJOR.MINOR` series at or above the project's floor, the
optional second field of its `projects.txt` line (`tools-agent-tools-restricted` carries `0.31.0`,
its first release signed with the DagNodes key; a project without one serves every series).
A tag is `vX.Y.Z` or, for a repository releasing several packages, `<set>/vX.Y.Z`
(`core/v0.1.0`), each set a series of its own.
Superseded patches and versions below the floor are not served — their GitHub Releases remain, so
lowering the floor or a manual rebuild restores the ones the DagNodes key signed. Nothing is ever
deleted from a project's releases; this repo only chooses what to serve.

## Licensing

Two separate things, easily confused:

**The packages served here** keep their own licenses. This repository's infrastructure and
metadata do not define package licensing — each RPM retains its upstream license, see
`rpm -qi <package>`. Most of what is served is `AGPL-3.0-only`; nothing below changes that.

**This repository itself** — the publish workflow, its scripts and tests, the docs — is
`MIT` (see `LICENSE`). It holds only packaging and distribution machinery, and the workflow
is the one piece worth reusing, so it is licensed to permit that. Every source file carries an
`SPDX-License-Identifier` header; `REUSE.toml` single-sources the copyright holder and covers
the paths where a header would be noise.
