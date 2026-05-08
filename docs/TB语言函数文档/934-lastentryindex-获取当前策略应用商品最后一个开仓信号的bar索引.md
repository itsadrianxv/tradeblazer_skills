---
title: "LastEntryIndex-获取当前策略应用商品最后一个开仓信号的Bar索引"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=934"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "934"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# LastEntryIndex-获取当前策略应用商品最后一个开仓信号的Bar索引

### LastEntryIndex-获取当前策略应用商品最后一个开仓信号的Bar索引  

```cpp
Integer LastEntryIndex()
```

**变更记录：**

| 版本 | 操作 | 说明 |
| ---- | ---- | ---- |
| TBQuantV1.3.5.4 | 添加 ||
| 智大领峰V1.0.0.0 | 添加 ||

**说明：**

> 最后一个开仓信号的Bar索引，未交易过返回无效值。 

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 最后一个开仓信号的Bar索引，若没有信号，返回整型<a href="/helper?product_id=999&search=无效值&type=search" target=_blank>无效值</a>InvalidInteger |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount-1]
        {
            Print(Symbol + ",LastEntryIndex:" + Text(LastEntryIndex()));
        }
    }
```
