# ContextualEnoteRecords

## General

ContextualEnoteRecords [¹](#source-files) are [EnoteRecords](https://github.com/seraphis-migration/strategy/wiki/EnoteRecords) with context about their origin and their spent status.  
In the context of this documentation the term:
- **'ContextualEnoteRecord'** refers to [all possible types](#all-contextualenoterecord-types)  
            (Legacy/Sp)Contextual(Basic/Intermediate/"Full")EnoteRecordV1  
            (Note: word "Full" is omitted)  
- **'Legacy'** refers to pre-seraphis-fork (cryptonote/ringct)
- **'Sp'** refers to post-seraphis-fork
- **'Basic'** means the EnoteVariant in the EnoteRecord is identified as owned (Legacy: view-key scanned) or possibly owned (Sp: passed view-tag check)
- **'Intermediate'** means the EnoteRecord contains some more information (`amount`, `amount_blinding_factor` and `enote_view_extension`/`input_context` (Legacy/Sp))  
    (Sp: jamtis non-selfsend enote type only)
- **'"Full"'** means the EnoteRecord contains all information (Legacy: view-key scanned + key-image computed; Sp: fully view-scanned with a jamtis view-balance key)

### Content

|| Legacy | Sp |
|-|-|-|
|Basic|struct LegacyBasicEnoteRecord [²](#source-files)<br>struct LegacyEnoteOriginContext [¹](#source-files)|struct SpBasicEnoteRecordV1 [²](#source-files)<br>struct SpEnoteOriginContextV1 [¹](#source-files)|
|Intermediate|struct LegacyIntermediateEnoteRecord [²](#source-files)<br>struct LegacyEnoteOriginContext [¹](#source-files)|struct SpIntermediateEnoteRecordV1 [²](#source-files)<br>struct SpEnoteOriginContextV1 [¹](#source-files)|
|"Full"|struct LegacyEnoteRecord [²](#source-files)<br>struct LegacyEnoteOriginContext [¹](#source-files)<br>struct SpEnoteSpentContextV1 [¹](#source-files)|struct SpEnoteRecordV1 [²](#source-files)<br>struct SpEnoteOriginContextV1 [¹](#source-files)<br>struct SpEnoteSpentContextV1 [¹](#source-files)|

<br>

## All ContextualEnoteRecord Types

1. LegacyContextualBasicEnoteRecordV1
2. LegacyContextualIntermediateEnoteRecordV1
3. LegacyContextualEnoteRecordV1
4. SpContextualBasicEnoteRecordV1
5. SpContextualIntermediateEnoteRecordV1
6. SpContextualEnoteRecordV1

<br>

## All ContextualEnoteRecord-Variants

`using ContextualBasicRecordVariant = tools::variant<LegacyContextualBasicEnoteRecordV1, SpContextualBasicEnoteRecordV1>;`  
`using ContextualRecordVariant = tools::variant<LegacyContextualEnoteRecordV1, SpContextualEnoteRecordV1>;`  

(Note: there is no variant for (Legacy/Sp)Contextual**Intermediate**EnoteRecordV1)

<br>

## Correlation between all ContextualEnoteRecords

| ID  | Input | Function | Calls | Output |
|-----|-------|----------|-------|--------|
| 1.1 | tx details | try_find_legacy_enotes_in_tx [³](#source-files) | try_view_scan_legacy_enote_v1 | std::list\<LegacyContextualBasicEnoteRecordV1\> |
| 1.2 | enote details | try_view_scan_legacy_enote_v1 [³](#source-files) | | LegacyContextualBasicEnoteRecordV1 |
|-|||||
| 2.1 | LegacyContextualBasicEnoteRecordV1 | process_chunk_intermediate_legacy [³](#source-files) | update_with_new_intermediate_record_legacy | std::unordered_map\<rct::key, LegacyContextualIntermediateEnoteRecordV1\> |
| 2.2 | LegacyIntermediateEnoteRecordV1 | update_with_new_intermediate_record_legacy [³](#source-files) | | std::unordered_map\<rct::key, LegacyContextualIntermediateEnoteRecordV1\> |
|-|||||
| 3.1 | LegacyContextualBasicEnoteRecordV1 | process_chunk_full_legacy [³](#source-files) | update_with_new_record_legacy | std::unordered_map<rct::key, LegacyContextualEnoteRecordV1> |
| 3.2 | LegacyContextualIntermediateEnoteRecordV1 | SpEnoteStore::add_record [⁴](#source-files) | | LegacyContextualEnoteRecordV1 in enote_store |
|-|||||
|-|||||
| 3.3 | LegacyEnoteRecord | update_with_new_record_legacy [³](#source-files) | | std::unordered_map\<rct::key, LegacyContextualEnoteRecordV1\> |
| 4.1 | tx details | try_find_sp_enotes_in_tx [³](#source-files) | | std::list\<SpContextualBasicEnoteRecordV1\> |
|-|||||
| 5.1 | SpContextualBasicEnoteRecordV1 | process_chunk_intermediate_sp [³](#source-files) | update_with_new_intermediate_record_sp | std::unordered_map\<rct::key, SpContextualIntermediateEnoteRecordV1\> |
| 5.2 | chunk_data.basic_records_per_tx | ChunkConsumerMockSpIntermediate::<br>consume_onchain_chunk<br>& consume_nonledger_chunk [⁵](#source-files) | | SpContextualIntermediateEnoteRecordV1 in enote_store |
| 5.3 | SpIntermediateEnoteRecordV1 | update_with_new_intermediate_record_sp [³](#source-files) | | std::unordered_map\<rct::key, SpContextualIntermediateEnoteRecordV1\> |
|-|||||
| 6.1 | SpContextualBasicEnoteRecordV1 | process_chunk_sp_selfsend_pass<br>& process_chunk_full_sp [³](#source-files) | update_with_new_record_sp | std::unordered_map\<crypto::key_image, SpContextualEnoteRecordV1\> |
| 6.2 | chunk_data.basic_records_per_tx | ChunkConsumerMockSp::<br>consume_onchain_chunk & consume_nonledger_chunk [⁵](#source-files) | | SpContextualEnoteRecordV1 in enote_store |
| 6.3 | SpEnoteRecord | update_with_new_record_sp [³](#source-files) | | std::unordered_map\<crypto::key_image, SpContextualEnoteRecordV1\> |

<br>

## Source files

¹ `src/seraphis_main/contextual_enote_record_types.h` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/seraphis_main/contextual_enote_record_types.h)\]  
² `src/seraphis_main/enote_record_types.h` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/seraphis_main/enote_record_types.h)\]  
³ `src/seraphis_main/scan_balance_recovery_utils.cpp` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/seraphis_main/scan_balance_recovery_utils.cpp)\]  
⁴ `src/seraphis_impl/enote_store.cpp` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/seraphis_impl/enote_store.cpp)\]  
⁵ `src/seraphis_mock/scan_chunk_consumer_mocks.cpp` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/seraphis_mock/scan_chunk_consumer_mocks.cpp)\]

<br>

back to [Documentation](https://github.com/seraphis-migration/strategy/wiki/Seraphis-Documentation)