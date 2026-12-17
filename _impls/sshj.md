---
title: SSHJ
homepage: https://github.com/hierynomus/sshj
source-repository: https://github.com/hierynomus/sshj
changelog: https://github.com/hierynomus/sshj/releases
license: "[Apache-2.0](https://github.com/hierynomus/sshj/blob/master/LICENSE)"
first-release:
    date: 2010-03-11    # 0.1.0 on Maven Central, net.schmizz:sshj
latest-release:
    version: 0.50.0
    date: 2026-12-09
#changelog: URL
client: yes
server: no
standalone: no
library: client
platforms:
    - macos
    - linux
    - windows
    - android
languages:
    - Java
protocols:
    cipher:
        - chacha20-poly1305@openssh.com
        - aes128-gcm@openssh.com
        - aes256-gcm@openssh.com
        - aes128-ctr
        - aes192-ctr
        - aes256-ctr
        - aes128-cbc
        - aes192-cbc
        - aes256-cbc
        - blowfish-cbc
        - blowfish-ctr
        - cast128-cbc
        - cast128-ctr
        - idea-cbc
        - idea-ctr
        - serpent128-cbc
        - serpent128-ctr
        - serpent192-cbc
        - serpent192-ctr
        - serpent256-cbc
        - serpent256-ctr
        - 3des-cbc
        - 3des-ctr
        - twofish128-cbc
        - twofish128-ctr
        - twofish192-cbc
        - twofish192-ctr
        - twofish256-cbc
        - twofish256-ctr
        - twofish-cbc
        - arcfour
        - arcfour128
        - arcfour256
        - camellia128-ctr
        - camellia192-ctr
        - camellia256-ctr
        - camellia128-cbc
        - camellia192-cbc
        - camellia256-cbc
        - camellia128-ctr@openssh.org
        - camellia192-ctr@openssh.org
        - camellia256-ctr@openssh.org
        - camellia128-cbc@openssh.org
        - camellia192-cbc@openssh.org
        - camellia256-cbc@openssh.org
    compression:
        - none
        - zlib@openssh.com
        - zlib
    hostkey:
        - ssh-ed25519-cert-v01@openssh.com
        - ssh-ed25519
        - sk-ssh-ed25519@openssh.com
        - sk-ecdsa-sha2-nistp256@openssh.com
        - ecdsa-sha2-nistp521-cert-v01@openssh.com
        - ecdsa-sha2-nistp521
        - ecdsa-sha2-nistp384-cert-v01@openssh.com
        - ecdsa-sha2-nistp384
        - ecdsa-sha2-nistp256-cert-v01@openssh.com
        - ecdsa-sha2-nistp256
        - rsa-sha2-512
        - rsa-sha2-256
        - rsa-sha2-512-cert-v01@openssh.com
        - rsa-sha2-256-cert-v01@openssh.com
        - ssh-rsa-cert-v01@openssh.com
        - ssh-dss-cert-v01@openssh.com
        - ssh-rsa
        - ssh-dss
    kex:
        - mlkem768x25519-sha256
        - curve25519-sha256
        - curve25519-sha256@libssh.org
        - ecdh-sha2-nistp256
        - ecdh-sha2-nistp384
        - ecdh-sha2-nistp521
        - diffie-hellman-group-exchange-sha256
        - diffie-hellman-group16-sha512
        - diffie-hellman-group18-sha512
        - diffie-hellman-group14-sha256
        - ext-info-c
        - kex-strict-c-v00@openssh.com
        - kex-strict-s-v00@openssh.com
        - diffie-hellman-group-exchange-sha1
        - diffie-hellman-group1-sha1
        - diffie-hellman-group14-sha1
        - diffie-hellman-group15-sha512
        - diffie-hellman-group17-sha512
        - diffie-hellman-group14-sha256@ssh.com
        - diffie-hellman-group15-sha256
        - diffie-hellman-group15-sha256@ssh.com
        - diffie-hellman-group15-sha384@ssh.com
        - diffie-hellman-group16-sha256
        - diffie-hellman-group16-sha384@ssh.com
        - diffie-hellman-group16-sha512@ssh.com
        - diffie-hellman-group18-sha512@ssh.com
    mac:
        - hmac-sha2-256-etm@openssh.com
        - hmac-sha2-512-etm@openssh.com
        - hmac-sha2-256
        - hmac-sha2-512
        - hmac-sha1
        - hmac-sha1-etm@openssh.com
        - hmac-sha1-96
        - hmac-md5
        - hmac-md5-etm@openssh.com
        - hmac-md5-96
        - hmac-md5-96-etm@openssh.com
        - hmac-ripemd160
        - hmac-ripemd160-etm@openssh.com
        - hmac-ripemd160-96
        - hmac-ripemd160@openssh.com
    userauth:
        - publickey
        - password
        - keyboard-interactive
        - gssapi-with-mic
        - hostbased
    extension:
        - server-sig-algs

