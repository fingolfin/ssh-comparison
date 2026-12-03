---
title: Georgia SoftWorks SSH
homepage: https://www.georgiasoftworks.com/ssh-server-windows
developer: Georgia SoftWorks
license: Proprietary
first-release:
    date: 2004-07   # according to Wikipedia
latest-release:
    version: 8.17.0037
    date: 2026-11-20
changelog: https://www.georgiasoftworks.com/product/ssh-server-windows#downloads

client: yes   # for multiple devices; but do they all support the same?
server: yes
standalone: both
platforms:
    - windows
#library: unknown

# TODO: http://www.georgiasoftworks.com/products/ssh/ssh_authentication_x509v3.php
# TODO: what about http://www.georgiasoftworks.com/security/fips.php ?
# cipher, kex and mac: all algorithms available with FIPS 140-2 disabled, per
# the vendor FAQs (2022) https://www.georgiasoftworks.com/ssh-server-windows/faq
# (specify-ciphers, specify-macs, specify-key-exchange-algorithms).
protocols:
    cipher:
        - chacha20-poly1305@openssh.com
        - aes256-gcm@openssh.com
        - aes128-gcm@openssh.com
        - aes256-ctr
        - aes192-ctr
        - aes128-ctr
        - 3des-ctr
        - aes256-cbc
        - aes192-cbc
        - aes128-cbc
        - 3des-cbc
        - blowfish-cbc
        - rijndael256-cbc
        - rijndael192-cbc
        - rijndael128-cbc
        - rijndael-cbc@lysator.liu.se
        - cast128-cbc
    compression:
        - none
    hostkey:
        - rsa-sha2-512
        - rsa-sha2-256
        - ecdsa-sha2-nistp521
        - ssh-ed25519
        - ssh-rsa
        - ssh-dss
        - x509v3-sign-rsa
        - x509v3-sign-dss
    kex:
        - curve25519-sha256@libssh.org
        - curve25519-sha256
        - diffie-hellman-group-exchange-sha256
        - diffie-hellman-group14-sha256
        - diffie-hellman-group16-sha512
        - diffie-hellman-group18-sha512
        - ecdh-sha2-nistp521
        - ecdh-sha2-nistp384
        - ecdh-sha2-nistp256
        - ext-info-c
        - kex-strict-c-v00@openssh.com
        - kex-strict-s-v00@openssh.com
        - diffie-hellman-group-exchange-sha1
        - diffie-hellman-group14-sha1
        - diffie-hellman-group1-sha1
        - mlkem768x25519-sha256
    mac:
        - hmac-sha2-512-etm@openssh.com
        - hmac-sha2-256-etm@openssh.com
        - hmac-sha2-512
        - hmac-sha2-256
        - hmac-sha1
        - hmac-sha1-96
        - hmac-md5
        - hmac-sha1-etm@openssh.com
    userauth:
        - publickey
        - password
        - gssapi-with-mic
    extension:
        - server-sig-algs
---
* data based on [user's manual](https://www.georgiasoftworks.com/storage/app/media/gsw-doc-download/ssh/SSH2.pdf)
