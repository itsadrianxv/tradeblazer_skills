---
title: "Text-转成字符串文本"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=374"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "374"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Text-转成字符串文本

### Text-转成字符串文本

```cpp
String Text(Numeric value, Integer precision = -1)
String Text(Integer value)
String Text(Tick value)
String Text(Bar value)
String Text(Position value)
String Text(Order value)
String Text(Fill value)
String Text(CodeProperty value)
String Text(Signal value)
String Text(Account value)
String Text(AccountStatus value)
String Text(MarginRate value)
String Text(CommissionRate value)
String Text(OrderRequest value)
```

**说明：**

> 将数值或对象转化为字符串。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| value      | <div style="width:495pt"> Numeric、Integer、Tick、Bar、Position、Order、Fill、CodeProperty、Signal、Account、AccountStatus、MarginRate、CommissionRate、OrderRequest</div> | 需要转化的数值或对象 |
| precision  | Integer | 数值型参数的精度 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 转化后的字符串 |

**示例：**

```cpp
Events
    OnReady()
    {
        Numeric num = 123.456;
        Print("num:" + Text(num));
        Print("num:" + Text(num, 2));
        Print("num:" + Text(num, 4));
    } 
```

**输出：**

> num:123.456<br>
> num:123.46<br>
> num:123.4560
