# Def Jam Recompiled mod catalogue

Source for the signed curated mod list used by
[Def Jam Recompiled](https://github.com/vyanhursky/DefJamFFNY-recomp).

**2PAC Fighter Restoration Mod 1.6.36** adds a selectable CAF-based fighter with
three outfits, custom appearance/UI, authored entrance/victory and custom voice
lines. Game **1.2.1 or later** is required. Downloaded from the
[Thunderstore listing](https://thunderstore.io/c/def-jam-fight-for-ny-recompiled/p/DefJamRecompiled/2PAC_Fighter_Restoration_Mod/),
with original texture/initial-pack credit to whoonthetrack and UI/animation work
to vyanhursky. Once the signed index is published, refresh **Mods → Fighters**
and choose **Install and enable**. See [verification and qualification](docs/fighter-catalogue.md).

**HD Fighters 1.1.0** restores the final 13 fighter textures, including Carmen
Electra B, David Banner and the remaining injury maps. It contains 213 AI-assisted
fighter atlas/secondary restorations plus five preserved shared inputs; the other
205 PNG files are unchanged. Download **681.53 MB**, enable the mod and restart.
See [HD Fighters release notes and comparisons](docs/hd-fighters.md).

Open Mods in the launcher and refresh the catalogue. **HD Menus and UI 1.7.1**
adds sharper gameplay HUD, pause panels, tutorial/controller icons and flame
artwork while retaining all existing menu backgrounds, widescreen joins and text.
The complete download is **613.08 MB**. Enable the mod and restart; game 0.12.1 or
later is supported without a rebuild or reinstall. Fighter portraits remain in
the independent HD Fighter Portraits mod. Existing combined Menus 1.5 users should
install that mod as well as updating Menus to retain their portrait enhancements.
See [menu pack releases and validation coverage](docs/menu-ui-hd-wide.md).
Local texture packs remain supported.

**HD Fighters 1.0.1**, **HD Fighter Portraits 1.0.1** and **HD Menus and UI 1.7.1**
are licence-only updates: original, legally protectable contributions by
**Vlad Yanhursky / vyanhursky** are available under **CC BY-NC 4.0**. Their texture
bytes, mapping and runtime requirements are unchanged. Original game artwork is
excluded and remains subject to its rights holders. See [permissions and attribution](docs/hd-pack-licensing.md)
and the [HD Fighters notes](docs/hd-fighters.md). Source code retains MIT; ZARF's
translation retains CC BY-NC-SA 4.0.

**HD Fighter Portraits 1.0.1** contains the Select/Story portraits previously
bundled in Menus 1.5 plus all approved 2p/3p/4p loading portraits. It can be enabled
independently of Menu/UI and the 3D HD Fighters mod. See
[portrait pack notes](docs/hd-fighter-portraits.md).

**ZARF's Spanish Translation mod 1.0** is available for game 0.13.0 or later.
It combines ZARF's Spanish text/subtitles/font changes with 158 recreated 4× HD
Spanish images and a translated widescreen menu wall. Install it in Mods, enable
the language mod, then Play. Disable it and restart to return to English. Credits
and CC BY-NC-SA 4.0 attribution travel with the download. See
[the release notes](docs/es-zarf-1.0.0.md).

**Portuguese (Brazil) Translation 1.0** is available for game 1.2.0 or later, downloaded
from [JJalesTeam's Thunderstore listing](https://thunderstore.io/c/def-jam-fight-for-ny-recompiled/p/JJalesTeam/Portuguese_Translation/).
It adapts SanVG's PS2 translation (hosted, with permission to re-use, by Joao13) with
Portuguese font accents, 193 recreated 4× HD images, widescreen menu art and voice
subtitles. Credits and CC BY-NC-SA 4.0 attribution travel with the download. See
[the release notes](docs/pt-br-sanvg-1.0.0.md).

This repository holds reviewed JSON metadata, validation tools, and the
signed GitHub Pages index. New mod downloads are hosted on the [Thunderstore community](https://thunderstore.io/c/def-jam-fight-for-ny-recompiled/). See [docs/thunderstore.md](docs/thunderstore.md) for the upload workflow. Faithful HD is generated
locally from the player's own dump. The HD/Widescreen Menus pack is a separate mod.

## Development

Python 3.11+; the builder uses only the standard library. Release verification
and its tests additionally use pinned `cryptography==50.0.2`, `cffi==2.0.0`,
`pycparser==2.23` and `Pillow==12.3.0`, as recorded in the workflows.

```sh
git clone --depth 1 --branch v1.4.1-beta.1 https://github.com/vyanhursky/DefJamFFNY-recomp.git .fighter-validator
python -m unittest discover -s tests -v
python tools/catalogue.py validate
python tools/catalogue.py build --revision 1 --issued 2026-10-21T00:00:00Z --expires 2026-11-20T00:00:00Z --out /tmp/mod-index.json
```

`build` produces an **unsigned development preview**, never a trusted release.
Published catalogue history and version records are immutable. A stable-channel
release may reuse an accepted candidate archive without changing its bytes.
No artwork, private key, game binary or dump is included.

See [the contract](CONTRACT.md) and [contribution rules](CONTRIBUTING.md).

## Publishing boundary

PR validation has read-only permissions and no credentials. The publishing
workflow rebuilds the reviewed main commit, requires owner approval through the
`catalogue-release` protected environment, signs the exact index bytes, then deploys
the index and detached signature to GitHub Pages. The helper will pin the public
key, reject rollback/expired installation metadata, and verify package size/hash.
The signing public key is pinned in `catalogue-keys.json`; its private counterpart
is held in the protected environment, never in source. The owner must approve the
publishing job. The live signed catalogue is published through GitHub Pages.
Do not publish the unsigned preview as a release.

The verification job downloads and scans the Thunderstore ZIP for every new version.
Unchanged releases carry forward from the verified signed index, and their
version records must match signed history exactly.

Catalogue/tool source is MIT. Mod artwork has its own credits and permissions;
this repository's licence does not grant rights to game artwork.

Before the first Pages publication, choose the explicit **bootstrap** workflow
option; it accepts the reviewed initial entries only when no signed history
exists. Later publications must fetch and verify existing history. An unexpected HTTP 404 fails closed rather than resetting
revision/history. Package validation runs without signing credentials. The
protected signer installs only exact hash-pinned binary wheels from
`requirements-signing.txt` on CPython 3.13, checks the prepared metadata against
reviewed source, and never parses downloaded mod images.
