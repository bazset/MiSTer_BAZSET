# BAZSET | MiSTer FPGA Arcade Collection

**MiSTer arcade releases and custom Downloader database.** This repository distributes MiSTer MRA game definitions and FPGA RBF builds. It is separate from the [Analogue Pocket collection](https://bazset.github.io/OpenFPGA_BAZSET/).

## Install using MiSTer Downloader

1. [Download the BAZSET MiSTer database installer ZIP](https://raw.githubusercontent.com/bazset/MiSTer_BAZSET/db/downloader_bazset_MiSTer_BAZSET.zip).
2. Extract the included downloader_bazset_MiSTer_BAZSET.ini into the root of your MiSTer SD card.
3. Run the MiSTer Downloader or Update All as usual. The database installs the indexed files at their intended MiSTer paths.

If you prefer to edit downloader.ini manually, add this section:

```ini
[bazset/MiSTer_BAZSET]
db_url = https://raw.githubusercontent.com/bazset/MiSTer_BAZSET/db/db.json.zip
```

The repository's custom database is generated automatically. See the [official custom database instructions](https://github.com/MiSTer-devel/Downloader_MiSTer/blob/main/docs/custom-databases.md) for information about drop-in databases.

## Browse the releases

- [Game definitions (MRA files)](_Arcade/_BAZSET/)
- [FPGA builds (RBF files)](_Arcade/cores/)
- [Downloader database](https://raw.githubusercontent.com/bazset/MiSTer_BAZSET/db/db.json.zip)
- [Report a reproducible issue](https://github.com/bazset/MiSTer_BAZSET/issues)

The repository contains 99 MRA definitions and 76 RBF files as of December 13, 2026. Some are alternate regions, revisions or historical builds; this is a file count, not a claim of 99 distinct games or universal hardware validation. No source code is published in this distribution repository. Existing third-party ROM requirements and original rights holders remain separate from the FPGA builds; use lawful game ROMs.

## Follow BAZSET

[Arcade collection for Analogue Pocket](https://bazset.github.io/OpenFPGA_BAZSET/) · [Patreon](https://www.patreon.com/c/bazset) · [X](https://x.com/bazset_) · [GitHub](https://github.com/bazset)

Happy Gaming!
