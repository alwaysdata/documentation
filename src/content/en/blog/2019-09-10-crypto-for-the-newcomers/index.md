---
title: "Crypto for newcomers"
description: "Introduction to encryption"
date: 2019-09-10
authors: ["Matthias Dugué"]
---

Whatever product you develop, *open source* or proprietary, you're rarely its main user. You build tools and
applications for other people. And these users produce a lot of data, often sensitive data. The recent scandals that
involve *Big Data* companies show again that the people who use our products don't know how to protect themselves.

To protect the data that people entrust to us, we have no choice but to rely on encryption policies.
[Whatsapp](https://www.whatsapp.com/security/), [Signal](https://www.signal.org/), [Keybase](https://keybase.io/),
[Nextcloud E2E module](https://nextcloud.com/endtoend/): all of these tools use cryptography natively, at the core of
their code, more or less transparently.

We give more and more talks about IT security and encryption as part of our
[Developer Relations](https://www.alwaysdata.com/en/open-source/) program. We think it's important to talk about it here
too, so that this knowledge doesn't stay within the sometimes small circle of conference audiences. So here is an
introduction to *cryptography from scratch*.

![](https://media.giphy.com/media/5bxBsk0qT5cjK/giphy.gif)

## Did you say "encryption"?

Let's start with a simple reminder: encryption is nothing more than the obfuscation of content. This means that
encrypted content becomes unreadable to anyone who doesn't have the key. Some algorithms work in only one direction:
the encrypted content can't return to its original state. These are checksum algorithms, which are used only for
verification, to guarantee that content wasn't altered. Other algorithms produce content that can be decrypted. They
protect data during transfer or storage.

All of them rely on a common element: the key. Without it, there's no decryption or reliable check of the content,
whatever the encryption technique. The key is the most critical part of any cryptographic operation. It must stay
secret, and it must be strong enough to resist a brute-force attack.

Digital encryption techniques can perform complex operations that nobody can perform by hand. They guarantee the
protection of content. Encryption algorithms rely on complex mathematical problems[^1] to forge strong keys and to
encrypt and decrypt data.

### Fine, how does it work?

*This part contains simple theoretical explanations of how encryption algorithms work. Feel free to skip to the next
section if you're only interested in the implementation :)*

The goal of encryption is to hide content from unwanted eyes. Since the beginning of encryption history, the technique
hasn't changed: it substitutes content. You probably already tried it with a decoder wheel from a magazine or a cereal
box[^2].

![](https://media.giphy.com/media/455jgiG1HYdQ4/giphy.gif)

On this wheel, if you rotate it by three positions, `A` becomes `D`, `B` becomes `E`, and so on. The text
`Hello World!` then becomes `KHOOR ZRUOG!`.

Modern encryption algorithms work the same way, but they're more complex. They apply a cascade of substitutions. They
don't replace characters, but blocks of data[^3], so that encrypted content is harder to break by reverse engineering.

However, these algorithms must start from a given state. This way, attacks on large amounts of data encrypted with the
same process are less likely to find repeated substitution patterns. This *initialization vector* (IV) must be unique.
It ensures that the same encryption operation never gives the same result twice on an identical dataset. But to ensure
that it's unique, you need reliable sources of randomness.

Our computers aren't really unpredictable: their internal design makes them reproduce specific patterns over time. To
avoid this trap, cryptographers created methods that generate random numbers that are strong enough in the
cryptographic sense. These functions are *cryptographically secure pseudorandom number generators* (CSPRNGs).

As you can see, the principles have been simple since the beginning (substitute elements), but their implementation
is far from easy. That's why we never perform cryptographic operations "by hand". We rely on encryption libraries that
cryptographers develop and verify.

### Can you keep a secret?

As we said, the key is the most critical element of the cryptography layer. To guarantee the security of your data,
you must protect this key. Encryption and decryption algorithms fall into two main categories, depending on how they
manage keys.

The first category is **symmetric key** algorithms, such as *AES* or *IDEA*. They use the same key for both encryption
and decryption. They're fast, and they can process large volumes of data at a reasonable performance cost. But you must
send both the encrypted content **and** the key so that a third party can access the content. If someone intercepts
your key during the transfer, your content is no longer protected.

The other category is **public key**, or **asymmetric**, algorithms, such as *RSA*. They work with key pairs. One key
is *public*: it encrypts the data that you want to send to its owner. The other key is *private*: only your recipient
uses it, to decrypt the content. So only the owner of a private key can recover the original data[^4]. However, anyone
(the owner included) can send encrypted content to this private key with the associated public key. These operations
rely on complex mathematical puzzles, which makes them very slow: they don't handle large volumes of data well.

To make things easier and get the best of both worlds, we often use *key wrapping*. We generate a CSPRNG value that
serves as a unique key to encrypt our data symmetrically. Then we encrypt this unique key with the public key of our
recipient. This operation is fast: even a strong key is a relatively small piece of data, so its encryption doesn't
need much effort. We then package both elements—the encrypted unique key and the encrypted content—and we send or
store the result.

## 3, 2, 1, liftoff!

Again, don't try to perform your encryption operations by hand, or to invent your own algorithms. Cryptographers have
worked together for years to build a strong and approved common foundation. Recent abstraction libraries make it easy
to use, so take advantage of them!

### Encryption for everyone: *libsodium*, the cross-platform library

Every programming language has its own cryptography libraries. Using them, however, is sometimes a challenge. They
often require a deep knowledge of theoretical cryptography to choose the right algorithms and their right parameters.
And it's sometimes hard to know what to use, and when.

These tools have another side effect: for each language, a team of cryptographers must maintain, test, and secure them.
This situation is hard to sustain over time, and it can lead to vulnerabilities in the implementations.

One answer to this problem is to pool development efforts on a dedicated library that is independent of the platform
and the language. That's exactly the [libsodium](https://download.libsodium.org/doc/) project! It focuses on usability
for developers, with an excellent abstraction. It solves the problem of choice in an elegant way: it preselects the
right algorithms. You can use it directly in your project, or use its third-party *bindings* to connect it to your
favorite language!

#### Python

To generate a CSPRNG value, use the [secrets](https://docs.python.org/3/library/secrets.html#module-secrets) library,
which generates stronger values than the traditional `os.random()`.

```python
import secrets
secretsGenerator = secrets.SystemRandom()
randomNumber = secretsGenerator.randbelow(50)
```

To encrypt and decrypt content, the [PyNaCl](https://pynacl.readthedocs.io/en/stable/) package is an excellent choice:

```python
import nacl.secret
import nacl.utils
key = nacl.utils.random(nacl.secret.SecretBox.KEY_SIZE)
nonce = nacl.utils.random(nacl.secret.SecretBox.NONCE_SIZE)
secret_box = nacl.secret.SecretBox(key)
encrypted = box.encrypt(data, nonce)
```

#### Ruby

Use [RbNaCl](https://github.com/crypto-rb/rbnacl) to work with the [libsodium](https://download.libsodium.org/doc/)
library in Ruby:

```ruby
key = RbNaCl::Random.random_bytes(RbNaCl::SecretBox.key_bytes)
nonce = RbNaCl::Random.random_bytes(secret_box.nonce_bytes)
secret_box = RbNaCl::SecretBox.new(key)
encrypted = secret_box.encrypt(nonce, data)
```

#### PHP

PHP offers the [libsodium-php](https://github.com/jedisct1/libsodium-php) extension:

```php
$key = sodium_crypto_secretbox_keygen();
$nonce = random_bytes(SODIUM_CRYPTO_SECRETBOX_NONCEBYTES);
$encrypted = sodium_crypto_secretbox($data, $nonce, $key);
```

> **Reminder**
>
> To install the extension from PECL in your alwaysdata account, run the `ad_install_pecl libsodium` command. For more
> information, see [our documentation about how to install PECL
> extensions](/en/docs/web-hosting/languages/php/extensions/#from-pecl).

#### Node.js®

Node.js® natively exposes an excellent cryptography library through its `Crypto` module. However, libsodium is probably
a better choice. You can use [libsodium.js](https://github.com/jedisct1/libsodium.js), which is compiled to
*WebAssembly* from the source code of the main library of the project:

```js
const _sodium = require('libsodium-wrappers')
(async function () {
  await _sodium.ready
  const sodium = _sodium
  let key = sodium.randombutes_buf(sodium.crypto_secretbox_KEYBYTES)
  let nonce = sodium.randombutes_buf(sodium.crypto_secretbox_NONCEBYTES)
  let encrypted = sodium.crypto_secretbox_easy(data, nonce, key)
})()
```

#### Java

Java has the [libsodium-jna](https://github.com/muquit/libsodium-jna) library:

```java
private static String libraryPath = "/usr/local/lib/libsodium.so";
SodiumLibrary.setLibraryPath(libraryPath);
byte[] key = SodiumLibrary.randomBytes(SodiumLibrary.cryptoSecretBoxKeyBytes().intValue());
int nonceBytesLength = SodiumLibrary.cryptoSecretBoxNonceBytes().intValue();
byte[] nonceBytes = SodiumLibrary.randomBytes(nonceBytesLength);
byte[] dataBytes = data.getBytes();
byte[] encrypted = SodiumLibrary.cryptoSecretBoxEasy(dataBytes, nonceBytes, key);
```

### The dark side

The earlier you encrypt data, the better your architecture protects it. That's the principle of **end-to-end**
encryption: cryptographic operations should run in the client. Fortunately, you can use *libsodium* in a mobile client
with [libsodium-jni](https://github.com/joshjdevl/libsodium-jni) for Android, and
[swift-sodium](https://github.com/jedisct1/swift-sodium) for iOS[^5].

The web target remains the problem. *WebCrypto* is a good low-level API, but it's still low level
¯\\*(ツ)*/¯. For daily work, it's unusable, and you need a more efficient tool. Another problem comes from the nature of
*JavaScript* itself: by design, it can't guarantee enough requirements to protect the environment around the
cryptography layer.

Fortunately, here again you have [libsodium.js](https://github.com/jedisct1/libsodium.js)! Using it in the browser is
as easy as this:

```html
<script>
window.sodium = {
  onload (sodium) {
    let key = sodium.randombutes_buf(sodium.crypto_secretbox_KEYBYTES)
    let nonce = sodium.randombutes_buf(sodium.crypto_secretbox_NONCEBYTES)
    let encrypted = sodium.crypto_secretbox_easy(data, nonce, key)
  }
}
</script>
<script src="sodium.js" async=""></script>
```

Note that you'll probably prefer to use it as a module[^6] and bundle it with your build tool, such as *Webpack* or
*Parcel.js*.

Maybe you need an even safer environment. In this case, you can use *Rust* to develop the business code of your
application, and rely on [sodiumoxide](https://github.com/sodiumoxide/sodiumoxide) for the crypto part! The result
compiles very well to *WASM*. It lets you embed your logic code in the browser, and keep *JavaScript* only for
interface tasks.

![](https://media1.giphy.com/media/v1.Y2lkPTc5MGI3NjExbXpicjJxZmM1NmdibzFwZTVnajRwYjdvbWo2bDl0YmV6dmM3eDBpZiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/15BuyagtKucHm/giphy.gif)

## One more thing

Cryptography is a full-time job. Its theoretical side requires strong mathematical skills. This post doesn't cover its
other fields of application, such as the following:

- Exchange and store asymmetric keys.
- Use the Diffie-Hellman algorithm to forge a private symmetric key.
- Sign content to authenticate it.

Again: whatever your task, rely on a cryptographic abstraction library. Never try to design your own algorithms unless
you're an experienced cryptographer.

Whatever you want to protect, always consider the worst possible scenario. No protection is strong enough to stand the
test of time. Always rely on recognized algorithms with high strength standards, such as long *ECC* or *RSA* keys[^7].
Use unique keys. Use *nonces*. Avoid reusing these elements. When someone discovers a vulnerability, always update your
cryptography layer to improve its security. We all make mistakes, but we owe it to our users to fix every problem that
puts them at risk!

For a large server application, consider hardware key management devices. Hardware Security Modules (HSMs) let you
offload cryptographic operations. They let you keep keys outside the file system, so an attack doesn't compromise them.
Thanks to *open source* projects, these modules are now available at affordable prices[^8].

---

We hope that this (not so short) introduction to cryptography shed some light on the topic. To go further, you can
find [a live version on YouTube](https://youtu.be/GffrOf5aIg0) of the related talk that I
([m4dz](https://twitter.com/m4d_z)) give regularly.

We'll also give this talk at [Techorama, Netherlands](https://www.techorama.nl/) and at
[PiterPy, Saint Petersburg](https://piterpy.com/en), with a brand new version!

Are you convinced that cryptography matters in your project? Do you want to use it in your
[alwaysdata hosting plan](https://www.alwaysdata.com/en/offers/)? Ask us for an HSM device on your **dedicated plan**,
and we'll be happy to provide one!

[^1]: Such as *prime numbers* or *elliptic curves*.
[^2]: If you're as old as I am. Otherwise, it was probably from a comic book.
[^3]: For example, blocks of 4096 bytes.
[^4]: Because the owner is the only one who has the key, since it's *private*. Still with me?
[^5]: Apple also recently opened access to its [Cryptokit](https://developer.apple.com/documentation/cryptokit) library, which gives access to cryptographic primitives directly in native Swift code.
[^6]: As with Node.js above.
[^7]: 256-bit *ECC* keys are considered as strong as 3078-bit *RSA* keys.
[^8]: Such as [Nitrokey HSM](https://www.nitrokey.com/files/doc/Nitrokey_HSM_factsheet.pdf) keys.
