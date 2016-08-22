## 简介
* 代码示例  [Code-Instance](Code-Instance)
* 错误代码  [Error-Code](Error-Code)

## API
###授权
* 登录授权  [getToken](getToken)
* 手机验证码登录授权  [getToken2](getToken2)
* 撤销授权  [destroyToken](destroyToken)

###获取基本信息
* 获取新币网实时价格  [getPrice](getPrice)
* 获取用户基本信息  [getUserInfo](getUserInfo)
* 获取用户钱包信息  [getWallet](getWallet)
* 获取用户币种充值地址  [getRechargeAddr](getRechargeAddr)
* 获取用户币种提现地址  [getWithdrawAddr](getWithdrawAddr)

###交易接口
* 获取用户委托交易记录  [getEntrustList](getEntrustList)
* 获取用户人民币充值提现交易记录  [getPaymentList](getPaymentList)
* 获取用户虚拟币充值提现交易记录  [getVirtualTradeList](getVirtualTradeList)
* 获取用户转账交易记录  [getTransportList](getTransportList)
* 内部转账  [addTransfer](addTransfer)

###云矿机接口
* 获取云矿机列表  [cloudServerList](cloudServerList)
* 投入矿机订单预览  [cloudprepareOrder](cloudprepareOrder)
* 投入矿机下单  [cloudaddOrder](cloudaddOrder)
* 用户已投入矿机列表[cloudgetUserServer](cloudgetUserServer)
* 矿机收益日志  [cloudgetEarnsLog](cloudgetEarnsLog)