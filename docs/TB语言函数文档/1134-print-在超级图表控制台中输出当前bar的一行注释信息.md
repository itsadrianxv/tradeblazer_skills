---
title: "Print-在超级图表控制台中输出当前Bar的一行注释信息"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1134"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1134"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Print-在超级图表控制台中输出当前Bar的一行注释信息

### Print-在超级图表控制台中输出当前Bar的一行注释信息 

```cpp
void Print(String strTip)
```

**说明：**

> 在超级图表控制台中输出当前Bar的一行注释信息。

**参数：**

| 参数名 | 类型   | 说明     |
| ------ | ------ | -------- |
| strTip | String | 提示信息 |

**返回值：** 无

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("开盘价格:"+Text(Open));
    }
```
