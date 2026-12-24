# Raidou Vita port: test builds

Test builds of the PS Vita port of Shin Megami Tensei: Devil Summoner: Raidou Kuzunoha vs. the Soulless Army. The latest build is on the [Releases](../../releases) page.

This repo holds the app (the VPK) and a small script, nothing from the disc: no disc image, no saves, no music or movies. You make those yourself from your own disc, and they stay on your Vita in `ux0:data/raidou`.

This is an early test version. Keep a copy of your saves (`ux0:data/raidou/cards`).

## Setting up the game's data folder

The game runs from your own disc image of the **USA version** (SLUS-21431, a plain `.iso`). Besides the image it reads two folders made from the same disc: `at3` (the streamed music) and `movies` (the films, converted to a format the Vita can play). The script `tools/player_data.py` makes both in one go.

You need, on a PC:
- Python 3.8 or newer (python.org);
- ffmpeg, a full build (it needs the ATRAC3 decoder and the libx264 and aac encoders). On Windows: `winget install Gyan.FFmpeg`. The script also finds ffmpeg on your PATH, or name it with `--ffmpeg <path>`.

Then, from this repo's folder:

```
python tools/player_data.py --iso "D:\Games\Raidou (USA).iso"
```

It writes a folder `raidou_vita_data` next to the image, with `at3` and `movies` inside. The movies take longer than the music, because every one is converted. `--skip-movies` makes the music only.

On the Vita (with VitaShell over FTP or USB), `ux0:data/raidou` should then hold:

```
ux0:data/raidou/disc.iso      your disc image, renamed to disc.iso
ux0:data/raidou/at3/          from raidou_vita_data
ux0:data/raidou/movies/       from raidou_vita_data
```

The game makes its other folders (saves and so on) by itself the first time it runs. If the disc image is missing, damaged or of another game, a screen says so.

The game also needs `libshacccg.suprx`, extracted once on your Vita, as other vitaGL ports do. If it is missing, a screen says where to find the guide.

## The port's own menu

**L + R + Select** opens it, at any time. It has the music switch, random encounters, a soft reset, the FPS counter, widescreen, upscaling and a few switches for testing. The name of your build is at the top right.

## Updating to a new build

1. Download the newest `raidou_*.vpk` from Releases.
2. Install it with VitaShell over the build you have. Your `ux0:data/raidou` folder (disc image, saves and the rest) is not touched.

## Reporting a problem

- Say what happened and where in the game, and which build (the name at the top right of the port's menu).
- Right after it happens, copy `ux0:data/raidou/log.txt` from the Vita and send it. If you started the game again since, send `log.prev.txt` too: that is the run before.
- For speed: a photo with the FPS counter on helps.
