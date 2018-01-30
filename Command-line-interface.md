
Here are the commands:

## 1, Block related

### 1.1 **block get StartBlock[,EndBlock]**

Example:

pchain-cli block get 1

pchain-cli block get 1, 10


## 2, Validator related

### 2.1 **validator list [all | address]**

Example:

pchain-cli validator list //当后面不带参数时，默认参数为all，列出当前所有的validator

pchain-cli validator list 0x73xxxx23 


### 2.2 **validator candidates**

Example:

pchain-cli validator candidates


### 2.3 **validator join amount**

Example:

pchain-cli validator join 100 


### 2.4 **validator withdraw [all | quantity]**

Example:

pchain-cli validator withdraw //当不填参数时，默认撤回所有资金，退出validator身份

pchain-cli validator withdraw 50

### 2.5 **validator accept address**

Example:

pchain-cli validator accept 0x73xxxx23

