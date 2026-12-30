# MPDS Recorder: Get the Lead Out

A version of [nds-bootstrap](https://github.com/DS-Homebrew/nds-bootstrap) that records your **Get the Lead Out** rounds in Mario Party DS and saves them to your SD card. Turn them into videos with the [MPDS Replay Renderer](https://github.com/Denny82044/mpds-renderer).

This is not an official nds-bootstrap release. Please report problems here, not to the nds-bootstrap team.

## What you need

- A 3DS or 2DS with [TWiLight Menu++](https://github.com/DS-Homebrew/TWiLightMenu) (tested on an original 2DS)
- **Mario Party DS (USA, Rev 2)** with the 1080Hz or 60Hz with the CPS display mod.

## Install

1. Download `nds-bootstrap.7z` from **Releases** and extract it.
2. Copy the files inside its `nds-bootstrap` folder into the `_nds` folder on your SD card, replacing the old ones.
3. In TWiLight Menu++ settings, set the nds-bootstrap version to **Nightly**.

If you update TWiLight Menu++, do these steps again.

## Use

Just play, rounds are saved automatically. The next time you launch the game, they are sorted into `mpdsrecorder/gtlo/` by session and score.

The first launch takes longer while the recording file is created.

To collect recordings over Wi-Fi, open **ftpd** on your 3DS. The recorder puts it on your SD card for you: use it from the Homebrew Launcher, or install `cias/ftpd-classic.cia` with FBI.

## How this fork works

All of our changes are in `mpds-recorder.patch`. GitHub Actions applies it to nds-bootstrap and builds it. The patch applies to upstream commit `2995cf49d785f2843253c2737dd5e3bcd3a6923a`.

## Credits and licences

- [nds-bootstrap](https://github.com/DS-Homebrew/nds-bootstrap) by DS-Homebrew: GPL v3 (see `LICENSE`)
- [ftpd](https://github.com/mtheall/ftpd) by Michael Theall, v3.2.1: GPL v3
- The recorder changes were made with help from AI coding tools.

Not affiliated with or endorsed by Nintendo.
