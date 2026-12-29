# Samaksh's Local Manifest

Personal AOSP manifest for Samaksh

## Device

- Device: Nothing Phone (3a) Lite
- Codename: Galaxian

## Usage
```
mkdir -p .repo/local_manifests

curl -L https://raw.githubusercontent.com/zer0static/local_manifest/main/Galaxian.xml \
-o .repo/local_manifests/Galaxian.xml

repo sync -c --no-tags --no-clone-bundle
```
