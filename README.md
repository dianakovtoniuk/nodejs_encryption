# File Encryption

Encrypts and decrypts a file with AES-256-GCM, using a key derived from a password with PBKDF2. Built on the Node.js `crypto` module and streams.

## Files

- `encrypt.ts` encrypts `data.txt` into `data.enc`
- `decrypt.ts` decrypts `data.enc` into `data_decrypted.txt`
- `data.txt` sample input

## How it works

1. A random 16-byte salt and a random 12-byte IV are generated.
2. The password and salt go through PBKDF2 (SHA-512, 1,000,000 iterations) to produce a 32-byte key.
3. The file is encrypted with AES-256-GCM as a stream.
4. The 16-byte authentication tag (MAC) is appended at the end.

Layout of `data.enc`:

| Bytes | Content |
| --- | --- |
| 0 to 15 | salt |
| 16 to 27 | IV |
| 28 to end - 16 | ciphertext |
| last 16 | authentication tag |

Decryption reads the salt, IV and tag from the file, derives the same key, checks the tag and writes the plaintext. A wrong password or a modified file fails authentication.

## Run

Run from inside this folder, because the file paths are relative. Dependencies are installed once in the project root with `npm install`.

```bash
npx tsx encrypt.ts
npx tsx decrypt.ts
```

The password comes from the `FE_PASSWORD` environment variable. If it is not set, a hardcoded fallback is used, which is only acceptable for a demo.

```bash
FE_PASSWORD=my-password npx tsx encrypt.ts
FE_PASSWORD=my-password npx tsx decrypt.ts
```

Use the same password for both steps.

## Notes

- If authentication fails, the plaintext that was already streamed to `data_decrypted.txt` stays on disk and is not trustworthy. In real code, decrypt into a temporary file and rename it only after the tag is verified.
- The default password is public and must not be used for real data.
- `data.enc` and `data_decrypted.txt` are generated files and are listed in `.gitignore`.
