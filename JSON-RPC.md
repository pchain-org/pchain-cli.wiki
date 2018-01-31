Here lists the rpc apis pchain supported for cli.

Default url is http://localhost:6969

JSON-RPC methods:

* [tdm_getBlock](#tdm_getBlock)
* [eth_sendValidatorMessage](#eth_sendValidatorMessage)
* [eth_getValidators](#eth_getValidators)
* [eth_getBalance](#eth_getBalance)


***

#### tdm_getBlock

get block information from chain

##### Parameters

1. `blockNumber`, startBlock[,endBlock] - the start block number and end block number; only supply `"startBlock"` means get one block information

```js
params: [
   "10",
]
```

##### Returns

`block info`, string - block information

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"tdm_getBlock","params":["10"],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": "{height:10, hash:ab234908e...}"
}
```


***

#### eth_sendValidatorMessage

Send validator operation to chain


##### Parameters

1. `epoch `, int - epoch number to apply these applications
2. `key`, string - the pubkey of this account who/which applies
3. `power`, int - vote power 
4. `flag`, string - `"join"` or `"withdraw"` or "accept" opertion

```js
params: [
   "100",
   "CDCFA665632DFA1030C09F3473A44745D75F59F20FF477848FACA503C0ACC233",
   "10",
   "join",
]
```

##### Returns

`status`, string - failed or applied

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_sendValidatorMessage","params":["100", "CDCFA665632DFA1030C09F3473A44745D75F59F20FF477848FACA503C0ACC233", "10", "join"],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": "succeed"
}
```

***

#### eth_getValidators

get validator and epoch information from chain; it will also if the validator is a candidate who applied one operation


##### Parameters

1. `address` -  the validator address, value will be [all, address]; when the field is empty, it means `"all"`

```js
params: [
   "7EFF122B94897EA5B0E2A9ABF47B86337FAFEBDC",
]
```

##### Returns

`result`, string - validator information

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_getValidators","params":["7EFF122B94897EA5B0E2A9ABF47B86337FAFEBDC"],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": "..."
}
```


***

#### eth_getBalance

Returns the balance of the account of given address.

##### Parameters

1. `DATA`, 20 Bytes - address to check for balance.

```js
params: [
   '0x407d73d8a49eeb85d32cf465507dd71d507100c1',
]
```

##### Returns

`QUANTITY` - integer of the current balance in p-wei.


##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_getBalance","params":["0x407d73d8a49eeb85d32cf465507dd71d507100c1"],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": "0x0234c8a3397aab58" // 158972490234375000
}
```

