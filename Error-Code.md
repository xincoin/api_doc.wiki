##错误代码

所有 API 方法在请求失败或遇到未知错误时会返回JSON格式的相关错误。

**字段名**|**描述**
---|---
code|错误代码
message|错误消息内容

code代码含义：

**code**|**message**|**描述**
---|---|---
**成功返回码**| |
1|success|成功
**参数错误基本错误返回码**| |
1000|parameters error|参数错误
1001|appId or appKey error|AppId或appKey错误
1002|decrypt error|内容解密错误
**用户错误返回码**| |
1100|loginName format error|登录名格式错误
1101|username or password error|账户或密码错误
1102|user disabled|用户被禁用
1103|user unbind telephone|用户被禁用
**短信验证错误返回码**| |
1201"|send message interval 120s|短信发送频率120秒
1202"|message code not match|验证码不匹配
**Token错误码**| |
1900|Token error|令牌错误
1901|Token invalid|令牌失效