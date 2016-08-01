## 获取新币网虚拟币实时价格

请求方式：Http Get 

编码格式：UTF-8

返回结果格式：JSON


###请求

请求路径：/api/v1/basedata/getPrice.do

参数列表：

字段名|是否必填|描述
----|----|----
**appId** |必填| 由新币网交易平台进行分配
**timestamp** |必填| 时间戳格式(yyyyMMddHHmmss)
**sign** |必填 |验证签名，加密方法：md5(appId+timestamp+appkey(新币网交易平台分配))

完整请求实例：
/api/v1/basedata/getPrice.do?appId=123456&timestamp=20160729153212&sign=987654321sdas2dAeq123c7cc28473a0


###返回

字段名|描述|—
---|-----|---
**message**|返回信息| 
**code**|返回码| 
**data** |coinName|虚拟币名称
 |latestDealPrize|最新价格
 |higestBuyPrize|最高买入价格
 |lowestSellPrize|最低卖出价格

调用返回实例：

    {
        "message": "success",
        "code": "1",
        "data": [
            {
                "coinName": "BTC",
                "latestDealPrize": "4500",
                "higestBuyPrize": "4601",
                "lowestSellPrize": "4500"
            }
        ]
    }




