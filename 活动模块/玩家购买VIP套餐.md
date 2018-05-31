## 接口名称：玩家购买VIP套餐
## 接口地址：http://host:port/api/v1/activity/vip
## 请求方式：POST    
## 描述：
#### 为指定玩家购买指定VIP套餐
## 请求参数：
| 参数名 | 参数类型 | 是否必填 | 实例值 | 描述 |
| :-: | :-: | :-: | :-: | :-: |
| userId | int | 是 | 22 | 数据库中表user的id属性 |
|vipType	|int	|是	|week	|数据库中表vip_card的type属性|
## 返回数据json字段:
| 字段 | 类型 |
| :-: | :-: |
| error | str |
| state | int |
| result | 空，字典，列表 |
## 返回数据：
| 出现情况 | Error | State | Result |
| :-: | :-: | :-: | :-: |
|玩家不存在	|user does not exist	|-500	|None|
|VIP套餐不存在|	vip type does not exist	|-501	|None|
|玩家余额不足	|low balance|	-600	|None|
|正常	|	|0|	1|
