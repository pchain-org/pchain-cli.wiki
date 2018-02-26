Here lists the rpc apis pchain supported for cli.

Default url is http://localhost:6969

JSON-RPC methods:

* [tdm_getBlock](#tdm_getBlock)
* [tdm_sendValidatorMessage](#tdm_sendValidatorMessage)
* [tdm_getValidator](#tdm_getValidator)
* [eth_getBalance](#eth_getBalance)


***

#### tdm_getBlock

get block information from chain

##### Parameters

1. `blockNumber`, int - the block number of which block to get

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

#### tdm_sendValidatorMessage

Send validator operation to chain


##### Parameters

1. `from`, address - the address who triggers the action
2. `epoch `, int - epoch number to apply these applications
3. `power`, int - vote power 
4. `action`, string - `"join"` or `"withdraw"` or `"accept"` or `"reject"` opertion
5. `target`, address - when the `"action"` is `"accept"` opertion, the `"target"` means the validator to be accepted; otherwise this parameter will be ignored.

```js
params: [
   "0x7eff122b94897ea5b0e2a9abf47b86337fafebdc",
   100,
   10,
   "join",
   ""
]
```

##### Returns

`status`, string - failed or applied

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"tdm_sendValidatorMessage","params":["0x7eff122b94897ea5b0e2a9abf47b86337fafebdc", 100, 10, "join", ""],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": "succeed"
}
```

***

#### tdm_getValidator

get validator and epoch information from chain; it will also show whether the validator is a candidate who applied one operation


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
curl -X POST --data '{"jsonrpc":"2.0","method":"tdm_getValidator","params":["7EFF122B94897EA5B0E2A9ABF47B86337FAFEBDC"],"id":1}'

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
2. QUANTITY|TAG - integer block number, or the string "latest", "earliest" or "pending"

```js
params: [
   '0x407d73d8a49eeb85d32cf465507dd71d507100c1',
   100
]
```

##### Returns

`QUANTITY` - integer of the current balance in p-wei.


##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_getBalance","params":["0x407d73d8a49eeb85d32cf465507dd71d507100c1", 100],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": "0x0234c8a3397aab58" // 158972490234375000
}
```

