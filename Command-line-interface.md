
Here are the commands:

## 1, Block related

### 1.1 **block get StartBlock[,EndBlock]**

获取Ethermint共识部分的区块信息

举例:

    pchain-cli block get 1

    pchain-cli block get 1, 10


## 2, Validator related

### 2.1 **validator list [all | address]**

列出当前的Validator

举例:

    pchain-cli validator list //当后面不带参数时，默认参数为all，列出当前所有的validator

    pchain-cli validator list 0x73xxxx23 


### 2.2 **validator candidates**

列出当前申请进行 {加入，更改抵押金，退出} 操作的账号

举例:

    pchain-cli validator candidates


### 2.3 **validator join amount**

申请加入Validator，或者增加amount数量的抵押金

举例:

    pchain-cli validator join 100 


### 2.4 **validator withdraw [all | amount]**

申请退出Validator，或者撤出amount数量的抵押金

举例:

    pchain-cli validator withdraw //当不填参数时，默认撤回所有资金，退出validator身份

    pchain-cli validator withdraw 50

### 2.5 **validator accept address**

接受某个账户对Validator权限的申请

举例:

    pchain-cli validator accept 0x73xxxx23


## 3, Account related

### 3.1 **account getbalance address**

获取账号余额

举例：

    pchain-cli account getbalance 0x73xxxx23
