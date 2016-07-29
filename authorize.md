##登录授权

请求方式：Http Post

编码格式：UTF-8

返回结果格式：JSON

###请求

请求路径：/api/mobile/authorize/getToken.do

请求参数：requestBody-由以下参数内容组合成JSON格式，经AES算法加密获得

请求参数内容：

字段名|是否必填|描述
---|---|---
appId|必填|
sign|必填|
loginName|必填|用户名
password|必填|密码
timestamp|必填|时间戳









