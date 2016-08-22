## 投入矿机下单

请求方式：Http POST

编码格式：UTF-8

返回结果格式：JSON


###请求

请求路径：/api/v1/basedata/cloudserver/addOrder.do

参数列表：

字段名|是否必填|描述
----|----|----
**serverid** |必填| 云矿机ID
**accessToken** |必填| 用户登录后获取的授权令牌
**total** |必填|投入数量
**tradePassword** |交易密码|经MD5加密后的交易密码,加密方法有新币网提供

完整请求实例：
/api/v1/basedata/cloudserver//addOrder.do?serverid=1&accessToken=12345620bc59424e897a19fb33568123...&total=1000&tradePassword=e897a19fb33568123...


###返回

字段名|描述
---|-----
**message**|返回信息
**code**|返回码
**data** |返回数据

调用返回实例：

    {
        "message": "success",
        "data": "",
        "code": "1"
    }