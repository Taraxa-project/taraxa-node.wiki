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

### Insert Block: insert_dag_block

The following example will create a block (`block hash = 1`, `publisher name = F`) that points to genesis block. Assuming server address 192.168.0.13 and RPC port 7777. 
```
curl -d '{
"action": "insert_dag_block", 
"pivot": "0000000000000000000000000000000000000000000000000000000000000000", 
"hash": "0000000000000000000000000000000000000000000000000000000000000001", "publisher":"000000000000000000000000000000000000000000000000000000000000000F",   
"tips": []}' 
192.168.0.13:7777
```
Server will return the created block in JSON format:
```{
    "pivot": "0000000000000000000000000000000000000000000000000000000000000000",
    "tips": "",
    "trxs": "",
    "sig": "77777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777777",
    "hash": "0000000000000000000000000000000000000000000000000000000000000001",
    "pub": "000000000000000000000000000000000000000000000000000000000000000F"
}
```
Note: the block may not be inserted to DAG immediately if it pivot or tips are missing. Use the following command to check block existence in DAG. 