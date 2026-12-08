# Slamzoom Android

## Release signing

Copy `keystore.properties.example` to `keystore.properties` at the repository
root and fill in all four entries locally. Use an absolute path for
`storeFile`, and keep the keystore outside the repository. Do not commit the
configuration file or signing material. Debug builds do not need this file.
Release builds require the configured release key; they do not substitute the
debug key.

Older Git revisions contain release-signing passwords. Removing them from the
current checkout does not revoke them. Do not reuse those passwords. Before
shipping another build, establish which certificate signs the published app.
If the old keystore may also have been exposed, follow the distribution
channel's key replacement process: for Play App Signing, distinguish an upload
key reset from an app signing key upgrade. Replacing a distributed app's
signing key without a compatible update path can break upgrades.
