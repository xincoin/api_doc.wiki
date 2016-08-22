##内部转账

请求方式：Http Post

编码格式：UTF-8

返回结果格式：JSON

###请求

请求路径：/api/v1/trade/addTransfer.do

请求参数：

字段名|描述
---|---
accessToken|登录授权令牌
requestBody|由以下参数内容组合成JSON字符串，经AES算法加密获得，AES密钥由平台分配

请求参数内容：

字段名|是否必填|描述
---|---|---
appId|必填|由新币网交易平台进行分配
sign|必填|验证签名，加密方法：md5(appId+timestamp+appkey(新币网交易平台分配))
targetAddress|必填|收款人地址
amount|必填|交易数量(实际到账会扣除手续费)
tradePassword|必填|md5加密后的交易密码
coin|必填|虚拟币类型(大写英文BTC)
timestamp|必填|时间戳格式(yyyyMMddHHmmss)
randomCode|选填|手机验证码，第一次不需要提交，第二次必须提交


###第一次请求返回

字段|描述
---|---
message|返回信息 
code|返回码
data|验证码发送结果

返回实例

    {
    	"message": "success",
    	"data": "",
    	"code": "1"
    }

###第二次请求返回

字段|描述
---|---
message|返回信息 
code|返回码
data|交易订单号

返回实例

    {
        "message": "success",
        "data": "123",
        "code": "1"
    }