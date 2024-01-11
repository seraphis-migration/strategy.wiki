# Enotes

## General

Enotes (electronic banknotes) are the "constructs that carry XMR within transactions" (more on the name [here](https://github.com/seraphis-migration/wallet3/issues/1)). The common denominator for all the different enote-types is, they have an `onetime_address` and either an `amount` (coinbase) or `amount_commitment` (regular).  
In the context of this documentation the term:
- *Enote* refers to [all possible types](#all-enote-types)  
    (Legacy/Sp("Regular"/Coinbase))Enote(V1/V2/V3/V4/V5)  
    (Note: word "Regular" is omitted)  
- *Legacy* refers to pre-seraphis-fork (cryptonote/ringct)
- *Sp* refers to post-seraphis-fork
- *"Regular"* refers to a normal transaction
- *Coinbase* refers to a miner transaction
- *V1-V5* is the enote's version number

### Content

|| Legacy [¹](#fn1) |
|-|-|
|**V1**|rct::key[²](#fn2) onetime_address<br>rct::xmr_amount[²](#fn2) amount|
|**V2**|rct::key onetime_address<br>rct::key amount_commitment<br>rct::key encoded_amount_blinding_factor<br>rct::key encoded_amount|
|**V3**|rct::key onetime_address<br>rct::key amount_commitment<br>jamtis::encoded_amount_t[³](#fn3) encoded_amount|
|**V4**|rct::key onetime_address<br>rct::xmr_amount amount<br>crypto::view_tag[⁴](#fn4) view_tag|
|**V5**|rct::key onetime_address<br>rct::key amount_commitment<br>jamtis::encoded_amount_t encoded_amount<br>crypto::view_tag view_tag|

|| Sp [⁵](#fn5) | SpCoinbase [⁵](#fn5) |
|-|-|-|
|**V1**|SpEnoteCore[⁶](#fn6) core<br>jamtis::encrypted_address_tag_t[³](#fn3) addr_tag_enc<br>jamtis::view_tag_t[³](#fn3) view_tag|SpCoinbaseEnoteCore[⁶](#fn6) core<br>jamtis::encrypted_address_tag_t addr_tag_enc<br>jamtis::encoded_amount_t encoded_amount<br>jamtis::view_tag_t view_tag|

<br>

## All Enote Types

1. LegacyEnoteV1
2. LegacyEnoteV2
3. LegacyEnoteV3
4. LegacyEnoteV4
5. LegacyEnoteV5
6. SpEnoteV1
7. SpCoinbaseEnoteV1

<br>

## Source files

<a name="fn1">¹</a> `src/seraphis_core/legacy_enote_types.h` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/seraphis_core/legacy_enote_types.h)\]  
<a name="fn2">²</a> `src/ringct/rctTypes.h` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/ringct/rctTypes.h)\]  
<a name="fn3">³</a> `src/seraphis_core/jamtis_support_types.h` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/seraphis_core/jamtis_support_types.h)\]  
<a name="fn4">⁴</a> `src/crypto/crypto.h` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/crypto/crypto.h)\]  
<a name="fn5">⁵</a> `src/seraphis_main/tx_component_types.h` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/seraphis_main/tx_component_types.h)\]  
<a name="fn6">⁶</a> `src/seraphis_core/sp_core_types.h` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/seraphis_core/sp_core_types.h)\]  

<br>

back to [Documentation](https://github.com/seraphis-migration/strategy/wiki/Seraphis-Documentation)