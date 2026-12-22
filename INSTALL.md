# Installing Infinite Loop: The Dream Shown by the Old Castle, the English translation (v1.0.1)

The download contains only the changes to the game's disc image, not the game. You need your own
disc image of Infinite Loop - Kojou ga Miseta Yume (Japan), the Redump version.

## What you need

- **Infinite Loop - Kojou ga Miseta Yume (Japan)** (product code ULJS-00144), as in the Redump version: one `.iso` file.
- The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Infinite Loop - Kojou ga Miseta Yume (Japan).iso` | 937,492,480 bytes | `765d7204476b95a495f1f0ac8b1a1f23a5269574` |

  (CRC-32 `99f4c6b9`, MD5 `3aaefdaa3b109476d47be5cb5e780e06`.)

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply. A compressed `.cso` image has to be turned back into an `.iso` first.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web browser
  also applies `.xdelta` files. The download does not include a patching program.
- A PSP emulator such as PPSSPP, or a PSP that runs disc images.

## What is in the zip

| File | What it is |
|---|---|
| `InfiniteLoop-EN-v1.0.1.xdelta` | The patch for the disc image |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your Japanese `.iso`
2. XDelta patch = `InfiniteLoop-EN-v1.0.1.xdelta`
3. Tick Backup original file in the settings, then Apply patch.
4. Rename the patched file to `Infinite Loop (English).iso`.

### With the command line

```
xdelta3 -d -s "Infinite Loop - Kojou ga Miseta Yume (Japan).iso" InfiniteLoop-EN-v1.0.1.xdelta "Infinite Loop (English).iso"
```

Open `Infinite Loop (English).iso` in your emulator.

### Check the result

| File | Size | SHA-1 after patching |
|---|---|---|
| `Infinite Loop (English).iso` | 937,535,488 bytes | `3dc1f86cf2c41c9f1e6f1c88227b308b2602cbe4` |

## After patching

An emulator save state made on the Japanese game keeps the old program and text in memory, so boot
the game fresh instead. Saves on the memory stick work in both versions. A save made with the
Japanese game keeps its Japanese description in the save list until you save over it.
