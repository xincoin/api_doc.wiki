##获取用户信息

请求方式：Http Get 

编码格式：UTF-8

返回结果格式：JSON


###请求

请求路径：/api/v1/userinfo/get.do

参数列表：

accessToken用户登录后获取的授权令牌

完整请求实例：
/api/v1/userinfo/get.do?accessToken=a4234a20bc59424e897a19fb33568123553e9d93b072d63745634f994144974a

###返回

字段名|描述|—
---|-----|---
**message**|返回信息| 
**code**|返回码| 
**data** |userId|用户Id
 |telephone|手机号码
 |email|邮箱
 |registerTime|注册时间
 |lastLoginTime|最后一次登录时间
 |nickName|昵称
 |loginName|登录名称
 |hasRealValidate|是否已实名认证(1-是,0-否)

调用返回实例：

    {
        "message": "success",
        "data": "{\"nickName\":\"13428906647\",\"email\":\"\",\"userId\":\"108\",\"telephone\":\"13428906655\",\"hasRealValidate\":\"1\",\"lastLoginTime\":\"2016-06-18 09:10:54\",\"registerTime\":\"2016-06-18 09:10:54\",\"loginName\":\"13428906655\"}",
        "code": "1"
    }