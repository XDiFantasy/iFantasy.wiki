## 接口名称：获取不同VIP套餐的价格
## 接口地址：http://host:port/api/v1/activity/vip
## 请求方式：GET    
## 描述：
#### VIP卡分为周VIP，月VIP，年VIP和永久VIP，三种套餐的价格不同
## 请求参数：无
## 返回数据json字段:
| 字段 | 类型 |
| :-: | :-: |
| error | str |
| state | int |
| result | 空，字典，列表 |
## 返回数据：
| 出现情况 | Error | State | Result |
| :-: | :-: | :-: | :-: |
|获得各种物品的组合，每次返回5个物品。|		|0|	{  
"month": 39,
"permanent": 3999,
"week": 9,
"year": 399
}|




