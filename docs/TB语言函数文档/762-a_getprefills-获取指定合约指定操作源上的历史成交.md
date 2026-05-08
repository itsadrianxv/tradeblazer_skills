---
title: "A_GetPreFills-获取指定合约指定操作源上的历史成交"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=762"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "762"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_GetPreFills-获取指定合约指定操作源上的历史成交

### 18.3 A_GetPreFills-获取指定合约指定操作源上的历史成交

```
Bool A_GetPreFills(String symbol, FillArrayRef fills, TimeStamp beginDateTime = 0, TimeStamp EndDateTime = 0, String createSource = "", Integer accountIndex = 0, Integer dataSource = 1)
```

**说明：**

> 获取指定合约指定操作源上的历史成交。<br>
> v1.3.3.0版本修改。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol | String | 合约代码 |
| fills  | FillArrayRef | 成交单 |
| beginDateTime | TimeStamp | 查询开始[时间](#48.14 TimeStamp-毫秒时间) |
| EndDateTime | TimeStamp | 查询结束[时间](#48.14 TimeStamp-毫秒时间)，默认为0，即使用当前时间作为结束时间 |
| createSource | String | 操作源，默认为空，即所有操作源 |
| accountIndex | Integer | 账户下标索引 |
| dataSource | Integer | 数据来源：1-本地记录，2-保监中心，3-模拟柜台 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示获取成功，False表示获取失败 |

**示例：**

```
Events
    OnReady()
    {
        Integer i;
        For i = 0 To A_AccountCount - 1
        {
            Range[0:DataCount - 1]
            {
                Print(A_AccountID(i) + "," + Symbol + ",A_GetPreFills:");
                Array<Fill> fills;
                //获取指定合约指定操作源上的历史成交
                Bool ret = A_GetPreFills(Symbol, fills, 0, 0, "", i);
                Print(IIFString(ret, "True", "False") + "," + TextArray(fills));
            }
        }
    }
```