disabled-by-default:
    cipher:
        - aes128-cbc
        - aes192-cbc
        - aes256-cbc
        - blowfish-cbc
        - blowfish-ctr
        - cast128-cbc
        - cast128-ctr
        - idea-cbc
        - idea-ctr
        - serpent128-cbc
        - serpent128-ctr
        - serpent192-cbc
        - serpent192-ctr
        - serpent256-cbc
        - serpent256-ctr
        - 3des-cbc
        - 3des-ctr
        - twofish128-cbc
        - twofish128-ctr
        - twofish192-cbc
        - twofish192-ctr
        - twofish256-cbc
        - twofish256-ctr
        - twofish-cbc
        - arcfour
        - arcfour128
        - arcfour256
        - camellia128-ctr
        - camellia192-ctr
        - camellia256-ctr
        - camellia128-cbc
        - camellia192-cbc
        - camellia256-cbc
        - camellia128-ctr@openssh.org
        - camellia192-ctr@openssh.org
        - camellia256-ctr@openssh.org
        - camellia128-cbc@openssh.org
        - camellia192-cbc@openssh.org
        - camellia256-cbc@openssh.org
    compression:
        - zlib@openssh.com
        - zlib
    hostkey:
        - ssh-rsa-cert-v01@openssh.com
        - ssh-dss-cert-v01@openssh.com
        - ssh-rsa
        - ssh-dss
    kex:
        - diffie-hellman-group-exchange-sha1
        - diffie-hellman-group1-sha1
        - diffie-hellman-group14-sha1
        - diffie-hellman-group15-sha512
        - diffie-hellman-group17-sha512
        - diffie-hellman-group14-sha256@ssh.com
        - diffie-hellman-group15-sha256
        - diffie-hellman-group15-sha256@ssh.com
        - diffie-hellman-group15-sha384@ssh.com
        - diffie-hellman-group16-sha256
        - diffie-hellman-group16-sha384@ssh.com
        - diffie-hellman-group16-sha512@ssh.com
        - diffie-hellman-group18-sha512@ssh.com
    mac:
        - hmac-sha1
        - hmac-sha1-etm@openssh.com
        - hmac-sha1-96
        - hmac-md5
        - hmac-md5-etm@openssh.com
        - hmac-md5-96
        - hmac-md5-96-etm@openssh.com
        - hmac-ripemd160
        - hmac-ripemd160-etm@openssh.com
        - hmac-ripemd160-96
        - hmac-ripemd160@openssh.com

first_kex_packet_follows: 0
ident: "SSH-2.0-SSHJ_0.50.0"
---
* Pure Java implementation.
* 2026-12-09: Version 0.50.0 identifies itself on the wire as `SSH-2.0-SSHJ_0.50.0`.
  Recorded with Java 21 and Bouncy Castle on the classpath.
* Since 0.50.0 `new DefaultConfig()` uses the `SecurityProfile.DEFAULT` algorithms shown above.
  `SecurityProfile.LEGACY` also offers the SHA-1, DSA, CBC, RC4, MD5 and other older algorithms
  listed as disabled by default; the Camellia ciphers and zlib compression have to be configured explicitly.
* `mlkem768x25519-sha256` is offered only when the runtime provides ML-KEM-768 (for example through
  Bouncy Castle), and `chacha20-poly1305@openssh.com` only with Bouncy Castle.
* 0.50.0 offers the SHA1-96 encrypt-then-MAC MAC under the misspelled name `hmac-sha1-96@openssh.com`
  (LEGACY only), so it is never negotiated; it is left out above.
