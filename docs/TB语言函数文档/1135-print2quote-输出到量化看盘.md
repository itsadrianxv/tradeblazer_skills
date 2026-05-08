---
title: "Print2Quote-输出到量化看盘"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1135"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1135"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Print2Quote-输出到量化看盘

### Print2Quote-输出到量化看盘 

```cpp
void Print2Quote(String columnName, Numeric value, String rowName = "")
void Print2Quote(String columnName, String value, String rowName = "")
```

**说明：**

> 输出到量化看盘。quant3不推荐使用 ，推荐使用plot对象输出table重定向到量化看盘

**参数：**

| 参数名     | 类型            | 说明 |
| ---------- | --------------- | ---- |
| columnName | String          | 列名 |
| value      | Numeric、String | 结果   |
| rowName    | String          | 行名 |

**返回值：** 无

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        String rowName = "CurrentBar" + Text(CurrentBar);
        Print2Quote("日期时间", DateTimeToString(date + Time), rowName);
        Print2Quote("开盘价格", Open, rowName);
    }
```
