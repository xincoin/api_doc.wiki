##撤销授权

请求方式：Http Get 

编码格式：UTF-8

返回结果格式：JSON

###请求

请求路径：/api/v1/authorize/destroyToken.do

参数列表：

accessToken用户登录后获取的授权令牌

完整请求实例：
/api/v1/authorize/destroyToken.do?accessToken=613dc63c59b7495fa115144c3b839777053e9d9......

###返回

字段名|描述
---|-----
**message**|返回信息
**code**|返回码
**data** |空字符串


调用返回实例：

    {
        "message": "success",
        "data": "",
        "code": "1"
    }