---
title: Data Appended After EOF
slug: data-appended-after-eof
tags: [steganography, eof, file-carving, image]
---

# Data Appended After EOF

## What Is It?

Most image formats have an explicit end-of-file (EOF) marker that tells image viewers where the picture data stops. When a viewer reaches that marker, it stops decoding and renders the image normally. **Data appended after EOF** hides extra bytes—such as plain text, a secret message, or an entire `.zip` archive—immediately after the image's official end marker. Because standard viewers ignore trailing bytes, the image looks completely unchanged to the human eye.

## How It Works

Different formats mark the end of their valid payload in predictable ways:

- **JPEG:** Ends with the two-byte EOI (End of Image) marker `FF D9`.
- **PNG:** Ends with the 12-byte `IEND` chunk (`00 00 00 00 49 45 4E 44 AE 42 60 82`).
- **GIF:** Ends with the single trailer byte `3B` (`;`).

```text
+-------------------------------+-------------------+---------------------------+
| Image Header & Pixel Payload  | EOF Marker        | Hidden Trailing Data      |
| (e.g. PNG IHDR + IDAT chunks) | (IEND / FF D9)    | (secret text, ZIP, etc.)  |
+-------------------------------+-------------------+---------------------------+
|<------ Rendered by viewer --->|<-- Stops here --->|<-- Ignored by viewer ---->|
```

Creating such a file can be as simple as concatenating an archive or text file onto an existing image (`cat cover.png secret.zip > challenge.png`), which is why it is one of the first checks in CTF image steganography.

## How to Detect and Extract It

1. **Inspect trailing bytes:** Search for the format's EOF marker (`FF D9` for JPEG, `IEND` for PNG) in a hex editor or Python script and check whether `len(data)` extends beyond it.
2. **Scan for embedded signatures:** Run `binwalk` or `foremost` to spot magic headers like `PK\x03\x04` (ZIP) or `%PDF` after the image boundary.
3. **Check readable strings:** Run `strings` on the image or inspect the tail slice with `tail` / `xxd` if plain text was appended.

## Tartarus Detection

In **Tartarus**, trailing-data / EOF inspection flags any bytes appearing after a valid image's `IEND` or `FF D9` marker, surfaces embedded file signatures (such as appended ZIP archives), and extracts the trailing payload for inspection.

## Sources

1. HackTricks — Stego Tricks: https://book.hacktricks.xyz/crypto-and-stego/stego-tricks
2. CTF101 — Forensics & Steganography: https://ctf101.org/
3. W3C PNG Specification (IEND Chunk): https://www.w3.org/TR/png/#11IEND
