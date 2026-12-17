---
title: Erlang ssh library
homepage: https://www.erlang.org/doc/apps/ssh/ssh.html
source-repository: https://github.com/erlang/otp
license: "[Apache-2.0](https://github.com/erlang/otp/blob/maint/LICENSE.txt)"
first-release:
    date: 2005-10-25
latest-release:
    version: 6.1 (OTP 29.2)
    date: 2026-12-09
changelog: https://www.erlang.org/doc/apps/ssh/notes.html
client: yes
server: yes
standalone: no
library: both
platforms:
    - macos
    - linux
    - windows
    - other
platforms-other: "FreeBSD, NetBSD, OpenBSD, Solaris"
languages:
    - Erlang
#  SFTP Client + Server, ....
protocols:
    cipher:
        - aes256-ctr                # since version 4.2
        - aes192-ctr                # since version 4.2
        - aes128-ctr
        - aes256-cbc                # since version 4.8.1, disabled by default since 5.3
        - aes192-cbc                # since version 4.8.1, disabled by default since 5.3
        - aes128-cbc                # disabled by default since 5.3
        - aes128-gcm@openssh.com    # since version 4.2
        - aes256-gcm@openssh.com    # since version 4.2
        - AEAD_AES_128_GCM          # since version 4.2, disabled by default
        - AEAD_AES_256_GCM          # since version 4.2, disabled by default
        - 3des-cbc                  # disabled by default since 5.3
        - chacha20-poly1305@openssh.com # since version 4.7.1
    compression:
        - zlib             # disabled by default since 5.5.1
        - zlib@openssh.com
        - none
    hostkey:
        - ecdsa-sha2-nistp256   # since version 4.2
        - ecdsa-sha2-nistp384   # since version 4.2
        - ecdsa-sha2-nistp521   # since version 4.2
        - ssh-ed25519           # since version 4.7.2
        - ssh-ed448             # since version 4.7.2
        - ssh-rsa               # disabled by default since 4.12
        - ssh-dss               # disabled by default since 4.10
        - rsa-sha2-256              # since 4.5
        - rsa-sha2-512              # since 4.5
        - ssh-mldsa-44              # since 6.1, disabled by default
        - ssh-mldsa-65              # since 6.1, disabled by default
        - ssh-mldsa-87              # since 6.1, disabled by default
    kex:
        - ecdh-sha2-nistp256
        - ecdh-sha2-nistp384
        - diffie-hellman-group14-sha1  # disabled by default since 4.10
        - diffie-hellman-group-exchange-sha256
        - diffie-hellman-group-exchange-sha1 # disabled by default since 4.10
        - ecdh-sha2-nistp521
        - diffie-hellman-group1-sha1   # disabled by default since 4.5
        - diffie-hellman-group14-sha256      # since 4.5
        - diffie-hellman-group16-sha512      # since 4.5
        - diffie-hellman-group18-sha512      # since 4.5
        - curve25519-sha256                  # since version 4.7.1
        - curve448-sha512                    # since version 4.7.1
        - curve25519-sha256@libssh.org       # since version 4.7.1
        - mlkem768x25519-sha256              # since version 5.5
        - mlkem768nistp256-sha256            # since version 6.1
        - mlkem1024nistp384-sha384           # since version 6.1
        - ext-info-c                         # since 4.5
        - ext-info-s                         # since 4.5
        - kex-strict-c-v00@openssh.com
        - kex-strict-s-v00@openssh.com
        - kex-strict-c
        - kex-strict-s
    mac:
        - hmac-sha2-256
        - hmac-sha2-512
        - hmac-sha1
        - hmac-sha1-96         # since version 4.8.1, disabled by default
        - AEAD_AES_128_GCM     # since version 4.2, disabled by default
        - AEAD_AES_256_GCM     # since version 4.2, disabled by default
        - hmac-sha2-256-etm@openssh.com # since version 4.10
        - hmac-sha2-512-etm@openssh.com # since version 4.10
        - hmac-sha1-etm@openssh.com     # since version 4.10
    userauth:
        - publickey
        - password
        - keyboard-interactive
    extension:
        - server-sig-algs                   # since 4.5

disabled-by-default:
    cipher:
        - aes256-cbc
        - aes192-cbc
        - aes128-cbc
        - AEAD_AES_128_GCM
        - AEAD_AES_256_GCM
        - 3des-cbc
    compression:
        - zlib
    hostkey:
        - ssh-rsa
        - ssh-dss
    kex:
        - diffie-hellman-group14-sha1
        - diffie-hellman-group-exchange-sha1
        - diffie-hellman-group1-sha1
    mac:
        - hmac-sha1-96
        - AEAD_AES_128_GCM
        - AEAD_AES_256_GCM
---
* Server and client implementation (and library) for the 
  [Erlang](http://www.erlang.org/) programming language.
* Uses OpenSSL crypto library or other libraries with compatible API.
