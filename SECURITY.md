# Verifying an IceScream build

The app is distributed from icescream.monster as an APK named `crimeboi-<version>.apk`, outside
any app store. This page exists so that someone installing it for the first time can tell our
build apart from a convincing copy.

## Why the download-page hash is not enough on its own

The SHA-256 published beside the download proves that the file you received is the file that
server sent. It does not prove the server is ours.

An attacker needs to compromise nothing we run: register a lookalike domain, copy the download
page, host a trojaned APK, publish *that* APK's hash, and buy a certificate for the lookalike
domain. Every check a careful visitor can make then passes - valid padlock, matching hash,
HTTPS download.

Android's own signature check does not close the gap either. It refuses a build signed with a
different key than the one already installed, which protects **upgrades**. On a **first install**
there is nothing to compare against: Android checks only that the APK is self-consistently
signed, and a trojan signed with the attacker's own key satisfies that completely.

The signing certificate is the one value an attacker cannot forge, because they do not hold the
private key.

## The signing certificate

Every official Crimeboi release is signed with this key:

```
SHA-256  45:D7:9C:9D:9D:9F:31:3E:5F:5A:33:64:9B:15:8A:67:EA:B5:01:97:C8:FF:A5:66:8C:92:76:77:0B:6F:97:8D
```

Lowercase, unseparated - the form `apksigner` prints:

```
45d79c9d9d9f313e5f5a33649b158a67eab50197c8ffa5668c9276770b6f978d
```

| | |
| --- | --- |
| Scheme | APK Signature Scheme v2 + v3 (no v1/JAR block; `minSdk` is 26) |
| Key | RSA 4096, `SHA384withRSA` |
| Subject | `O=crimeboi, CN=ken W` - self-signed, as release keys are |
| Valid | 2026-08-25 21:21 UTC → 2054-01-10 21:21 UTC |

This is the SHA-256 of the DER-encoded X.509 **certificate**, not of the APK. The two are
different numbers and are not interchangeable.

## Checking it yourself

Use the Android SDK's `apksigner`:

```sh
apksigner verify --print-certs crimeboi-1.0.2.apk
```

```
V3.0 Signer: certificate SHA-256 digest: 45d79c9d9d9f313e5f5a33649b158a67eab50197c8ffa5668c9276770b6f978d
```

Older build-tools label the same line `Signer #1 certificate SHA-256 digest:`. Either way, compare
that hex string to the value above.

The `unzip META-INF/*.RSA | openssl pkcs7` recipe that circulates for this does **not** work on
these builds and its absence is not a warning sign: `minSdk` is 26, so the APK is signed with
schemes v2 and v3 only and carries no v1/JAR block for that command to read. The signature lives
in the APK Signing Block, which `apksigner` reads and `unzip` cannot see.

**Cross-check the fingerprint against a second source before you trust it.** A copy of this value
on the download page alone is worth nothing - a cloned site would simply copy it too. It is only
useful when read from somewhere an attacker holding a lookalike domain does not control.

## Where this fingerprint is published

| Source | URL |
| --- | --- |
| This repository | https://github.com/lonwulf/icescream-releases |

A second source, on a different platform, is being added - deliberately not a second page under
this same account, since losing control of one account would otherwise take both with it. It will
be listed here when it exists, and the download site will link to both.

Until then, treat this repository as the single authority: the fingerprint published here is the
one to compare against, and a copy of it anywhere else is only as trustworthy as the place you
found it.

The download site is not a source. It is the page these exist to protect, and a convincing copy of
it would carry an equally convincing copy of this number.

Releases here are tagged and the tags are signed. `git verify-tag` on a clone tells you the tag
was made by the key GitHub shows on the account, which is one more thing an impersonator would
have to reproduce and cannot.

## Key rotation

The signing key is not expected to change; the certificate runs to 2054 for exactly that reason.

If it ever does change, it invalidates every published copy of the fingerprint at once, and every
installed user - Android will refuse the update, and each of them has to uninstall and install
fresh. So a rotation is a coordinated event, not a release step:

1. The new fingerprint is published everywhere the old one appears, and the old one is kept and
   marked retired with a date - never deleted, or anyone re-verifying an older APK is left unable
   to confirm a build that was genuine.
2. Every existing release stays on the old key. Nothing is re-signed and no published APK's bytes
   are ever replaced.
3. Users are told, through the app, before the first build on the new key ships - an unexplained
   "install failed" from a signature mismatch is indistinguishable from an attack, and trains
   people to sideload past exactly the warning that protects them.

## Reporting a problem

If you find an APK presented as Crimeboi whose signer certificate is not the fingerprint above,
that is a malicious build and not ours. Please report it rather than installing it.
