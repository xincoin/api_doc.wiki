##获取用户币种充值地址

请求方式：Http Get

编码格式：UTF-8

返回结果格式：JSON

请求

请求路径：/api/v1/userinfo/getRechargeAddr.do

参数列表：

accessToken用户登录后获取的授权令牌

完整请求实例： /api/v1/userinfo/getRechargeAddr.do?accessToken=66234a20bc59424e897a19fb33568123553e9d93b072d63745634f994144974a

###返回

字段名|描述|—
---|-----|---
**message**|返回信息| 
**code**|返回码| 
**data** |coin|充值币种类型
 |address|充值地址

调用返回实例：

    {
        "code": "1"
        "message": "success",
        "data": [
            {
                "address": "gZd3AQJ7QVTJ7ViQQCDBttDU4sWoDLbnhh",
                "coin": "BTC"
            }
        ],
    }