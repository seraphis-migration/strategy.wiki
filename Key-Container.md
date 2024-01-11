# Key Container

## Basic concepts

**Chacha20** -> fast and secure stream cipher used to encrypt/decrypt data using an initialization vector (iv) and a 256 bits key (chacha_key).

**cn_slow_hash (cryptonight)** -> used for password hashing because it is resistant to CPU and GPU brute force attacks (memory-hard function). Used to generate the chacha_key.

**encryption in memory** -> all the private keys are encrypted using chacha20 while the program is being executed.

**encryption in file** -> all the private keys are stored encrypted using chacha20 when saved into a file.

## Implementation

### Legacy

#### Load keys from file:

1. load encrypted data with the iv
2. from password use `generate_chacha_key` (which uses cn_slow_hash (cryptonight)) to get a `chacha_key`
3. from `chacha_key` and the iv from file use chacha20 to get unencrypted data.

#### Save keys to file:
1. from password use `generate_chacha_key` (which uses cn_slow_hash (cryptonight)) to get a `chacha_key`
2. from `chacha_key` and a new generated iv, use chacha20 to encrypted data.
3. store the encrypted data and the iv.

#### Encrypt keys in memory:

1. from password use `generate_chacha_key` (which uses cn_slow_hash (cryptonight)) to get a `chacha_key`
2. generate random iv
3. get key stream (another round of generate_chacha_key and chacha20)
4. apply xor_with_key_stream(chacha_key) to all secret keys

#### Decrypt keys in memory:

1. from password use `generate_chacha_key` (which uses cn_slow_hash (cryptonight)) to get a `chacha_key`
2. use saved iv
3. get key stream (another round of generate_chacha_key and chacha20)
4. apply xor_with_key_stream(chacha_key) to all secret keys

### Seraphis

#### Loading/saving keys from/to file in sp: 
Same as in legacy.

#### Encrypt keys in memory:

1. from password use `generate_chacha_key` (which uses cn_slow_hash (cryptonight)) to get a `chacha_key`
2. generate random iv
3. use chacha20 with the chacha_key and the iv to encrypt all keys in memory

#### Decrypt keys in memory:

1. from password use `generate_chacha_key` (which uses cn_slow_hash (cryptonight)) to get a `chacha_key`
2. get stored iv
3. use chacha20 with the chacha_key and the iv to decrypt all keys in memory

back to [Documentation](https://github.com/seraphis-migration/strategy/wiki/Seraphis-Documentation)