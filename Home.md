1. 接口名称：获取所有活动主题的列表
接口地址：http://host:port/api/v1/activity/theme
请求方式：
GET
描述：
		获取所有活动主题（球员包）的列表
请求参数：
无
返回数据json字段：
字段	类型
error	str
state	int
result	字典, str
返回数据：
出现情况	Error	State	Result
返回所有活动主题的数组		0	[{"detail": "detail for theme2"，        "id": 4,           "player_one": 1938,           "player_three": 2199,         "player_two": 2037,
"price": 30,
"title": "theme2"}]

2.	接口名称：获取某个活动主题所包含的球员
接口地址：http://host:port/api/v1/activity/theme?themeId=123
请求方式：
GET
描述：
获取某一个指定主题内包含的三名球员的简要信息
请求参数：
参数名	参数类型	是否必填	实例值	描述
themeId	int	是	22	数据库中表theme的id属性
返回数据json格式：
同1中格式
返回数据
出现情况	Error	State	Result
themeId不存在	theme does not exist	-500	None
成功。返回三名球员的信息。		0	[{"age": 33,
"name": "LeBron James",
"price": 3329,
"score": 100},
{"age": 40,
"name": "Manu Ginobili",
"price": 250,
"score": 71},
{
"age": 39,
"name": "Dirk Nowitzki",
"price": 500,
"score": 76}]
3.	接口名称：获取不同VIP套餐的价格
接口地址：http://host:port/api/v1/activity/vip
请求方式：
GET
描述：
VIP卡分为周VIP，月VIP，年VIP和永久VIP，三种套餐的价格不同，
请求参数：
无	
返回数据json格式：
同1中格式
返回数据
出现情况	Error	State	Result
获得各种物品的组合，每次返回5个物品。		0	{  
"month": 39,
"permanent": 3999,
"week": 9,
"year": 399
}

4.	接口名称：获取指定玩家的VIP等级
接口地址：http://host:port/api/v1/activity/vip?userId=1
请求方式：
GET
描述：
每个玩家都有VIP等级，返回指定玩家的VIP等级。
请求参数：
参数名	参数类型	是否必填	实例值	描述
userId	int	是	22	数据库中表user的id属性
返回数据json格式：
同1中格式
返回数据
出现情况	Error	State	Result
玩家存在	user does not exist	-500	None
正常		0	1
5.	接口名称：玩家购买VIP套餐
接口地址：http://host:port/api/v1/activity/vip
请求方式：
POST
描述：
为指定玩家购买指定VIP套餐
请求参数：
参数名	参数类型	是否必填	实例值	描述
userId	int	是	22	数据库中表user的id属性
vipType	Int	是	week	数据库中表vip_card的type属性
返回数据json格式：
同1中格式
返回数据
出现情况	Error	State	Result
玩家不存在	user does not exist	-500	None
VIP套餐不存在	vip type does not exist	-501	None
玩家余额不足	low balance	-600	None
正常		0	None

6.	接口名称：查看所有理财产品
接口地址：http://host:port/api/v1/activity/finance
请求方式：
GET
描述：
  		查看所有的理财产品
请求参数：
无
返回数据json格式：
同1中格式
返回数据
出现情况	Error	State	Result
正常,返回理财产品列表		0	[{"id": 1,
"price": 20,
"rate": 1.2},
{id": 2,
"price": 100,
"rate": 1.5},
{"id": 3,
"price": 999,
"rate": 2}]

7.	接口名称：玩家购买理财产品
接口地址：http://host:port/api/v1/activity/finance
请求方式：
POST
描述：
指定玩家购买指定理财产品
请求参数：
参数名	参数类型	是否必填	实例值	描述
userId	int	是	22	数据库中表user的id属性
financeType	int	是	1	数据库中fund的id属性
返回数据json格式：
同1中格式
返回数据
出现情况	Error	State	Result
玩家不存在	user does not exist	-500	None
理财产品不存在	finance does not exist	-501	None
玩家余额不足	low balance	-600	None
正常		0	None




***
