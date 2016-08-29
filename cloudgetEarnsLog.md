## 用户投入矿机收益日志列表

请求方式：Http POST 

编码格式：UTF-8

返回结果格式：JSON


###请求

请求路径：/api/v1/cloudserver/getEarns.do

字段名|描述
---|---
accessToken|登录授权令牌
requestBody|由以下参数内容组合成JSON字符串，经AES算法加密获得，AES密钥由平台分配

请求参数内容：

字段名|是否必填|描述
----|----|----
**pbid** |必填| 用户投入矿机记录ID(取值用户已投入矿机列表接口id字段)，查询所有投入矿机日志时该值设置为0
**startDate** |必填| 开始日期(日期建议默认查询一个月的记录)
**endDate** |必填| 结束日期
**accessToken** |必填| 用户登录后获取的授权令牌

完整请求实例：
/api/v1/cloudserver/getEarns.do?accessToken=1209312098093487hgdccvnBAA4AEE98C7693B9...&requestBody=39SDJF9ALJ920E984J0A920AA4AEE98C7693B9...

###返回

字段名|描述|—
---|-----|---
**message**|返回信息| 
**code**|返回码| 
**data** |id|矿机收益日志记录ID
 |createTime|收益日期
 |earnings|收益
 |pbid|用户投入矿机记录ID
 |remark|备注
 |remark2|备注2
 |status|状态：默认1，已记录收益
 |uid|用户ID


调用返回实例：

    {
        "message": "success",
        "data": [
            {
                "createTime": "2016-08-18",
                "earnings": 0,
                "id": 53,
                "pbid": 15,
                "remark": "测试云矿机-2016-08-18-收益发放",
                "remark2": "",
                "status": "1",
                "uid": 120
            },
            {
                "createTime": "2016-08-16",
                "earnings": 0,
                "id": 40,
                "pbid": 15,
                "remark": "测试云矿机-2016-08-16-收益发放",
                "remark2": "",
                "status": "1",
                "uid": 120
            }
        ],
        "code": "1"
    }