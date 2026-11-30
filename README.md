# Montage asset library

This public repository contains encrypted GitHub Release assets for the montage library. The key is deliberately not stored here. Every asset and preview uses the streaming AES-256-GCM format documented in `ENCRYPTION.md`; see `manifest.json` for the category, direct release URL, encrypted package, and ZIP member path.

Categories include transitions (including the original `خلفيات` grid backgrounds), effects, illustrations, fonts, sound effects, meme audio/GIF/video, and subscribe chroma clips. Preview thumbnails are also encrypted and bundled by category.

Security note: a decryption key embedded in an app can be extracted by a determined person. This is obfuscation-grade protection, not true secrecy.
