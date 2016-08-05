##获取转账交易记录

请求方式：Http Post

编码格式：UTF-8

返回结果格式：JSON

###请求

请求路径：/api/v1/trade/getTransportList.do

请求参数：

字段名|描述
---|---
**accessToken**|登录后授权令牌
**requestBody**|由下表参数内容组合成JSON字符串，经AES算法加密获得，AES密钥由平台分配

请求参数内容：

字段名|是否必填|描述
---|---|---
coin|必填|货币类型(大写币种英文字母，如:RMB、BTC)
pageNo|必填|当前页

完整请求实例：/api/v1/authorize/getTransportList.do?accessToken=1209312098093487hgdccvnBAA4AEE98C7693B9...&requestBody=6UUUI89897JJGK647DBAA8WKK922KDF...


###返回

字段|描述|—
---|---|---
message|返回信息| 
code|返回码|
data|委托交易记录列表|
 |total|记录总数
 |dataList|记录数据列表(包含内容请参考下表dataList)
 |pageNo|页码

**dataList:**

字段|描述
---|---
orderNo|交易编号
coin|交易币种
type|交易类型
amount|交易数量
orderTime|交易时间
fee|手续费
status|交易状态
remark1|备注1
remark2|备注2


返回实例

    {
        "message": "success",
        "data": "{"total":2,"dataList":[{"fee":"0.0010","amount":"9.9990","orderNo":"4","status":"交易成功","coin":"BTC","orderTime":"2016-08-03 12:17:31","remark1":"gZ61Jx2CTJL1wBbES2CsDBY4Ynj9FEF8sf","type":"转出BTC","remark2":""},{"fee":"0.0010","amount":"9.9990","orderNo":"3","status":"交易成功","coin":"BTC","orderTime":"2016-08-03 12:14:41","remark1":"gZ61Jx2CTJL1wBbES2CsDBY4Ynj9FEF8sf","type":"转出BTC","remark2":""}],"pageNo":1}",
        "code": "1"
    }