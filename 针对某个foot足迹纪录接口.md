***

**footprint/logger.php**
###### 接口功能
> 纪录你的足迹

###### URL
> [http://120.25.151.196/footprint/footprint/logger.php]

###### 支持格式
> JSON

###### HTTP请求方式
> GET

###### 请求参数
> |参数|必选|类型|说明|
|:-----  |:-------|:---------|-----        |
|footId     |ture    |int    |查看某一榜单上的item的Id     |
|token   |ture    |string    |验证的密钥    |
|initiative  |ture    |boolean    |是否为主动    |
|time    |ture    |int       |在页面停留的时间(毫秒)  |
|tag     |false   |String    |想打的tag，有多个tag已逗号分割 |

###### 返回字段
> |返回字段|字段类型|说明                             |
|:-----   |:------|:-----------------------------   |
|result   |String    |  是否成功   |
|error   |String    | 错误信息 |

###### 接口示例
> 地址：[http://120.25.151.196/footprint/footprint/logger.php]
``` javascript
{
    "result": "success",
}
``` javascript
{
    "result": "fail",
    "error": "参数缺失",
}