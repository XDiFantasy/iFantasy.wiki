## 接口名称：获取指定玩家的VIP等级
## 接口地址：http://host:port/api/v1/activity/vip?userId=1
## 请求方式：GET    
## 描述：
#### 每个玩家都有VIP等级，返回指定玩家的VIP等级。
## 请求参数：
| 参数名 | 参数类型 | 是否必填 | 实例值 | 描述 |
| :-: | :-: | :-: | :-: | :-: |
| userId | int | 是 | 22 | 数据库中表user的id属性 |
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
|正常	|	|0|	1|





