## Linux `curl` command to send request

The RPC protocol accepts JSON HTTP POST requests.
For example:
```
curl -d '{"action": "rpc_command", "key": "value", ...}' ip_address:port
```

## StateBlock format
A StateBlock contains the following fields and the corresponding type:

```
"pivot": char[64]
"tips": array of char[64]
"trxs": array of char[64]
"sig": char[128]
"hash": char[64]
"pub": char[64]
```

`trxs` are transaction hashes (WIP).
`sig` is the signature (WIP), currently it will return a fake signature, can be ignored.
`pub` is the name of the block proposer.

## rpc_command:
Below, we use an DAG as an example to illustrate the usage of rpc commands:
```         
            / 3
0 - 1 - 2 - 4 --\
            \ 5 -6
```
## Insert DAG Block: insert_dag_block

The following example will create a block (`block hash = 1`, `publisher name = F`) that points to genesis block. Assuming server address 127.0.0.1 and RPC port 7777. 
```
curl -d '{
"action": "insert_dag_block", 
"pivot": "0000000000000000000000000000000000000000000000000000000000000000", 
"hash": "0000000000000000000000000000000000000000000000000000000000000001",
"publisher":"000000000000000000000000000000000000000000000000000000000000000F",   
"tips": []}' 
127.0.0.1:7777
```
Server will return the created block in JSON format:
```
{
    "pivot": "0000000000000000000000000000000000000000000000000000000000000000",
    "tips": "",
    "trxs": "",
    "sig": "77777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777",
    "hash": "0000000000000000000000000000000000000000000000000000000000000001",
    "pub": "000000000000000000000000000000000000000000000000000000000000000F"
}
```
Note: the block may not be inserted to DAG immediately if it pivot or tips are missing. Use the following command to check block existence in DAG. 

## Insert DAG Block with Timestamp: insert_stamped_dag_block
Example: 
```
curl -d '{"action": "insert_stamped_dag_block", 
"pivot": "0000000000000000000000000000000000000000000000000000000000000000", 
"hash": "0000000000000000000000000000000000000000000000000000000000000001", "publisher":"000000000000000000000000000000000000000000000000000000000000000F",
"tips": [], 
"stamp": 1234}' 
127.0.0.1:7777

```

## Get Dag Block: get_dag_block 
Retrieve block content and its creation timestamp in DAG.  
Note: If a block is created by `insert_dag_block` but not yet inserted to DAG (due to unseen pivot or tips), the query will return Genesis block (All zeros). 

Ex.
```
curl -d '{
"action": "get_dag_block", 
"hash":"0000000000000000000000000000000000000000000000000000000000000001"}' 
127.0.0.1:7777
```
returns
```
{
    "pivot": "0000000000000000000000000000000000000000000000000000000000000000",
    "tips": "",
    "trxs": "",
    "sig": "77777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777",
    "hash": "0000000000000000000000000000000000000000000000000000000000000001",
    "pub": "000000000000000000000000000000000000000000000000000000000000000F"
}

time_stamp: 1548997921220766
```
however, following command, 
```
curl -d '{
"action": "get_dag_block", 
"hash":"0000000000000000000000000000000000000000000000000000000000000003"}' 
127.0.0.1:7777
```
returns
```
{
    "pivot": "0000000000000000000000000000000000000000000000000000000000000000",
    "tips": "",
    "trxs": "",
    "sig": "00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
    "hash": "0000000000000000000000000000000000000000000000000000000000000000",
    "pub": "0000000000000000000000000000000000000000000000000000000000000000"
}

time_stamp: 0
```
This is because block hash 2 is unseen yet but is the pivot of block 3. Once block 2 is inserted, you can get the two results:
```
curl -d '{"action": "get_dag_block", 
"hash":"0000000000000000000000000000000000000000000000000000000000000003"}' 
127.0.0.1:7777
```
```
{
    "pivot": "0000000000000000000000000000000000000000000000000000000000000002",
    "tips": "",
    "trxs": "",
    "sig": "77777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777",
    "hash": "0000000000000000000000000000000000000000000000000000000000000003",
    "pub": "000000000000000000000000000000000000000000000000000000000000000F"
}

time_stamp: 1548998053822105
```
```
curl -d '{"action": "get_dag_block", 
"hash":"0000000000000000000000000000000000000000000000000000000000000002"}' 
127.0.0.1:7777
```
```
{
    "pivot": "0000000000000000000000000000000000000000000000000000000000000001",
    "tips": "",
    "trxs": "",
    "sig": "77777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777",
    "hash": "0000000000000000000000000000000000000000000000000000000000000002",
    "pub": "000000000000000000000000000000000000000000000000000000000000000F"
}

time_stamp: 1548998053822044 
```

## Get Dag Block Children: get_dag_block_children
The command requires two fields, query block hash `block` and a timestamp `t`. 
It returns the children of `block` before timestamp `t`. 

Let's query children of block 2 before block 5's time stamp. Before the query, we need to know timestamp of block 5, so , please insert block 4, 5 and 6.
 
For example, insert block 6:
```
curl -d '{
"action": "insert_dag_block", 
"pivot": "0000000000000000000000000000000000000000000000000000000000000004", 
"hash": "0000000000000000000000000000000000000000000000000000000000000006", "publisher":"000000000000000000000000000000000000000000000000000000000000000F", 
"tips": ["0000000000000000000000000000000000000000000000000000000000000005"]}' 
127.0.0.1:7777
``` 
Note: `tips` is array type.

