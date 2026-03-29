# Aircrack-ng Development Guide

## Cursor Cloud specific instructions

### Overview
Aircrack-ng is a C/C++ 802.11 WEP and WPA/WPA2-PSK key cracking and wireless network auditing suite. It builds with GNU Make (no autotools/CMake). See `README.md` for full build documentation.

### Build
This codebase targets OpenSSL but the bundled OpenSSL APIs (HMAC_CTX stack allocation, AES_encrypt, etc.) were removed/made opaque in OpenSSL 3.0. The environment ships OpenSSL 3.x, so **you must build with `gcrypt=true`** to use libgcrypt instead. GCC 10+ also defaults to `-fno-common`, which breaks the old header-defined globals, so **`-fcommon` is required**.

Build all features:
```
CFLAGS="-g -W -Wall -O3 -fcommon" make sqlite=true experimental=true pcre=true gcrypt=true
```

Clean build:
```
make clean
```

### Test
```
CFLAGS="-g -W -Wall -O3 -fcommon" make sqlite=true experimental=true pcre=true gcrypt=true check
```
This runs:
- WPA/WEP cracking tests in `src/` (aircrack-ng, airdecap-ng, airolib-ng)
- Crypto unit tests in `test/cryptounittest/`
- Hex string parsing tests in `test/`

### Quick demo (hello-world)
Crack a WPA key from a test capture:
```
./src/aircrack-ng -w test/password.lst -a 2 -e test test/wpa.cap
```
Expected output: `KEY FOUND! [ biscotte ]`

### System dependencies (apt)
The update script installs these. If they're missing:
```
sudo apt-get install -y libssl-dev libnl-3-dev libnl-genl-3-dev libsqlite3-dev libpcre3-dev libpcap-dev libgcrypt20-dev zlib1g-dev
```

### Key gotchas
- The `trap SIGINT` warnings in test shell scripts are harmless (bash vs dash compatibility).
- OpenSSL-based build (`gcrypt=false`, the default) will fail to compile on OpenSSL 3.x — always use `gcrypt=true`.
- There is no `configure` script or autotools — the build system is plain Makefiles with `common.mak`.
- The `autocfg` script auto-detects CPU SIMD features and writes `common.cfg`.
