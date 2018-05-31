## 接口名称：展示碎片
## 接口地址：http://host:port/api/v1/bag/piecelist
## 请求方式：GET    
## 描述：
#### 展示用户背包中拥有的碎片信息
## 请求参数：
| 参数名 | 参数类型 | 是否必填 | 实例值 | 描述 |
| :-: | :-: | :-: | :-: | :-: |
| user_id | int | 是 | 22 | 数据库中表user的id |

## 返回数据json字段:
| 字段 | 类型 |
| :-: | :-: |
| error | str |
| state | int |
| result | 空，字典，列表 |
## 返回数据：
| 出现情况 | Error | State | Result |
| :-: | :-: | :-: | :-: |
| 没有碎片 | You have no pieces | -301 | null |
| 正常显示 | Piece list | 301 | 碎片信息列表 |


