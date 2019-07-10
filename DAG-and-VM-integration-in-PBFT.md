## 1. Propose PBFT pivot block
@CCL 1.1 Get the last DAG block hash and put into PBFT pivot block
```
   std::vector<std::string> ghost;
   full_node->getGhostPath(Dag::GENESIS, ghost);
   blk_hash_t dag_block_hash(ghost.back());
```

## 2. The PBFT pivot block finalized
@CCL 2.1 get DAG blocks order:
```
   FullNode::std::pair<uint64_t, std::shared_ptr<vec_blk_t>> getDagBlockOrder(blk_hash_t const &anchor);
```   
2.2 update DAG blocks order array and DAG blocks table

## 3. Propose concurrent schedule block
@CCL 3.1 get transactions overlap table from DAG
```
   FullNode::  std::pair<uint64_t, std::shared_ptr<vec_blk_t>> getDagBlockOrder(blk_hash_t const &anchor);
   std::shared_ptr<std::vector<std::pair<blk_hash_t, vector<bool>>> getTransactionOverlapTable(std::shared_ptr<vec_blk_t> ordered_dag_blocks)
```

@Oleh L 3.2 VM create transactions schedule
    Interface:
```
    std::vector<std::vector<uint>> creatTrxSchedule(std::shared_ptr<std::vector<std::pair<blk_hash_t, vector<bool>>> trx_overlap_table);

    Input: 
    blk_hash_t is the DAG block hash
    vector<bool> is the transactions validation list
    For example: trx_overlap_table[0] means the first block, blk_hash_t is the first block hash. If vector<bool> = [false, true] means there are 2 transactions inside the block, the fist trx is invalid and the second trx is valid.

    Output:
    std::vector<std::vector<uint>>: list of lists transactions modes
    enum class TrxStatus : uint8_t { invalid, sequential, parallel };
```

    So far we used full_node.hpp:  std::shared_ptr<TrxSchedule> createMockTrxSchedule(std::shared_ptr<vec_blk_t> blk_order);
    You can use it as reference 

## 4. Concurrent schedule finalized
   @CCL 4.1 update DAG blocks period
```
   void setDagBlockOrder(blk_hash_t const &anchor, uint64_t period);
```

   @Oleh L 4.2 execute schedule block
```
   std::vector<std::pair<addr_t, bal_t>> executeScheduleBlock(TrxSchedule const& schedule)
   input: TrxSchedule, include a list of blocks which contain transactions, structure is in pbft_chain.hpp
   output: A list of modified accounts(not all accounts), with pair<addr_t, bal_t>
```
   So far we used full_node.hpp: bool executeScheduleBlock(ScheduleBlock const& sche_blk, std::unordered_map<addr_t, bal_t>& sortition_account_balance_table);
   I will modify PBFT when you done