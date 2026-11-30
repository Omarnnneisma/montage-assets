# App integration notes

## Library and categories

Load `manifest.json` from the repository raw URL (also committed in the repo root). `assets[]` contains stable `id`, original `name` and `original_path`, `category`, `media_type`, `extension`, `original_size`, encrypted package name and direct `encrypted_download_url`, optional `package_member` for ZIP-bundled assets, and optional encrypted preview package/member/URL. `packages[]` includes direct release URLs, size, package type, category, chunk count and nonce prefix. All objects are public GitHub Release downloads but ciphertext only. The `transitions` category includes both the source `انتقالات` folder and `خلفيات` grid backgrounds, per Omar.

## Key handling

The AES key is stored separately in Omar's Vault as `Montage assets AES key`. Do not commit, log, or place it in the public manifest/releases. When the studio agent needs it, use the Vault sandbox access request/approval flow to copy it securely into its own sandbox, then pass the key to the app build system via its approved secret/config mechanism. Runtime inclusion in an APK makes the key recoverable by a determined person; this is obfuscation-grade protection, not real secrecy. Do not treat the public GitHub links as access control.

## AES-256-GCM stream format

Key: 32 raw bytes, generated randomly; vault file stores its Base64 representation. Each encrypted object is independent. Header is 20 bytes: `OMARAS01` magic (8 ASCII bytes), chunk size (unsigned 32-bit big-endian, 4,194,304), and random 8-byte nonce prefix. Then repeated records: plaintext length (unsigned 32-bit big-endian), followed by ciphertext and a 16-byte GCM tag. Nonce for chunk i is prefix[8] || i_u32be, starting at zero. AAD is magic || chunk_size_u32be || prefix || i_u32be || plaintext_length_u32be. Each object has a new random prefix; never reuse a prefix with this key. Authenticate/tag-check each chunk before releasing its plaintext. Stop on truncated records, invalid tags, or unsupported magic/version. This permits incremental streaming decrypt.

For a category ZIP package, stream-decrypt to a temporary archive/file or streaming ZIP reader, then select `package_member`. Do not assume the ZIP member is encrypted separately: the whole ZIP is the encrypted stream. For a video package, decrypt chunks directly into the decoder's input pipe/temp file. Preview ZIPs are encrypted using the identical stream format; decrypt only when rendering the preview. The manifest links 532 encrypted still-image/GIF/video thumbnails; a small number of unsupported or malformed video files may have no generated preview. The manifest links 532 encrypted still-image/GIF/video thumbnails; a small number of unsupported or malformed video files may have no generated preview. The manifest links encrypted preview ZIP bundles for still-image/GIF and video assets (532 previews generated); some unusual/unsupported video formats may lack a preview.
