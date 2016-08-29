## 用户已投入矿机列表

请求方式：Http Get 

编码格式：UTF-8

返回结果格式：JSON


###请求

请求路径：/api/v1/cloudserver/getUserServer.do

参数列表：

accessToken用户登录后获取的授权令牌

完整请求实例：
/api/v1/cloudserver/getUserServer.do?accessToken=12345620bc59424e897a19fb3356...

###返回

字段名|描述|—
---|-----|---
**message**|返回信息| 
**code**|返回码| 
**data** |id|投入矿机记录ID
 |createTime|投入日期
 |earnPeriod|已收益天数
 |earnings|收益(挖矿数)
 |effectTime|生效日期
 |expiredTime|到期结算日期
 |lastUpdateTime|最后一次更新日期
 |pid|矿机ID
 |remark|备注
 |remark2|备注2
 |status|状态：1生效  9已结算
 |total|投入数量
 |uid|用户ID

调用返回实例：

    {
        "message": "success",
        "data": [
            {
                "createTime": "2016-08-15",
                "earnPeriod": 5,
                "earnings": 0,
                "effectTime": "2016-08-16",
                "expiredTime": "2016-09-15",
                "id": 17,
                "lastUpdateTime": "2016-08-22",
                "pid": 6,
                "remark": "",
                "remark2": "",
                "status": "1",
                "total": 100,
                "uid": 120
            },
            {
                "createTime": "2016-08-19",
                "earnPeriod": 3,
                "earnings": 0.72,
                "effectTime": "2016-08-20",
                "expiredTime": "2016-09-19",
                "id": 22,
                "lastUpdateTime": "2016-08-22",
                "pid": 5,
                "remark": "",
                "remark2": "",
                "status": "1",
                "total": 888,
                "uid": 120
            }
        ],
        "code": "1"
    }