## 手机验证码登录授权

请求方式：Http Post

编码格式：UTF-8

返回结果格式：JSON

###请求

请求路径：/api/v1/authorize/getToken2.do

请求参数：requestBody由以下参数内容组合成JSON字符串，经AES算法加密获得，AES密钥由平台分配

请求参数内容：

字段名|是否必填|描述
---|---|---
appId|必填|由新币网交易平台进行分配
sign|必填|验证签名，加密方法：md5(appId+timestamp+appkey(新币网交易平台分配))
loginName|必填|新币网登录账户
timestamp|必填|时间戳格式(yyyyMMddHHmmss)
randomCode|选填|手机验证码，第一次不需要提交，第二次必须提交

完整请求实例：/api/v1/authorize/getToken2.do?requestBody=129E970548C58F71F0971C21555555F2F355BB668839FFE4768A......


###第一次请求返回

字段|描述
---|---
message|返回信息 
code|返回码
data|验证码发送结果

返回实例

    {
    	"message": "success",
    	"data": "message send success",
    	"code": "1"
    }

###第二次请求返回

字段|描述
---|---
message|返回信息 
code|返回码
data|登录令牌token2

返回实例

    {
        "message": "success",
        "data": "a7edcd6c1378466685af84c17a676609053e9d93b072d6376dbd4f994144974a",
        "code": "1"
    }