---
title: "ExitSize-获得平仓次数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=888"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "888"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ExitSize-获得平仓次数

### ExitSize-获得平仓次数  

```cpp
Integer ExitSize()
```

**说明：**

> 获得平仓次数。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 获得平仓次数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("ExitSize:" + Text(ExitSize()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
