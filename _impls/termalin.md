---
title: Termalin
homepage: https://termal.in
license: Proprietary
first-release:
    no-later-than: 2026-08-06    # v0.1.28, the earliest on the GitHub releases page
latest-release:
    version: 0.1.57
    date: 2026-12-22
changelog: https://github.com/termalinapp/termalin/releases
client: yes
server: no
platforms:
    - macos
    - linux
    - windows
    - android
    - ios

protocols:
    cipher:
        - chacha20-poly1305@openssh.com
        - aes256-gcm@openssh.com
        - aes256-ctr
        - aes192-ctr
        - aes128-ctr
    compression:
        - none
        - zlib
        - zlib@openssh.com
    hostkey:
        - ssh-ed25519
        - ecdsa-sha2-nistp256
        - ecdsa-sha2-nistp384
        - ecdsa-sha2-nistp521
        - rsa-sha2-512
        - rsa-sha2-256
        - ssh-rsa
    kex:
        - mlkem768x25519-sha256
        - curve25519-sha256
        - curve25519-sha256@libssh.org
        - diffie-hellman-group-exchange-sha256
        - diffie-hellman-group18-sha512
        - diffie-hellman-group17-sha512
        - diffie-hellman-group16-sha512
        - diffie-hellman-group15-sha512
        - diffie-hellman-group14-sha256
        - ext-info-c
        - kex-strict-c-v00@openssh.com
        - kex-strict-s-v00@openssh.com
    mac:
        - hmac-sha2-512-etm@openssh.com
        - hmac-sha2-256-etm@openssh.com
        - hmac-sha2-512
        - hmac-sha2-256
    userauth:   # from the source
        - publickey
        - password
    extension:
        - server-sig-algs
first_kex_packet_follows: 0
ident: "SSH-2.0-russh_0.65.1"
based-on: "[Russh](/impls/russh.html)"
---
* Client for macOS, Linux, Windows, Android, iOS and iPadOS.
* 2026-12-24: Version 0.1.57 identifies itself on the wire as `SSH-2.0-russh_0.65.1`
* Lists are in the order the client offers them by default.
