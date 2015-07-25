***

**footprint/discover.php**
###### 接口功能
> 纪录你的足迹

###### URL
> [http://120.25.151.196/footprint/footprint/discover.php]

###### 支持格式
> JSON

###### HTTP请求方式
> GET

###### 请求参数
> |参数|必选|类型|说明|
|:-----  |:-------|:---------|-----        |
|token   |ture    |string    |验证的密钥    |
|pageNumber |false    |int    |第几个页面   |
|pageSize  |false    |int    |每个页面显示几条，默认为20条|
|tag     |false   |String    |某个标签|

###### 返回字段
> |返回字段|字段类型|说明                             |
|:-----   |:------|:-----------------------------   |
|ok   |int    |  是否成功   |
| data |list<footprint>    |  返回footprint的list格式   |
|error   |String    | 错误信息 |

###### 接口示例
> 地址：[http://120.25.151.196/footprint/footprint/discover.php]
``` javascript
{
	ok: 1,
	data: [
		{
	            "id": 21324234, 
	            "foot": {
	                "id": 12321, 
	                "title": "sdf", 
	                "url": "sdf"
	            }, 
                    "user":{
                     }
	            "initiative": true, 
	            "timestamp": "1437814360"
	        }, 
	        {
	            "id": 21324234, 
	            "foot": {
	                "id": 12321, 
	                "title": "sdf", 
	                "url": "sdf"
	            }, 
                    "user":{
                     }, 
	            "initiative": true, 
	            "timestamp": "1437814360"
	        }
	]
}
``` javascript
{
    "ok": 0,
    "error": "参数缺失",
}