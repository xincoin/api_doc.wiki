# REST API
## 简介
* 请求过程  [Trade-API-Method]
* 代码示例  [Code-Instance](Code-Instance)
* 错误代码  [Error-Code](Error-Code)
* 获取访问密钥  [Create-Access-Key]

## API
###授权
* 登录授权  [getToken](getToken)
* 手机验证码登录授权  [getToken2](getToken2)
* 撤销授权  [destroyToken](destroyToken)

###获取基本信息
* 获取新币网实时价格  [getPrice](getPrice)
* 获取用户基本信息  [getUserInfo](getUserInfo)
* 获取钱包信息  [getWallet](getWallet)
* 获取币种充值地址  [getRechargeAddr](getRechargeAddr)
* 获取币种提现地址  [getWithdrawAddr](getWithdrawAddr)

###获取交易记录
* 获取委托交易记录  [getEntrustList](getEntrustList)
* 获取人民币充值提现交易记录  [getPaymentList](getPaymentList)
* 获取虚拟币充值提现记录  [getVirtualTradeList](getVirtualTradeList)
* 获取转账交易记录  [getTransportList](getTransportList)

###交易接口
* 内部转账  [addTransfer](addTransfer)
