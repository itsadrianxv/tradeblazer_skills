---
title: "Print2Quote-批量输出到量化看盘"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1136"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1136"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Print2Quote-批量输出到量化看盘

### Print2Quote-批量输出到量化看盘 

```cpp
void Print2Quote(Array<String> columnNames, Array<Numeric> value, String rowName = “”)
void Print2Quote(Array<String> columnNames, Array<String> value, String rowName = “”)
```

**说明：**

> 批量输出到量化看盘。quant3不推荐使用 ，推荐使用plot对象输出table重定向到量化看盘

**参数：**

| 参数名      | 类型                          | 说明     |
| ----------- | ----------------------------- | -------- |
| columnNames | Array&lt;string&gt;                 | 多组列名 |
| value       | Array&lt;Numeric&gt;、Array&lt;string&gt; | 多组值   |
| rowName     | String                        | 行名     |

**返回值：** 无

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Array<String> strVals;
        ArrayPushBack(strVals,DateToString(date));
        ArrayPushBack(strVals,TimeToString(Time));
        Array<Numeric> numVals;
        ArrayPushBack(numVals,Open);
        ArrayPushBack(numVals,High);
        ArrayPushBack(numVals,Low);
        ArrayPushBack(numVals,Close);
        String rowName = "CurrentBar" + Text(CurrentBar);
        Print2Quote(["日期", "时间"], strVals, rowName);
        Print2Quote(["开盘价","最高价","最低价","收盘价"], numVals, rowName);
    }
```
