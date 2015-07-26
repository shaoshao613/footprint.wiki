***

**footprint/remove.php**
###### 接口功能
> 删除某条footprint纪录

###### URL
> [http://120.25.151.196/footprint/footprint/remove.php]

###### 支持格式
> JSON

###### HTTP请求方式
> GET

###### 请求参数
> |参数|必选|类型|说明|
|:-----  |:-------|:---------|-----        |
|token   |ture    |string    |验证的密钥    |
|footprintId |true  |int     |要删除的footprintId  |

###### 返回字段
> |返回字段|字段类型|说明                             |
|:-----   |:------|:-----------------------------   |
|ok   |int    |  是否成功   |
| data |list<footprint>    |  返回footprint的list格式   |
|error   |String    | 错误信息 |

###### 接口示例
> 地址：[http://120.25.151.196/footprint/footprint/remove.php]
``` javascript
{
    "ok": 1, 
}
``` javascript
{
    "ok": 0,
    "error": "参数缺失",//没有权限
}