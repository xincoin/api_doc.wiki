## REST API
### 简介
* 请求过程 [Trade-API-Method](123)
* 代码示例 [Code-Instance](123)
* 错误代码 [Error-Code](123)
* 获取访问密钥 [Create-Access-Key](123)

### REST交易API

* 获取新币网实时价格 [getPrice](Rest_getPrice)
* 获取所有正在进行的委托 get_orders
* 获取委托详情 order_info
* 买入 buy
* 卖出 sell
* 买入(市价单) buy_market
* 卖出(市价单) sell_market
* 取消委托单 cancel_order
* 查询个人最新10条成交订单 get_new_deal_orders
* 根据trade_id查询oder_id get_order_id_by_trade_id
* 提币BTC/LTC withdraw_coin
* 取消提币BTC/LTC cancel_withdraw_coin
* 查询提币BTC/LTC get_withdraw_coin_result
* 账户内转账transfer
* 申请杠杆 loan
* 归还杠杆 repayment
* 查询可申请杠杆额度 get_loan_available
* 查询杠杆列表 get_loans
### REST行情API

* 分时行情图 Interval
* 实时行情图 Candlestick-Chart
* 买卖盘和实时成交数据 Order-Book-and-TAS
## FIX行情交易API（V2）(只支持人民币现货交易)

* 币FIX API简介General
* 会话管理 Session
* 交易接口 Trading Interface
* 行情接口 Market-Data-Interface
* 异常返回消息FIX-v2-Reject
* API参考实例 API-instances
## WebSocket行情API

* 引言 General
* 行情API使用说明 Market-API-introduction
* 数据格式 Data-formats
* API参考实例 API-instances