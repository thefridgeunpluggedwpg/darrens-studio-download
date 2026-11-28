# Darren's Studio — download

Versioned, encrypted releases of **Darren's Studio**, a private toolkit built for Darren Kozak by Kyler.

The kit itself is encrypted. The password is not stored in this repository, in this README, or in the release notes. Use the password you were given.

## For a bot (or a person)

1. Download the latest kit. This URL always points at the newest release:

```
curl -L -o darrens-studio.zip "https://github.com/thefridgeunpluggedwpg/darrens-studio-download/releases/latest/download/darrens-studio.zip"
```

2. Unzip it with 7-Zip (`7z` or `p7zip`), using the password you were given:

```
7z x darrens-studio.zip
```

3. Open the `darrens-studio` folder. Read `START-HERE.md` and `SETUP.md`. Absorb every skill in `skills/` (each `SKILL.md`). Halo Setter tools live in `tools/`.

You need `curl` and `7z`. Ordinary `unzip` often cannot read AES-256 zips.

## Versions

| Release | What's in it | Pinned download |
| --- | --- | --- |
| v1.0.0 | Halo Setter v1 | [darrens-studio-v1.0.0.zip](https://github.com/thefridgeunpluggedwpg/darrens-studio-download/releases/download/v1.0.0/darrens-studio-v1.0.0.zip) |

Future upgrades (including Fashion Model Analytics) will be published as new releases. Keep using the `releases/latest/download/darrens-studio.zip` URL above to always get the current kit.

This public repository holds only this README and the encrypted release files. It does not hold the password, logins, referral keys, or lead lists.
