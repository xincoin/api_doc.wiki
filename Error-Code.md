##错误代码

所有 API 方法在请求失败或遇到未知错误时会返回JSON格式的相关错误。

**字段名**|**描述**
---|---
code|错误代码
message|错误消息内容

code代码含义：

**code**|**message**|**描述**
---|---|---
1|success|成功
1000|parameters error|参数错误
1001|appId or appKey error|AppId或appKey错误
1002|loginName format error|登录名格式错误
1006|Token error|令牌错误
1007|Token invalid|令牌失效
1008|username or password error|账户或密码错误
1009|user disabled|用户被禁用
1010|send message interval 120s|短信发送频率120秒
1011|message code not match|短信验证码错误
