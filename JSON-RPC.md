Here lists the rpc apis pchain supported for cli.

Default url is http://localhost:6969

JSON-RPC methods:

* [tdm_getBlock](#tdm_getblock)
* [tdm_getCurrentEpochNumber](#tdm_getcurrentepochnumber)
* [tdm_getEpoch](#tdm_getepoch)
* [tdm_sendValidatorMessage](#tdm_sendvalidatormessage)
* [tdm_getUnconfirmedValidatorsOperation](#tdm_getunconfirmedvalidatorsoperation)
* [tdm_getConfirmedValidatorsOperation](#tdm_getconfirmedvalidatorsoperation)
* [tdm_getValidator](#tdm_getvalidator)
* [chain_createChildChain](#chain_createchildchain)
* [eth_getBalance](#eth_getbalance)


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

#### tdm_getCurrentEpochNumber

get current epoch number from chain

##### Parameters

none

##### Returns

`epochNumber`, int - current epoch number

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"tdm_getCurrentEpochNumber","params":[],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": "{epochNumber: 1}"
}
```


***

#### tdm_getEpoch

get current epoch from chain

##### Parameters

1. `number`, int - epoch number to retrieve detail about

```js
params: [
   "1",
]
```

##### Returns

`result`, string - detail of the specific epoch, such as validators, start block, end block, reward per block

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"tdm_getEpoch","params":[1],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": "{"epoch": {"RS": {},"Number": 0,"RewardPerBlock": 0,...}}"
}
```

***

#### tdm_sendValidatorMessage

Send validator operation to chain


##### Parameters

1. `from`, address - the address who triggers the action
2. `epoch `, int - epoch number to apply these applications
3. `power`, int - vote power 
4. `action`, string - `"join"` or `"withdraw"` or `"accept"` or `"reject"` opertion. 

`"join"` means put `"power"` amount of balance to be locked to be a validator, `"withdraw"` means withdraw `"power"` amount from locked asset to balance. `"accept"` means one validator accept one account's `"join"` or `"withdraw"` operation

if `"withdraw"` operation has been accept, the locked asset will be freed 2 epoches after the applied epoch

5. `hash`, tx hash - when the `"action"` is `"accept"` opertion, the `"hash"` means the tx-hash with which validator send the `"join"` or `"withdraw"` application; otherwise this parameter will be ignored.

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

#### tdm_getUnconfirmedValidatorsOperation

get unconfirmed validation operation from chain

##### Parameters

none

##### Returns

`result`, string - all unconfirmed validator operations

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"tdm_getUnconfirmedValidatorsOperation","params":[],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": "{[validator:{}...]}"
}
```

***

#### tdm_getConfirmedValidatorsOperation

get confirmed(voted) validator operations in specific epoch from chain.

##### Parameters

1. `epoch`, int - the epoch number which the validator operation applies for

```js
params: [
   "1",
]
```

##### Returns

`result`, string - all confirmed validator operations in the specific epoch

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"tdm_getConfirmedValidatorsOperation","params":[1],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": "{[validator:{}...]}"
}
```

***

#### tdm_getValidator

get validator information in specific epoch from chain


##### Parameters

1. `address` -  the validator address
2. `epoch`, int - the validator information of the specific epoch

```js
params: [
   "7EFF122B94897EA5B0E2A9ABF47B86337FAFEBDC",
   "1",
]
```

##### Returns

`result`, string - validator information, such as power, pubkey 

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"tdm_getValidator","params":["7EFF122B94897EA5B0E2A9ABF47B86337FAFEBDC", 1],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": "..."
}
```


***

#### chain_createChildChain

create one child chain


##### Parameters

1. `from`, address - the address who triggers the action
2. `chainId`, string - chain id 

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

`hash`, string - the transaction hash

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"chain_createChildChain","params":["0x670969eedf9e3e046a6d6af141e9e7480d59ef9c","child1"],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": "0xadef13..."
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

