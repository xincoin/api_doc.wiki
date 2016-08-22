##投入矿机订单预览 

请求方式：Http POST

编码格式：UTF-8

返回结果格式：JSON


###请求

请求路径：/api/v1/basedata/cloudserver/prepareOrder.do

参数列表：

字段名|是否必填|描述
----|----|----
**serverid** |必填| 云矿机ID
**accessToken** |必填| 用户登录后获取的授权令牌

完整请求实例：
/api/v1/basedata/cloudserver/prepareOrder.do?serverid=1&accessToken=12345620bc59424e897a19fb33568123....


###返回

字段名|描述|—
---|-----|---
**message**|返回信息| 
**code**|返回码| 
**data** |dailyEarns|万份年化日收益公式
 |createTime|投入日期
 |sumEarns|万份到期总收益公式
 |effectTime|生效日期
 |expiredTime|到期日期
 |hasBuyCount|已投入购买量

调用返回实例：

    {
        "message": "success",
        "data": "{"createTime":"2016-08-22","dailyEarns":"0.01 / 365 * 1 * 10000 = 0.27","sumEarns":"0.01 / 365 * 30 * 10000 = 8.22","expiredTime":"2016-09-22","effectTime":"2016-08-23","hasBuyCount":300}",
        "code": "1"
    }