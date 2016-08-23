## 获取云矿机列表

请求方式：Http Get 

编码格式：UTF-8

返回结果格式：JSON


###请求

请求路径：/api/v1/basedata/cloudserver/list.do

参数列表：

字段名|是否必填|描述
----|----|----
**appId** |必填| 由新币网交易平台进行分配
**timestamp** |必填| 时间戳格式(yyyyMMddHHmmss)
**sign** |必填 |验证签名，加密方法：md5(appId+timestamp+appkey(新币网交易平台分配))

完整请求实例：
/api/v1/basedata/cloudserver/list.do?appId=123456&timestamp=20160729153212&sign=987654321sdas2dAeq123c7cc28473a0


###返回

字段名|描述|—
---|-----|---
**message**|返回信息| 
**code**|返回码| 
**data** |attentionRate|关注热度
 |createAmount|发行量
 |createTime|发行时间
 |desctiprtion|矿机描述
 |fvid|虚拟币ID
 |id|矿机ID
 |name|矿机名称
 |languageType|语言类型默认1
 |lastUpdateTime|最后更新时间
 |leastLimit|起购数量
 |leftAmount|矿机剩余量
 |period|矿机周期
 |productRate|年化扩矿收益率
 |remark|备注
 |singlelimit|单人限购数量
 |status|状态

调用返回实例：

    {
        "message": "success",
        "data": [
            {
                "attentionRate": 20,
                "createAmount": 100,
                "createTime": "2016-08-12",
                "desctiprtion": "",
                "fvid": 1,
                "id": 4,
                "languageType": 1,
                "lastUpdateTime": "2016-08-12",
                "leastLimit": 1,
                "leftAmount": 0,
                "name": "222",
                "period": 30,
                "productRate": 10,
                "remark": "",
                "singlelimit": 100,
                "status": 1
            },
            {
                "attentionRate": 20,
                "createAmount": 1000000,
                "createTime": "2016-08-12",
                "desctiprtion": "",
                "fvid": 1,
                "id": 5,
                "languageType": 1,
                "lastUpdateTime": "2016-08-12",
                "leastLimit": 100,
                "leftAmount": 987512,
                "name": "333",
                "period": 30,
                "productRate": 10,
                "remark": "",
                "singlelimit": 100000,
                "status": 1
            }
        ],
        "code": "1"
    }




