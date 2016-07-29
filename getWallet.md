##获取钱包信息

请求方式：Http Get 

编码格式：UTF-8

返回结果格式：JSON


###请求

请求路径：/api/mobile/userinfo/getWallet.do

参数列表：

accessToken用户登录后获取的授权令牌

完整请求实例：
/api/mobile/userinfo/getWallet.do?accessToken=a4234a20bc59424e897a19fb33568123553e9d93b072d6376dbd4f994144974a



###返回

字段名|描述|—
---|-----|---
**message**|返回信息| 
**code**|返回码| 
**data** |coin|币种(包括RMB人民币)
 |total|账户总余额
 |frozen|账户冻结余额


调用返回实例：

    {
    "code": "1",
    "message": "success",
    "data": [
        {
            "total": "35491.2809",
            "coin": "RMB",
            "frozen": "4033.8097"
        },
        {
            "total": "9577.6329",
            "coin": "BTC",
            "frozen": "0.0000"
        }
        ]
    }

