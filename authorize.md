##登录授权

请求方式：Http Post

编码格式：UTF-8

返回结果格式：JSON

###请求

请求路径：/api/mobile/authorize/getToken.do

请求参数：requestBody由以下参数内容组合成JSON字符串，经AES算法加密获得，AES密钥由平台分配

请求参数内容：

字段名|是否必填|描述
---|---|---
appId|必填|由新币网交易平台进行分配
sign|必填|验证签名，加密方法：md5(appId+timestamp+appkey(新币网交易平台分配))
loginName|必填|新币网登录账户
password|必填|密码
timestamp|必填|时间戳格式(yyyyMMddHHmmss)

完整请求实例：/api/mobile/authorize/getToken.do?requestBody=64A42B7C8BCA1647DBAA4AEE98C7693B9......


###返回

字段|描述
---|---
message|返回信息 
code|返回码
data|登录令牌token

返回实例

    {
        "message": "call api success",
        "data": "8fe66583693046e683058939670a24fc053e9d93b072d6376dbd4f994144974a",
        "code": "1"
    }