Get timestamp of block 5. 
```
curl -d '{
"action": "get_dag_block", 
"hash":"0000000000000000000000000000000000000000000000000000000000000005"}' 192.168.0.13:7777
...
time_stamp: 1548998787092532
```
Now, get the children of block 2 at `time_stamp = 1548998787092532`

```
curl -d '{
"action": "get_dag_block_children", 
"hash":"0000000000000000000000000000000000000000000000000000000000000002", 
"stamp":1548998787092532}' 
127.0.0.1:7777
```
returns block 3 and 4.
```
0000000000000000000000000000000000000000000000000000000000000003
0000000000000000000000000000000000000000000000000000000000000004
```
if `time_stamp = 1548998787092533` (one time unit after) 
```curl -d '{
"action": "get_dag_block_children", 
"hash":"0000000000000000000000000000000000000000000000000000000000000002", 
"stamp":1548998787092533}' 
127.0.0.1:7777
```
return block 3, 4, 5.
```
0000000000000000000000000000000000000000000000000000000000000003
0000000000000000000000000000000000000000000000000000000000000004
0000000000000000000000000000000000000000000000000000000000000005
```

## Get Dag Block Siblings: get_dag_block_siblings
The command is similar to get_dag_block_children. 
It requires two fields, query block hash `block` and a timestamp `t`. 
It returns the sibling of `block` before timestamp `t`. 

Ex. It queries block 4 siblings before `time_stamp = 1548998787092532` (block 5 creation time)
```
curl -d '{
"action": "get_dag_block_siblings", 
"hash":"0000000000000000000000000000000000000000000000000000000000000004", 
"stamp":1548998787092532}' 
127.0.0.1:7777
```
returns block 3 and 4.
```
0000000000000000000000000000000000000000000000000000000000000003
0000000000000000000000000000000000000000000000000000000000000004
```

## Get Dag Block Tips: get_dag_block_tips
It requires two fields, query block hash `block` and a timestamp `t`. 
It returns the tips of the subtree rooted at `block` before timestamp `t`. 

Ex. 
```
curl -d '{
"action": "get_dag_block_tips", 
"hash":"0000000000000000000000000000000000000000000000000000000000000001", 
"stamp":1548998787092532}' 
127.0.0.1:7777
```
returns 
```
0000000000000000000000000000000000000000000000000000000000000003
0000000000000000000000000000000000000000000000000000000000000004
```

# PBFT / Algorand RPC Calls (Proposed)

## What is handled on the node side:

### 1. Broadcast and receipt/buffering of votes

Vote Definition
```
{ accounthash, sig(blockhash, type, period, step) } 

accounthash = hash of account generating the vote
signature is signed by account generating the vote, and they sign 
the combined message of the blockhash they are voting for, the type of vote ("propose", "cert", "soft", "next"), the period and step
```

### 2. Sortition calculation (requires signing, hashing, account balance)

Signing and Hashing References:
* Algorand's modified libsodium version: https://github.com/algorand/libsodium
* Ilja's work: https://github.com/Taraxa-project/taraxa-tools/tree/master/documentation

Key thing is we need to be able to take the Hash of the signature and get account balance.   Sortition is used to:
 
(a) *Determine if node is a committee member for particular round and step.*  So when votes are received, they need to be validated to be from a valid committee member 

(b) *Select the leader for a round.*   Leader for period p will be the minimum Hash of received valid credentials in period p, step 1.   min H(sig_i(R, "propose", p, 1)).   NOTE: R will be hash of previous round block, or "taraxa" to start.

Reference: https://github.com/Taraxa-project/taraxa-tools/blob/master/documentation/algorand_sortition.py

## Get Votes: get_votes
This method returns all *validated* votes from periods >= period argument supplied. 

Ex. 
```
curl -d '{
"action": "get_votes", 
"period": 1}' 
127.0.0.1:7777
```
returns 
```
{"blockhash": "0000000000000000000000000000000000000000000000000000000000000001", "accounthash" : "0000000000000000000000000000000000000000000000000000000000000001", "type" = "cert", period = 1, step = 2}
{"blockhash": "0000000000000000000000000000000000000000000000000000000000000001", "accounthash" : "0000000000000000000000000000000000000000000000000000000000000002", "type" = "soft", period = 1, step = 1}
{"blockhash": "0000000000000000000000000000000000000000000000000000000000000001", "accounthash" : "0000000000000000000000000000000000000000000000000000000000000003", "type" = "propose", period = 1, step = 2}
```

## Committee Member Sortition: sortition_calc 
This method returns necessary information to check if node is a member of a given round or step. 

Returns the account balance weighted hash, ie.  node's balance x Hash(sig(R, period, step)).   Alternatively could return these individually as {hashofsig = 12334, balance = 12456} if you prefer. 

A node is a member if their account balance weighted hash is <= some threshold.

Note: To reduce RPC calls I think received votes should be filtered by the node to make sure they are from valid committee members.  This means the node must know the current threshold.  So either we can hard code that or have an RPC call for that to be set by the python PBFT code. 

Ex. 
```
curl -d '{
"action": "sortition_calc", 
"period": 1,
"step": 1}' 
127.0.0.1:7777
```
returns 
```
19283
```

## Place Vote: place_vote
This method causes a vote to be generated, stored in the vote buffer (from which get_votes method draws) and for the vote to be broadcast around the P2P network.   The account hash is of course the hash of the node's account so it doesn't need to be sent.

Ex. 
```
curl -d '{
"action": "place_vote", 
"blockhash": "0000000000000000000000000000000000000000000000000000000000000001"
"type": "cert",
"period": 1,
"step": 2}' 
127.0.0.1:7777
```
returns 
```
1
```

