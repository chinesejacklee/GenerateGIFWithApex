# GenerateGIFWithApex
# GifGenerator — Salesforce Apex GIF Generator

Generate a 100×100 pixel GIF file directly in Salesforce using pure Apex — no external libraries or callouts required.

---

## How It Works

`GifGenerator` builds a valid **GIF89a** binary from scratch by:

1. **Parsing the hex colour** — converts the 6-digit hex input into RGB values using a manual character lookup (since Apex does not support hex integer literals)
2. **Building the GIF header** — writes the GIF89a signature, canvas dimensions, and a 256-entry Global Colour Table where index `0` is the background colour and index `1` is dark blue for the letter
3. **Drawing the letter** — uses a **5×7 pixel bitmap font** for all 26 letters (A–Z), scaled up to 8×8 blocks per pixel, centered in the 100×100 canvas
4. **LZW compression** — compresses the pixel data using the GIF-standard LZW algorithm implemented entirely in Apex
5. **Encoding to Blob** — converts the raw byte list to a hex string and then to a `Blob` using `EncodingUtil.convertFromHex()`, avoiding UTF-8 corruption of byte values above 127
6. **Saving to Salesforce Files** — the controller inserts a `ContentVersion` record with the GIF binary, making it available in the Files tab

---

## Classes

| Class | Purpose |
|---|---|
| `GifGenerator` | Core GIF generation logic |
| `GifGeneratorController` | Saves the generated GIF as a Salesforce File (`ContentVersion`) |

---

## Usage

Call `GifGeneratorController.saveGifAsContentVersion()` from Anonymous Apex, passing two parameters:

```apex
GifGeneratorController.saveGifAsContentVersion(hexcode, letter);
```

| Parameter | Type | Description |
|---|---|---|
| `hexcode` | `String` | 6-digit hex colour code for the background (with or without `#`) |
| `letter` | `String` | A single letter A–Z (case insensitive — always rendered as uppercase) |

### Examples

```apex
// Red background, letter A
GifGeneratorController.saveGifAsContentVersion('FF0000', 'A');

// Blue background, letter Z (lowercase input works too)
GifGeneratorController.saveGifAsContentVersion('0000FF', 'z');

// White background, letter M
GifGeneratorController.saveGifAsContentVersion('FFFFFF', 'M');

// Green background, letter S (with optional # prefix)
GifGeneratorController.saveGifAsContentVersion('#00AA00', 'S');
```

The saved GIF will appear in your org's **Files** tab and can be previewed directly in Salesforce or downloaded.

---

## Notes

- The letter is always rendered in **dark blue** (`RGB 0, 0, 139`) regardless of background colour
- Apex does not support `0x` hex literals, `|=`, `+=`, `-=`, `++`, or `--` operators — the code uses only Apex-compatible syntax throughout
- The GIF binary is built using `EncodingUtil.convertFromHex()` to ensure byte-accurate output that passes Salesforce's built-in file previewer