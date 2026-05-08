---
title: "GetProperty-获取指定时间上的指定合约的合约属性"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=994"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "994"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetProperty-获取指定时间上的指定合约的合约属性

### GetProperty-获取指定时间上的指定合约的合约属性 

```cpp
Bool GetProperty(String symbol, CodePropertyRef prop, TimeStamp time = -1)
```

**说明：**

> 获取指定时间上的指定合约的合约属性。<br>
> v1.3.3.0版本修改。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol | String          | 合约代码 |
| prop   | CodePropertyRef | 合约属性数据 |
| time   | TimeStamp         | 指定时间点，默认当前<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 表示获取成功或失败 |

**示例：**

```cpp
Events
    OnInit()
    {
         CodeProperty cp;
         //获取指定合约的所有合约属性
         Bool ret = GetProperty("rb000.SHFE", cp);
         Print("GetProperty:" + IIFString(ret, "True", "False") + "," + Text(cp));
    }
```
