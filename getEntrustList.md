
请求方式：Http Post

编码格式：UTF-8

返回结果格式：JSON

###请求

请求路径：/api/v1/trade/getEntrustList

请求参数：

字段名|描述
---|---
**accessToken**|登录后授权令牌
**requestBody**|由下表参数内容组合成JSON字符串，经AES算法加密获得，AES密钥由平台分配

请求参数内容：

字段名|是否必填|描述
---|---|---
coin|必填|货币类型
pageNo|必填|当前页

完整请求实例：/api/v1/authorize/getToken.do?accessToken=1209312098093487hgdccvnBAA4AEE98C7693B9...&requestBody=64A42B7C8BCA1647DBAA4AEE98C7693B9...


###返回

字段|描述|—
---|---|---
message|返回信息| 
code|返回码|
data|委托交易记录列表|

返回实例

    {
        "message": "success",
        "data": "8fe665836937867868305893966666666c053e9d93b072d6376dbd4f994144974a",
        "code": "1"
    }
