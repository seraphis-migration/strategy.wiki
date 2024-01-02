# ContextualEnoteRecords
## General 
ContextualEnoteRecords are EnoteRecords with context about their origin and their spent status.  
In the context of this documentation the term:
- 'ContextualEnoteRecord' refers to [all possible types](#all-contextualenoterecord-types)  
            (Legacy/Sp)Contextual(Basic/Intermediate/"Full")EnoteRecordV1  
            (Note: word "Full" is omitted)  
<br>

- 'Legacy' refers to pre-seraphis-fork (cryptonote/ringct)
- 'Sp' refers to post-seraphis-fork
<br>

- 'Basic' means enote is identified as owned (Legacy) or possibly owned (Sp, passed view-tag check)
- 'Intermediate' contains some more information in the EnoteRecord (e.g. `amount`, `amount_blinding_factor`)
- '"Full"' means at this stage the EnoteRecord contains all information to be able to spend the enote
<br>  

- Contextual(Basic/Intermediate)EnoteRecords only contain
  - struct EnoteRecord
  - struct OriginContext
- Contextual"Full"EnoteRecords contain the same and additionally:
  - enum SpentStatus

### Source files
`src/seraphis_main/contextual_enote_record_types.h` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/seraphis_main/contextual_enote_record_types.h)\]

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

(Note: there is no variant for (Legacy/Sp)ContextualIntermediateEnoteRecordV1)

<br>

## Correlation between all ContextualEnoteRecords
| ID  | Input | Function | Calls | Output |
|-----|-------|----------|-------|--------|
| 1.1 | tx details | try_find_legacy_enotes_in_tx ¹ | try_view_scan_legacy_enote_v1 | std::list\<LegacyContextualBasicEnoteRecordV1\> |
| 1.2 | enote details | try_view_scan_legacy_enote_v1 ¹ | | LegacyContextualBasicEnoteRecordV1 |
|-|||||
| 2.1 | LegacyContextualBasicEnoteRecordV1 | process_chunk_intermediate_legacy ¹ | update_with_new_intermediate_record_legacy | std::unordered_map\<rct::key, LegacyContextualIntermediateEnoteRecordV1\> |
| 2.2 | LegacyIntermediateEnoteRecordV1 | update_with_new_intermediate_record_legacy ¹ | | std::unordered_map\<rct::key, LegacyContextualIntermediateEnoteRecordV1\> |
|-|||||
| 3.1 | LegacyContextualBasicEnoteRecordV1 | process_chunk_full_legacy ¹ | update_with_new_record_legacy | std::unordered_map<rct::key, LegacyContextualEnoteRecordV1> |
| 3.2 | LegacyContextualIntermediateEnoteRecordV1 | SpEnoteStore::add_record ² | | LegacyContextualEnoteRecordV1 in enote_store |
|-|||||
|-|||||
| 3.3 | LegacyEnoteRecord | update_with_new_record_legacy ¹ | | std::unordered_map\<rct::key, LegacyContextualEnoteRecordV1\> |
| 4.1 | tx details | try_find_sp_enotes_in_tx ¹ | | std::list\<SpContextualBasicEnoteRecordV1\> |
|-|||||
| 5.1 | SpContextualBasicEnoteRecordV1 | process_chunk_intermediate_sp ¹ | update_with_new_intermediate_record_sp | std::unordered_map\<rct::key, SpContextualIntermediateEnoteRecordV1\> |
| 5.2 | chunk_data.basic_records_per_tx | ChunkConsumerMockSpIntermediate::<br>consume_onchain_chunk<br>& consume_nonledger_chunk ³ | | SpContextualIntermediateEnoteRecordV1 in enote_store |
| 5.3 | SpIntermediateEnoteRecordV1 | update_with_new_intermediate_record_sp ¹ | | std::unordered_map\<rct::key, SpContextualIntermediateEnoteRecordV1\> |
|-|||||
| 6.1 | SpContextualBasicEnoteRecordV1 | process_chunk_sp_selfsend_pass<br>& process_chunk_full_sp ¹ | update_with_new_record_sp | std::unordered_map\<crypto::key_image, SpContextualEnoteRecordV1\> |
| 6.2 | chunk_data.basic_records_per_tx | ChunkConsumerMockSp::<br>consume_onchain_chunk & consume_nonledger_chunk ³ | | SpContextualEnoteRecordV1 in enote_store |
| 6.3 | SpEnoteRecord | update_with_new_record_sp ¹ | | std::unordered_map\<crypto::key_image, SpContextualEnoteRecordV1\> |



### Source files
¹ `src/seraphis_main/scan_balance_recovery_utils.cpp` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/seraphis_main/scan_balance_recovery_utils.cpp)\]  
² `src/seraphis_impl/enote_store.cpp` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/seraphis_impl/enote_store.cpp)\]  
³ `src/seraphis_mock/scan_chunk_consumer_mocks.cpp` \[[view](https://github.com/UkoeHB/monero/blob/seraphis_lib/src/seraphis_mock/scan_chunk_consumer_mocks.cpp)\]