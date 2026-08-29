# Modules

Here are the modules currently available in **c2p2**, more are coming soon! :D

If you want to suggest a module, feel free to open an issue on GitHub, I'll try by best to add it if i like it but an addition isn't guaranteed.

Modules are divided into different categories:
- **[Encoding](#encoding)** (and decoding) - everything related to data formats and encodes
- **[Encryption](#encryption)** (and decryption) - everything related to ciphers and cryptography
- **[Files](#files)** - everything related to file operations
- **[Hashing](#hashing)** - everything related to hash functions
- **[Utils](#utils)** - everything related to utilities and miscellaneous tools
- **[Workflow](#workflow)** - everything related to workflow manipulation and automation

## Encoding
Modules: **[base64](#base64)**, **[hex](#hex)**, **[url](#url)**, **[html](#html)**, **[binary](#binary)**

### Base64
- **Module Name**: `base64`
- **Actions**: `encode`, `decode`
- **Parameters**: None

This module converts input data to and from Base64 encoding.

**Example Usage**:
- CLI:
```bash
./c2p2 base64 encode "Hello World"
./c2p2 base64 decode "SGVsbG8gV29ybGQ="
./c2p2 base64 encode --input-file ./input --output-file ./output
```
- TUI:
```
add 1 base64 encode
add 2 base64 decode
```

**External References:**
- [Base64 - Wikipedia](https://en.wikipedia.org/wiki/Base64)

---
### Binary
- **Module Name**: `binary`
- **Actions**: `encode`, `decode`
- **Parameters**: `--delimiter` (all actions, optional, type: string, default: " ")

This module converts input data to and from binary representation, using the provided delimiter to separate the bytes.

**Example Usage**:
- CLI:
```bash
./c2p2 binary encode "Hello World" --delimiter -
./c2p2 binary decode "01001000-01100101-01101100-01101100-01101111" --delimiter -
./c2p2 binary encode --input-file ./input --output-file ./output
```
- TUI:
```
add 1 binary encode --delimiter=_
add 2 binary decode --delimiter=_
```

**External References:**
- [Binary code - Wikipedia](https://en.wikipedia.org/wiki/Binary_code)
- [Binary numeral system - Wikipedia](https://en.wikipedia.org/wiki/Binary_numeral_system)

---
### Hex
- **Module Name**: `hex`
- **Actions**: `encode`, `decode`
- **Parameters**: `--uppercase` (all actions, optional, type: boolean, default: false), `--delimiter` (all actions, optional, type: string, default: is no delimiter)

This module converts input data to and from hexadecimal representation, with options for uppercase letters and custom delimiters.

**Example Usage**:
- CLI:
```bash
./c2p2 hex encode "Hello World" --uppercase true --delimiter -
./c2p2 hex decode "48-65-6C-6C-6F-20-57-6F-72-6C-64" --uppercase true --delimiter -
./c2p2 hex encode --input-file ./input --output-file ./output
```
- TUI:
```
add 1 hex encode --uppercase=true --delimiter=-
add 2 hex decode --uppercase=true --delimiter=-
```

**External References:**
- [Hexadecimal - Wikipedia](https://en.wikipedia.org/wiki/Hexadecimal)

---
### Html
- **Module Name**: `html`
- **Actions**: `encode`, `decode`
- **Parameters**: `--format` (all actions, optional, type: integer, default: 0, options: 0 -> "named", 1 -> "decimal", 2 -> "hexadecimal")

This module converts input data to and from HTML entity encoding, with options for different formats: named entities, decimal numeric character references, and hexadecimal numeric character references.

**Example Usage**:
- CLI:
```bash
./c2p2 html encode "Hello World" --format 0
./c2p2 html decode "&lt;div&gt;Hello World&lt;/div&gt" --format 0
./c2p2 html encode --input-file ./input --output-file ./output
```
- TUI:
```
add 1 html encode --format=0
add 2 html decode --format=0
```

**External References:**
- [HTML - Wikipedia](https://en.wikipedia.org/wiki/HTML)
- [HTML character entity references - Wikipedia](https://en.wikipedia.org/wiki/List_of_XML_and_HTML_character_entity_references)

---
### URL
- **Module Name**: `url`
- **Actions**: `encode`, `decode`
- **Parameters**: None

This module converts input data to and from URL encoding, which is used to encode special characters in URLs.

**Example Usage**:
- CLI:
```bash
./c2p2 url encode "Hello World"
./c2p2 url decode "Hello%20World"
./c2p2 url encode --input-file ./input --output-file ./output
```
- TUI:
```
add 1 url encode
add 2 url decode
```

**External References:**
- [URL encoding - Wikipedia](https://en.wikipedia.org/wiki/Percent-encoding)
- [Uniform Resource Identifier - Wikipedia](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier)
- [Uniform Resource Locator - Wikipedia](https://en.wikipedia.org/wiki/Uniform_Resource_Locator)

## Encryption
Modules: **[rot13](#rot13)**, **[rot47](#rot47)**, **[rot8000](#rot8000)**, **[caesar_box](#caesar-box)**, **[vigenère](#vigenère)**, **[enigma](#enigma)**, **[aes](#aes)**

### ROT13
- **Module Name**: `rot13`
- **Actions**: `encrypt`, `decrypt`
- **Parameters**: `--shift` (all actions, optional, type: integer, default: 13)

This module implements the ROT13 cipher, which is a simple Caesar letter substitution cipher that replaces a letter with the 13th letter after it in the alphabet. The `--shift` parameter allows you to specify a different shift value.

**Example Usage**:
- CLI:
```bash
./c2p2 rot13 encrypt "Hello World" --shift 13
./c2p2 rot13 decrypt "Uryyb Jbeyq" --shift 13
./c2p2 rot13 encrypt --input-file ./input --output-file ./output
```
- TUI:
```
add 1 rot13 encrypt --shift=13
add 2 rot13 decrypt --shift=13
```

**External References:**
- [ROT13 - Wikipedia](https://en.wikipedia.org/wiki/ROT13)
- [Caesar cipher - Wikipedia](https://en.wikipedia.org/wiki/Caesar_cipher)

---
### ROT47
- **Module Name**: `rot47`
- **Actions**: `encrypt`, `decrypt`
- **Parameters**: `--shift` (all actions, optional, type: integer, default: 47)

This module implements an evolution of the ROT13 cipher: the ROT47 cipher, which is a simple substitution cipher that replaces a character with the 47th character after it in the ASCII table. The `--shift` parameter allows you to specify a different shift value.

**Example Usage**:
- CLI:
```bash
./c2p2 rot47 encrypt "Hello World" --shift 47
./c2p2 rot47 decrypt "w6==@ (@C=5" --shift 47
./c2p2 rot47 encrypt --input-file ./input --output-file ./output
```
- TUI:
```
add 1 rot47 encrypt --shift=47
add 2 rot47 decrypt --shift=47
```

**External References:**
- [ROT47 - Wikipedia](https://en.wikipedia.org/wiki/ROT13#Variants_and_combinations)
- [ASCII - Wikipedia](https://en.wikipedia.org/wiki/ASCII)

---
### ROT8000
- **Module Name**: `rot8000`
- **Actions**: `encrypt`, `decrypt`
- **Parameters**: None

This module implements the ROT8000 cipher, which is a simple substitution cipher that replaces a character with the 8000th character after it in the UTF-8 table.

**Example Usage**:
- CLI:
```bash
./c2p2 rot8000 encrypt "Hello World"
./c2p2 rot8000 decrypt --input-file ./input --output-file ./output
```
- TUI:
```
add 1 rot8000 encrypt
add 2 rot8000 decrypt
```

**External References:**
- [ROT8000 - Wikipedia](https://en.wikipedia.org/wiki/ROT13#Variants_and_combinations)
- [UTF-8 - Wikipedia](https://en.wikipedia.org/wiki/UTF-8)

---
### Caesar Box
- **Module Name**: `caesar_box`
- **Actions**: `encrypt`, `decrypt`
- **Parameters**: `--length` (all actions, optional, type: integer, default: 5)

This module implements the Caesar Box cipher, a transportation cipher used in the Roman Empire, that arranges the plaintext into a square, or rectangular, grid and then reads it column by column. The `--length` parameter specifies the length of the sides of the square row.

**Example Usage**:
- CLI:
```bash
./c2p2 caesar_box encrypt "Hello" --length 5
./c2p2 caesar_box decrypt "Hleol" --length 5
./c2p2 caesar_box encrypt --input-file ./input --output-file ./output
```
- TUI:
```
add 1 caesar_box encrypt --length=5
add 2 caesar_box decrypt --length=5
```

**External References:**
- [Transportation Cipher - Wikipedia [article not found, consider adding it! ;D]](https://en.wikipedia.org/wiki/Transportation_cipher)

---
### Vigenère
- **Module Name**: `vigenere`
- **Actions**: `encrypt`, `decrypt`
- **Parameters**: `--key` (all actions, required, type: string)

This module implements the Vigenère cipher, a more complex version of the caesar cipher, a method of encrypting alphabetic text by using a simple form of polyalphabetic substitution. The `--key` parameter specifies the keyword from which the shifts (by the letter's position in the alphabet) are calculated for encryption and decryption.

**Example Usage**:
- CLI:
```bash
./c2p2 vigenere encrypt "Hello World" --key "KEY"
./c2p2 vigenere decrypt "Rijvs Uyvjn" --key "KEY"
./c2p2 vigenere encrypt --input-file ./input --output-file ./output
```
- TUI:
```
add 1 vigenere encrypt --key="KEY"
add 2 vigenere decrypt --key="KEY"
```

**External References:**
- [Vigenère cipher - Wikipedia](https://en.wikipedia.org/wiki/Vigen%C3%A8re_cipher)
- [Polyalphabetic cipher - Wikipedia](https://en.wikipedia.org/wiki/Polyalphabetic_cipher)

---
### Enigma
- **Module Name**: `enigma`
- **Actions**: `process` (the process of encryption and decryption is the symmetric same, so only one action is needed)
- **Parameters**: `--config` (all actions, required, type: path to a configuration JSON file)

This module implements the Enigma machine, the famous cipher device used by the German military during World War II and later broke by Bletchley Park.

The `--config` parameter specifies the path to a JSON configuration file that contains the settings for the Enigma machine, including rotor types, reflector type, plugboard settings, initial rotor positions and a historical mechanical issue that the machine had.

Here is an example of a configuration file:
```json
{
  "rotors": ["I", "II", "III"],
  "positions": "AAA",
  "rings": [1, 1, 1],
  "plugboard": ["AF", "BV", "CX", "DW", "EZ"],
  "reflector": "UKW-B"
}
```
Rotors:

| Name    | Wiring map                 | Notch | Description                                                                                                                                                          |
|---------|----------------------------|-------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| I       | EKMFLGDQVZNTOWYHXUSPAIBRCJ | Q     | The standard first rotor introduced in 1930 for the early enigma models. Features a singe turnover notch located at letter Q (moving the next wheel from Q to R)     |
| II      | AJDKSIRUXBLHWTMCQGZNPYFVOE | E     | Introduced alongside rotors I and III, it has its own unique scrambled internal wiring and features a single turnover notch at letter E                              |
| III     | BDFHJLCPRTXVZNYEIWGAKMUSQO | V     | The third core rotor of the original military set. Its unique wiring maps letters differently from the others, and it's unique turnover notch is located at letter V |
| IV      | ESOVPZJAYQUIRHXLNFTGKDCMWB | J     | Introduced in December 1938 to increase complexity it brought the choice of rotors from 3 up to 5, featuring a single notch at letter J                              |
| V       | VZBRGITYUPSDNHLXAWMJQOFECK | Z     | Also introduced in December 1938. It completed the standard five-rotor set for the German Army and has its single turnover notch located at letter Z                 |
| VI      | JPGVOUMFYQBENHZRDKASXLICTW | M, Z  | A special naval rotor introduced in 1939. It features two notches located at M and Z, meaning it forces a turnover twice during a single full rotation               |
| VII     | NZJHGRCXMYSWBOUFAIVDKPLTQE | M, Z  | Another naval-exclusive rotor with unique internal wiring. Just like Rotor VI, it has two turnover notches located at letters M and Z                                |
| VIII    | FKQHTLXOCBJSPDZRAMEWNIUYGV | M, Z  | The final standard naval rotor added to expand the Kriegsmarine's choices. It shares the double-notch mechanism with notches at letters M and Z                      |
| Beta β  | LEYJVCNIXWPBQMDRTAKZGFUHOS | -     | A thin, non-stepping extra wheel. It is placed in the fourth (leftmost) slot of the M4 machine to add an extra layer of scrambling before hitting the reflector      |
| Gamma γ | FSOKANUERHMBTIYCWLQPZXVGJD | -     | The alternative thin, non-stepping fourth rotor. It features a different wiring configuration than the Beta rotor and is manually adjusted by the operator           |

Reflectors:

| Name    | Wiring map                  | Description                                                                                                                                                                                                                                                                                                                                     |
|---------|-----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| UKW-A   | AEJMZALYXVBWFCRQUONTSPIKHGD | The earliest standard military reflector used before World War II. It was phased out in the late 1930s to make room for more secure wiring schemes                                                                                                                                                                                              |
| UKW-B   | YRUHQSLDPXNGOKMIEBFZCWVJAT  | The most famous and widely used standard reflector throughout World War II. It provided a solid, reliable scrambling matrix for everyday military communication                                                                                                                                                                                 |
| UKW-C   | FVPJIAOYEDRZXWGCTKUQSBNMHL  | Introduced in the later part of the war (around 1943/1944) to increase security. It had a completely different internal wiring layout compared to UKW-B, forcing codebreakers to change their approach                                                                                                                                          |
| UKW-B-d | ENKQAUYWJICOPBLMDXZVFTHRGS  | A thin (dünn) version designed specifically for the M4. Its internal wiring was completely different from the thick UKW-B. However, when combined with the extra Beta rotor set to position "A", it perfectly mimicked the behavior of the old thick UKW-B. This allowed U-boats to talk backwards-compatibly with older 3-rotor naval stations |
| UKW-C-d | RDOBJNTKVEHMLFCWZAXGYUPFSI  | The narrow equivalent of the C reflector. Just like its brother, it had unique thin internal wiring. When paired with the Gamma rotor in the "A" position, it allowed the machine to act like a 3-rotor Enigma using a thick UKW-C                                                                                                              |

**Example Usage**:
- CLI:
```bash
./c2p2 enigma process --config ./enigma_config.json --input-file ./input --output-file ./output
```
- TUI:
```
add 1 enigma process --config=./enigma_config.json
```

**External References:**
- [Bletchley Park - Wikipedia](https://en.wikipedia.org/wiki/Bletchley_Park)
- [Alan Turing - Wikipedia](https://en.wikipedia.org/wiki/Alan_Turing)
- [Enigma machine - Wikipedia](https://en.wikipedia.org/wiki/Enigma_machine)
- [Cryptanalysis of the Enigma - Wikipedia](https://en.wikipedia.org/wiki/Cryptanalysis_of_the_Enigma)

---
### AES
- **Module Name**: `aes`
- **Actions**: `encrypt`, `decrypt`
- **Parameters**: `--key` (all actions, required), `--cipher` (optional, default: `aes-256-cbc`), `--iv` (optional, default: prepended to output)

This module implements the AES (Advanced Encryption Standard) symmetric encryption algorithm, which is widely used for secure data encryption. The `--key` parameter specifies the encryption key, while the `--cipher` parameter allows you to choose the specific AES cipher mode (e.g., `aes-128-cbc`, `aes-192-cbc`, `aes-256-cbc`). The `--iv` parameter allows you to specify an initialization vector (IV) for certain cipher modes; if not provided, a random IV will be generated.

If `--iv` is not provided during encryption, a random IV is generated and prepended to the encrypted output data. During decryption, if `--iv` is omitted, reads the IV from the beginning of the input payload.

Supported AES ciphers:
Cipher syntax: `aes`+ `-` + `<key size>` + `-` + `<mode>`

| Mode | Ciphers                                     | Key/IV                          | Notes                                                           |
|------|---------------------------------------------|---------------------------------|-----------------------------------------------------------------|
| GCM  | `aes-128-gcm`, `aes-192-gcm`, `aes-256-gcm` | 128/192/256-bit key, 12-byte IV | Recommended. Provides encryption + data integrity (16-byte tag) |
| CBC  | `aes-128-cbc`, `aes-192-cbc`, `aes-256-cbc` | 128/192/256-bit key, 16-byte IV | Legacy standard. Uses PKCS#7 padding. Requires explicit auth    |
| CTR  | `aes-128-ctr`, `aes-192-ctr`, `aes-256-ctr` | 128/192/256-bit key, 16-byte IV | Stream cipher mode. Fast and parallelizable, no padding needed  |
| ECB  | `aes-128-ecb`, `aes-192-ecb`, `aes-256-ecb` | 128/192/256-bit key, No IV      | Insecure. Included for testing purposes only                    | 

**Example Usage**:
- CLI:
```bash
./c2p2 aes encrypt --key "mysecretkey123" --cipher aes-256-cbc --input-file ./input --output-file ./output
./c2p2 aes decrypt --key "mysecretkey123" --cipher aes-256-cbc --input-file ./output --output-file ./decrypted
```
- TUI:
```
add 1 aes encrypt --key="mysecretkey123" --cipher=aes-256-cbc
add 2 aes decrypt --key="mysecretkey123" --cipher=aes-256-cbc
```

**External References:**
- [AES - Wikipedia](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard)
- [Block cipher mode of operation - Wikipedia](https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation)


## Files
Modules: **[Archive](#archive)**, **[Exif](#exif)**

### Archive
- **Module Name**: `archive`
- **Actions**: `compress`, `decompress`
- **Parameters**: `--format` (all actions, optional, type: string, default: `zip`), `--filename` (`compress` action, optional, type: string, default: `file`)

This module allows you to compress and decompress files in various formats. The `--format` parameter specifies the compression format to use

**Formats supported:**

*<small> Pure Archive Formats </small>*

| Format           | Type                         | Default<br/> extension | Notes                                                                                                                                     |
|------------------|------------------------------|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| `zip`            | Archive + Compression        | .zip                   | The universal cross-platform standard                                                                                                     |
| `xar`            | Extensible Archive           | .xar                   | eXtensible Archive format. Uses an XML header for metadata. Popularized by Apple for macOS installer packages (.pkg)                      |
| `ar`             | Traditional Archive          | .ar                    | The classic Unix archiver. Primarily used today to create static libraries (.a files) containing object code                              |
| `ar.svr4`        | System V Release 4 Archive   | .a / .ar               | A specific Unix System V Release 4 variant of the ar format. Handles longer filenames and uses specific padding rules                     |
| `shar`           | Shell Archive                | .shar                  | A legacy Unix archive format. It is literally a plain-text Bourne shell script that extracts itself when executed                         |
| `shar.dump`      | Shar Dump                    | .shar                  | A specialized shar format variant supported by tools like libarchive that leverages uudecode to safely dump binary content                | 

*<small> Pure Compression Formats (Single File Only) </small>*

| Format           | Algorithm          | Default<br/> extension | Notes                                                                                                                                     |
|------------------|--------------------|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| `gz` / `gzip`    | DEFLATE            | .gz                    | The ubiquitous GNU zip standard. Fast and memory-efficient. Used universally for web traffic and Linux assets                             |
| `bz2` / `bzip2`  | Burrows-Wheeler    | .bz2                   | Slower than gzip, but achieves higher compression ratios. Now largely superseded by `xz` and `zstd`                                       |
| `xz`             | LZMA2              | .xz                    | Offers excellent compression ratios, making it the standard for packaging Linux kernels and distros. Slow to compress but fast to extract |
| `zstd`           | Zstandard (FSE)    | .zst / .zstd           | Developed by meta. Offers a balance between high cimpression ratios and fast speeds                                                       |
| `lz4`            | LZ4                | .lz4                   | Focused strictly on raw decompression speed over compression size. Widely used in filesystems and live momery compression                 |
| `lzip`           | LZMA               | .lz                    | A clean, safety-focused implementation of the LZMA algorithm. Includes robust integrity checks for long-term archiving                    |
| `lzma`           | LZMA               | .lzma                  | The original Lempel-Ziv-Markov chain algorithm format. Replaced in modern pipelines by its superior successor, xz                         |
| `lzo`            | LZO                | .lzo                   | Real-time compression format optimizing for extreme decompression speeds with near-zero CPU overhead                                      |
| `z`              | LZW                | .Z                     | The original Unix compress tool format. Now considered legacy and rarely used due to obsolete compression efficiency                      |
| `grz`            | BWT / Schindler    | .grz                   | A niche, high-performance format created by the experimental command-line compressor GRZip                                                |

*<small> Combined Tar/Cpio & Binary-to-Text Encodings </small>*

| Format             | Type               | Equivalent to | Notes                                                                                                   |
|--------------------|--------------------|---------------|---------------------------------------------------------------------------------------------------------|
| `tar.gz` / `tgz`   | Compressed Archive | tar + gzip    | The classic, universal standard for distribution packages across Unix/Linux systems                     |
| `tar.bz2` / `tbz2` | Compressed Archive | tar + bzip2   | Traditional Unix compression method used when smaller archive sizes than gzip were required             |
| `tar.xz` / `txz`   | Compressed Archive | tar + xz      | Modern standard for source code releases due to maximum space savings                                   |
| `tar.zst` / `tzst` | Compressed Archive | tar + zstd    | Rapidly growing standard for package managers (like Arch Linux and Fedora) due to high speed            |
| `tar.lz4` / `tlz4` | Compressed Archive | tar + lz4     | Used in high-throughput systems or log pipelines where backup speed cannot impact CPU cycles            |
| `tar.lz`           | Compressed Archive | tar + lzip    | High-reliability data compression combo preferred by the GNU project for some distributions             |
| `tar.lzma` / `tlz` | Compressed Archive | tar + lzma    | Predecessor to tar.xz. Largely deprecated but still found in older legacy system packages               |
| `tar.lzo`          | Compressed Archive | tar + lzo     | Often used for streaming backups or live container migrations where low latency is critical             |
| `tar.Z`            | Compressed Archive | tar + Z       | The historical Unix compressed archive format. Found on legacy systems from the 1980s and 90s           |
| `cpio.gz`          | Compressed Archive | cpio + gzip   | Standard format for Linux initialization files (initramfs/ initrd) loaded during OS boot routines       |
| `cpio.xz`          | Compressed Archive | cpio + xz     | Highly compressed variant of cpio used to minimize boot image file footprints                           |
| `cpio.zst`         | Compressed Archive | cpio + zstd   | Modern boot image format combining tight storage compression with near-instant extraction at startup    |
| `uu` / `uuencode`  | Bynary to Text     |               | Unix-to-Unix encoding. Translates binary data into safe ASCII characters to safely send files via email |

**Example Usage**:
- CLI:
```bash
./c2p2 archive compress --format zip --filename archive --input-file ./input --output-file ./output
./c2p2 archive decompress --input-file ./archive.zip --output-file ./output
```
- TUI:
```
add 1 archive compress --format=zip --filename=archive
add 2 archive decompress
```

**External References:**
- [Archive file format - Wikipedia](https://en.wikipedia.org/wiki/Archive_file_format)
- [Comparison of archive formats - Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_archive_formats)
- [Data compression - Wikipedia](https://en.wikipedia.org/wiki/Data_compression)

---
### Exif
- **Module Name**: `exif`
- **Actions**: `get`, `remove`, `set`
- **Parameters**: `--key` (`set` action, required, type: string), `--value` (`set` action, required, type: string)

This module allows you to extract, edit and remove EXIF metadata from image files.

**Example Usage**:
- CLI:
```bash
./c2p2 exif get --input-file ./input --output-file ./output
./c2p2 exif remove --input-file ./input --output-file ./output
```
- TUI:
```
add 1 exif get
add 2 exif remove
```

**External References:**
- [Exchangeable image file format - Wikipedia](https://en.wikipedia.org/wiki/Exchangeable_image_file_format)
- [EXIF - Wikipedia](https://en.wikipedia.org/wiki/EXIF)

## Hashing
Modules: **[md](#md)**, **[sha](#sha)**

### MD
- **Module Name**: `md`
- **Actions**: `hash`, `check`
- **Parameters**: `--variant` (all actions, type: integer, default: `5`), `--hash` (`check` action, required, type: string), `--format` (`hash` action, optional, type: string, default: `hex`)

This module allows you to compute and verify message digests using the MD family of hash functions, including MD4 and MD5. The `--variant` parameter specifies which MD variant to use. You can also specify the output format of the hash using the `--format` parameter, which can be set to `hex` or `binary`.

The `check` action returns the input if the provided hash matches the computed hash of the input data, otherwise it returns an error message.

**Example Usage**:
- CLI:
```bash
./c2p2 md hash --variant 5 "Hello World" --format binary
./c2p2 md check --variant 5 "Hello World" --hash "b10a8db164e0754105b7a99be72e3fe5"
```
- TUI:
```
add 1 md hash --variant=5
add 2 md check --variant=5 --hash="b10a8db164e0754105b7a99be72e3fe5"
```

**External References:**
- [MD4 - Wikipedia](https://en.wikipedia.org/wiki/MD4)
- [MD5 - Wikipedia](https://en.wikipedia.org/wiki/MD5)

---
### SHA
- **Module Name**: `sha`
- **Actions**: `hash`, `check`
- **Parameters**: `--variant` (all actions, type: string, default: "sha256"), `--hash` (`check` action, required, type: string), `--format` (all actions, optional, type: string, default: `hex`)

This module allows you to compute and verify message digests using the SHA family of hash functions. The `--variant` parameter specifies which SHA variant to use. You can also specify the output format of the hash using the `--format` parameter, which can be set to `hex` or `binary`.

**Supported SHA variants:**

| SHA variant | Output size         | Block size | Notes                                                                                                                                       |
|-------------|---------------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| `sha1`      | 160 bits / 20 bytes | 512 bits   | Legacy & Insecure. Vulnerable to practical collision attacks. Deprecated for any security-critical applications. Only for testing pourposes |
| `sha224`    | 224 bits / 28 bytes | 512 bits   | Part of the SHA-2 family. A truncated version of SHA-256. Rarely used in modern production environments                                     |
| `sha256`    | 256 bits / 32 bytes | 512 bits   | Current Standard. Highly secure and universally supported. Widely used in TLS, blockchain (Bitcoin), and digital certificates               |
| `sha384`    | 384 bits / 48 bytes | 1024 bits  | The most secure of the SHA-2 family. A truncated version of SHA-512. Frequently used in high-security profiles                              |
| `sha512`    | 512 bits / 64 bytes | 1024 bits  | Part of the SHA-2 family. Extremely secure and often faster than SHA-256 on native 64-bit hardware architectures                            |
| `sha3-256`  | 256 bits / 32 bytes | 1088 bits  | Based on the Keccak sponge construction. Developed as a structurally diverse backup and alternative to SHA-2                                |
| `sha3-512`  | 512 bits / 64 bytes | 576 bits   | The highest security variant of the SHA-3 family. Inherently immune to length extension attacks due to its sponge design                    |


**Example Usage**:
- CLI:
```bash
./c2p2 sha hash --variant=sha256 "Hello World" --format=b
./c2p2 sha check --variant=sha256 "Hello World" --hash="a591a6d40bf420404a011733cfb7b190d62c65bf0bcda32b57b277d9ad9f146e"
./c2p2 sha hash --variant=sha512 --input-file ./input --output-file ./output 
```
- TUI:
```
add 1 sha hash --variant=sha256
add 2 sha check --variant=sha256 --hash="a591a6d40bf420404a011733cfb7b190d62c65bf0bcda32b57b277d9ad9f146e"
add 3 sha hash --variant=sha512 --input-file ./input --output-file ./output 
```

**External References:**
- [SHA - Wikipedia](https://en.wikipedia.org/wiki/Secure_Hash_Algorithms)

## Utils
Modules: **[morse](#morse)**, **[textutils](#textutils)**, **[random](#random)**

### Morse
- **Module Name**: `morse`
- **Actions**: `encode`, `decode`
- **Parameters**: `--audio-output` (`encode`, optional, type: string), `--format` (`encode`, optional, type: string, default: "standard"), `--wpm` (`encode` with `--audio-output`, optional, type: integer, default: 20), `--frequency` (`encode` with `--audio-output`, optional, type: integer, default: 700)

This module allows you to convert text to Morse code and vice versa. It also provides options for audio output and different Morse code styles in encoding mode.

You can format the encoded morse code in different ways:
- **standard**: Uses dots (.) and dashes (-) to represent Morse code symbols, with spaces between letters and slashes (/) between words
- **raw**: Uses bits to represent the code, `1` for dots, `111` for dashes, `0` for intra-character gaps, `000` for inter-character gaps, and `0000000` for inter-word gaps, according to ITU standards
- **pretty**: Uses dots (•) and dashes (–) to represent Morse code symbols, with spaces between letters and slashes (/) between words
- **bitfiled**: Represents the code as 2-bit fields, where `01` is a dot, `11` is a dash, `00` is an intra-character gap, `10` is an inter-word gap (not an international standard)

By specifying the `--audio-output` parameter, every time the Pipeline is run the module generates a WAV audio file of the Morse code (that means that in TUI mode the WAV file will be generated even if you don't send the `run` command). You can also adjust the speed (words per minute) and frequency of the audio output.
This is only available when the `encode` action is used.

**Example Usage**:
- CLI:
```bash
./c2p2 morse encode "Hello World" --format standard --audio-output ./output.wav --wpm 20 --frequency 700
./c2p2 morse decode ".-- . .-.. -.-. --- -- . / - --- / -.-. ..--- .--. ..---"
./c2p2 morse encode --input-file ./input --output-file ./output
```
- TUI:
```
add 1 morse encode --format=standard --audio-output=./output.wav --wpm=20 --frequency=700
add 2 morse decode
```

**External References:**
- [Morse code - Wikipedia](https://en.wikipedia.org/wiki/Morse_code)
- [WAV file format - Wikipedia](https://en.wikipedia.org/wiki/WAV)

---
### Textutils
- **Module Name**: `textutils`
- **Actions**: `transform`
- **Parameters**: *see table below* (every parameter is optional and doesn't have a default value)

| Parameter    | Values                                                        | Description                                                                                                                 |
|--------------|---------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| `--replace`  | `<target>:<replacement>`                                      | Replaces all occurrences of the target string with the specified replacement                                                |
| `--remove`   | `whitespaces`, `punctation`, `digits`, `letters`              | Removes specified character types (whitespace, punctuation marks, digits, or letters) from the text                         |
| `--case`     | `lower`, `upper`, `title`, `swap`, `snake_case`, `kebab-case` | Converts the text casing to the selected format (lowercase, uppercase, title case, swapped case, snake_case, or kebab-case) |
| `--order`    | `reverse`, `sort`, `sort_desc`, `mirror`, `shuffle`           | Reorders characters or lines by reversing, sorting alphabetically, sorting descending, mirroring, or shuffling randomly     |
| `--trim`     | `left`, `right`, `both`                                       | Trims leading, trailing, or both sides of whitespace from the text                                                          |
| `--truncate` | `<positive integer>`                                          | Truncates the text to a maximum specified character length                                                                  |
| `--pad`      | `<positive integer>`                                          | Pads the text with spaces to reach a minimum specified character length                                                     |

This module provides various text processing utilities, allowing you to manipulate and transform text in different ways.

**Example Usage**:
- CLI:
```bash
./c2p2 textutils transform --replace "old:new" --remove whitespaces --case lower
```
- TUI:
```
add 1 textutils transform --replace="old:new" --remove=whitespaces --case lower
```

**External References:**
- [String manipulation - Wikipedia](https://en.wikipedia.org/wiki/String_manipulation)

---
### Random
- **Module Name**: `random`
- **Actions**: `uuid`, `bytes`, `token`
- **Parameters**: `--size` (all actions, optional, type: integer, default: 32), `--charset` (`token` action, optional, type: see below, default: `alphanumeric`), `--seed` (all action, optional, type: integer, default: no)

This module provides utilities for generating random data, including UUIDs, random bytes, and random tokens. The `--size` parameter specifies the size of the generated data in bytes or characters. The `--charset` parameter allows you to specify the character set for token generation:
- `alphanumeric` = "`abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789`"
- `alphabetic` = "`abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ`"
- `numeric` = "`0123456789abcdef`"
- `hex` = "`0123456789`"
- `ASCII` = "` !\"#$%&'()*+,-./0123456789:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\\]^_abcdefghijklmnopqrstuvwxyz{|}~`")
and the `--seed` parameter allows you to set a seed for reproducible random data generation, if no seed is provided a cryptographically output is generated (CSPRNG).

**Example Usage**:
- CLI:
```bash
./c2p2 random uuid --size 16
./c2p2 random token --size 64 --charset alphabetic
```
- TUI:
```
add 1 random uuid --size=16
add 2 random token --size=64 --charset=alphabetic
```

**External References:**
- [Random number generation - Wikipedia](https://en.wikipedia.org/wiki/Random_number_generation)
- [UUID - Wikipedia](https://en.wikipedia.org/wiki/Universally_unique_identifier)
- [Cryptographically secure pseudorandom number generator - Wikipedia](https://en.wikipedia.org/wiki/Cryptographically_secure_pseudorandom_number_generator)


## Workflow
Modules: **[breakpoint](#breakpoint)**, **[check](#check)**, **[copy](#copy)**, **[delay](#delay)**

These modules are intended to be used in pipelines.

### Breakpoint
- **Module Name**: `breakpoint`
- **Actions**: `process`, `gentle`
- **Parameters**: None

This module allows you to introduce breakpoints in your pipeline, stopping the execution from supering the step. The `process` action will stop the execution showing an error, while the `gentle` action will stop it but will show the output of the previous step.

This is useful for debugging and testing your pipelines or for preventing the execution of huge operations from repeatedly running while editing the pipeline or the input field.

**Example Usage**:
- CLI:
In CLI mode, without executing imported pipelines, it's useless.
- TUI:
```
add 1 breakpoint process
add 2 breakpoint gentle
```

**External References:**
- [Breakpoint - Wikipedia](https://en.wikipedia.org/wiki/Breakpoint)

---
### Check
- **Module Name**: `check`
- **Actions**: `is`, `is_not`, `size`, `size_not`
- **Parameters**: `--value` (all actions, required, type: string or integer), `--type` (all actions, required, type: string)

This module performs condition checks on the input data in the pipeline. If the condition succeeds, the input data is passed unchanged to the next module. If the condition fails, the module halts execution with an error message.

Actions:
- `is` / `is_not**`: Compares the input data against `--value`. The `--type` parameter specifies how `--value` is interpreted:
- `size` / `size_not**`: Validates the byte size of the input data against the integer value provided in `--value`. The `--type` parameter defines the logic rule using a prefix mode (`&` for ALL, `|` for ANY) followed by comparison operators (`>`, `<`, `=`, `*` for multiple/modulus):

Parameters:
- `--value`: The value to compare against the input data. For `is` and `is_not`, this can be a string or a path to a file. For `size` and `size_not`, this must be an integer.
- `--type`: For `is` and `is_not` defines the value type (`string` or `path`). For `size` and `size_not`, defines the comparison logic, and it's structured as follows: `<logical operator><comparison operator>`. The logical operator can be `&` (AND -> all comparisons must be true) or `|` (OR -> at least one must be true), and the comparison operator can be `>`, `<`, `=`, or `*` (multiple of).
- 
**Example Usage**:
- CLI:
```bash
./c2p2 check is --value "Hello World" --type string
./c2p2 check size --value 1024 --type "&>"
```
- TUI:
```
add 1 check is --value="Hello World" --type=string
add 2 check size --value=1024 --type=&>
```

**External References:**
* [Assertion (software development) - Wikipedia](https://en.wikipedia.org/wiki/Assertion_(software_development))

---
### Copy
* **Module Name**: `copy`
* **Actions**: `process`
* **Parameters**: `--file` (all actions, required, type: string)

This module asynchronously writes a copy of the incoming pipeline data to the specified file path while passing the input through unchanged to the next step.

**Example Usage**:
- CLI:
```bash
./c2p2 copy process --file ./backup.txt
```
- TUI:
```
add 1 copy process --file=./backup.txt
```

---
### Delay
* **Module Name**: `delay`
* **Actions**: `process`
* **Parameters**: `--ms` (all actions, required, type: non-negative integer)

This module pauses the pipeline execution for a specified duration in milliseconds before passing the input data unchanged to the next step.

**Example Usage**:
- CLI:
```bash
./c2p2 delay process --ms 1000
```
- TUI:
```
add 1 delay process --ms=1000
```