##获取用户币种提现地址

请求方式：Http Get

编码格式：UTF-8

返回结果格式：JSON

请求

请求路径：/api/v1/userinfo/getWithdrawAddr.do

参数列表：

accessToken用户登录后获取的授权令牌

完整请求实例： /api/v1/userinfo/getWithdrawAddr.do?accessToken=a4234a20bc59424e897a19fb33568123553e9d333072d63745634f994144974a

###返回

字段名|描述|—
---|-----|---
**message**|返回信息| 
**code**|返回码| 
**data** |coin|提现币种类型
 |address|提现地址

调用返回实例：

    {
        "message": "success",
        "data": [
            {
                "address": "",
                "coin": "BTC"
            }
        ],
        "code": "1"
    }