# Text-Codec

Encode and decode text with URL encoding, Base64, HTML entities and Hex - instantly, privately, for free.

Everything runs locally in your browser (native `encodeURIComponent`/`btoa`/`TextEncoder` APIs). No upload, no server, no tracking, no ads, no dependencies. Works fully offline once loaded.

## Usage

Download [`text-codec.html`](./text-codec.html) and open it in any modern browser. That's it - no install, no build step, no internet connection required.

- **URL** - percent-encodes special characters so they are safe in URLs (e.g. space → %20)
- **Base64** - encodes binary or text data as ASCII using 64 printable characters, supports full Unicode
- **HTML** - replaces characters like `< > & "` with HTML entities to prevent injection
- **Hex** - encodes each UTF-8 byte as a two-digit hexadecimal number

## Online version

A hosted, always up-to-date version of this tool is available at [ascend-digital.net/tools/text-codec](https://ascend-digital.net/tools/text-codec/), available in many other languages, alongside other privacy-first browser tools (seed phrase validation, steganography, and more).

## License

GPL-3.0 - see [LICENSE](./LICENSE).
