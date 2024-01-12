# EnoteRecords

## General

EnoteRecords [¹](#fn1) are records of [Enotes](https://github.com/seraphis-migration/strategy/wiki/Enotes) owned by some wallet.  
In the context of this documentation the term:
- *EnoteRecord* refers to [all possible types](#all-enoterecord-types)  
    (Legacy/Sp)(Basic/Intermediate/"Full")EnoteRecord(V1)  
    (Note: word "Full" is omitted; V1 suffix only for Sp)  
- *Legacy* refers to pre-seraphis-fork (cryptonote/ringct)
- *Sp* refers to post-seraphis-fork
- *Basic* means the EnoteVariant is identified as owned (Legacy: view-key scanned) or possibly owned (Sp: passed view-tag check)
- *Intermediate* means the EnoteRecord contains some more information (`amount`, `amount_blinding_factor` and `enote_view_extension`/`input_context` (Legacy/Sp))  
    (Sp: jamtis non-selfsend enote type only)
- *"Full"* means the EnoteRecord contains all information (Legacy: view-key scanned + key-image computed; Sp: fully view-scanned with a jamtis view-balance key)

### Content

(non-standard types only)

|| Legacy | Sp |
|-|-|-|
|**Basic**|struct LegacyEnoteVariant [²](#fn2)<br>struct rct::key [³](#fn3)<br>struct cryptonote::subaddress_index [⁴](#fn4)|struct SpEnoteVariant [⁶](#fn6)<br>struct crypto::x25519_pubkey [⁷](#fn7)<br>struct rct::key [³](#fn3)<br>struct jamtis::address_tag_t [⁸](#fn8)|
|**Intermediate**|struct LegacyEnoteVariant [²](#fn2)<br>struct rct::key [³](#fn3)<br>crypto::secret_key[*](#secret_key) [⁵](#fn5)<br>typedef uint64_t rct::xmr_amount [³](#fn3)<br>struct cryptonote::subaddress_index [⁴](#fn4)|struct SpEnoteVariant [⁶](#fn6)<br>struct crypto::x25519_pubkey [⁷](#fn7)<br>struct rct::key [³](#fn3)<br>typedef uint64_t rct::xmr_amount [³](#fn3)<br>crypto::secret_key[*](#secret_key) [⁵](#fn5)<br>struct jamtis::address_tag_t [⁸](#fn8)|
|**"Full"**|struct LegacyEnoteVariant [²](#fn2)<br>struct rct::key [³](#fn3)<br>crypto::secret_key[*](#secret_key) [⁵](#fn5)<br>typedef uint64_t rct::xmr_amount [³](#fn3)<br>struct crypto::key_image [⁵](#fn5)<br>struct cryptonote::subaddress_index [⁴](#fn4)|struct SpEnoteVariant [⁶](#fn6)<br>struct crypto::x25519_pubkey [⁷](#fn7)<br>struct rct::key [³](#fn3)<br>typedef uint64_t rct::xmr_amount [³](#fn3)<br>crypto::secret_key[*](#secret_key) [⁵](#fn5)<br>struct crypto::key_image [⁵](#fn5)<br>struct jamtis::address_tag_t [⁸](#fn8)<br>enum jamtis::JamtisEnoteType [⁸](#fn8)|

<a name="secret_key">*</a>
>using crypto::secret_key = epee::mlocked[⁹](#fn9)<tools::scrubbed[¹⁰](#fn10)<ec_scalar>>;  
>struct ec_scalar { char data[32]; }; [⁵](#fn5)

<br>

## All EnoteRecord Types

1. LegacyBasicEnoteRecord
2. LegacyIntermediateEnoteRecord
3. LegacyEnoteRecord
4. SpBasicEnoteRecordV1
5. SpIntermediateEnoteRecordV1
6. SpEnoteRecordV1

<br>

## Source files

<a name="fn1">¹</a> `src/seraphis_main/enote_record_types.h` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/seraphis_main/enote_record_types.h)\]  
<a name="fn2">²</a> `src/seraphis_core/legacy_enote_types.h` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/seraphis_core/legacy_enote_types.h)\]  
<a name="fn3">³</a> `src/ringct/rctTypes.h` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/ringct/rctTypes.h)\]  
<a name="fn4">⁴</a> `src/cryptonote_basic/subaddress_index.h` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/cryptonote_basic/subaddress_index.h)\]  
<a name="fn5">⁵</a> `src/crypto/crypto.h` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/crypto/crypto.h)\]  
<a name="fn6">⁶</a> `src/seraphis_main/tx_component_types.h` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/seraphis_main/tx_component_types.h)\]  
<a name="fn7">⁷</a> `src/crypto/x25519.h` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/crypto/x25519.h)\]  
<a name="fn8">⁸</a> `src/seraphis_core/jamtis_support_types.h` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/seraphis_core/jamtis_support_types.h)\]  
<a name="fn9">⁹</a> `contrib/epee/include/mlocker.h` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/contrib/epee/include/mlocker.h)\]  
<a name="fn10">¹⁰</a> `contrib/epee/include/memwipe.h` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/contrib/epee/include/memwipe.h)\]  

<br>

back to [Documentation](https://github.com/seraphis-migration/strategy/wiki/Seraphis-Documentation)