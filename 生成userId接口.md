目录

1. 查询指定项目属性接口

***

**1. 查询指定项目属性**
###### 接口功能
> 获取制定项目的分类信息

###### URL
> [http://120.25.151.196/footprint/user/create.php]

###### 支持格式
> JSON

###### HTTP请求方式
> GET

###### 请求参数
> |参数|必选|类型|说明|
|:-----  |:-------|:-----|-----                               |

###### 返回字段
> |返回字段|字段类型|说明                              |
|:-----   |:------|:-----------------------------   |
|userId   |int    |用户的id   |
|token  |string | 验证的密钥                      |

###### 接口示例
> 地址：[http://www.api.com/index.php?name="可口可乐"&type=1](http://www.api.com/index.php?name="可口可乐"&type=1)
``` javascript
{
    "statue": 0,
    "company": "可口可乐",
    "category": "饮料",
}