# IceScream — release verification

This repository exists for one purpose: to publish the fingerprint of the key the app's releases
are signed with, somewhere that is not the download site.

**On the two names.** The app is distributed from **icescream.monster**, and the file you download
is named **`crimeboi-<version>.apk`**. Both are ours — Crimeboi is the app's internal name, and it
is what appears in the package name and in the signing certificate below. A name you did not
expect is a perfectly good reason to stop and check, so: that one is expected. Anything else is
not.

The app is distributed as an APK, outside any app store, which is why the rest of this page exists.

## The signing certificate

Every official Crimeboi release is signed with this key, and only this key:

```
45d79c9d9d9f313e5f5a33649b158a67eab50197c8ffa5668c9276770b6f978d
```

Or, separated — the same value, as `keytool` prints it:

```
45:D7:9C:9D:9D:9F:31:3E:5F:5A:33:64:9B:15:8A:67:EA:B5:01:97:C8:FF:A5:66:8C:92:76:77:0B:6F:97:8D
```

This is the SHA-256 of the DER-encoded X.509 **signing certificate** — not the SHA-256 of an APK.
The two are different numbers and are not interchangeable.

## Check a download against it

```sh
apksigner verify --print-certs crimeboi-1.0.2.apk
```

```
V3.0 Signer: certificate SHA-256 digest: 45d79c9d9d9f313e5f5a33649b158a67eab50197c8ffa5668c9276770b6f978d
```

Older Android build-tools label that line `Signer #1 certificate SHA-256 digest:`. Either way,
the hex string is what you compare.

**If it does not match, the file is not ours — do not install it.**

## Why this is on GitHub and not only on the download page

A hash published beside a download proves the file you got is the file that server sent. It does
not prove the server is ours.

Anyone can register a lookalike domain, copy the download page, host a modified APK, publish that
APK's hash, and buy a valid certificate for their own domain. The padlock is real, the hash
matches, the download is over HTTPS. A careful visitor checking all three finds nothing wrong.

Android does not close the gap either. It refuses a build signed with a different key than the one
already installed — which protects **updates**. On a **first install** there is nothing to compare
against, so it checks only that the APK is internally consistently signed, and a modified build
signed with someone else's key passes. First installs are exactly what a download page serves.

The signing certificate is the one value that cannot be forged, because it requires the private
key. It is only useful, though, if you read it from somewhere the impersonator does not control —
which is the entire reason this page is here and not just on the download site.

Cross-check it against a second source before trusting it. See [SECURITY.md](SECURITY.md) for the
full detail, the other published locations, and the key rotation policy.
