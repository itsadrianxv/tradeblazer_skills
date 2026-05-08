---
title: "Compare-数值比较"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=594"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "594"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Compare-数值比较

### Compare-数值比较

```cpp
Integer Compare(Numeric d0,Numeric d1, Integer precision = 6)
```

**说明：**

> 返回数值指定精度比较结果。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| d0        | Numeric | 比较数值1 |
| d1        | Numeric | 比较数值2 |
| precision | Integer | 精度，默认值为6，值小于等于0为无效精度，使用默认精度比较，最大支持精度到小数点后9位 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 数值指定精度比较结果，结果为0，表示指定精度内数值相等；为1，表示指定精度内d0大于d1；为-1，表示指定精度内d0小于d1 |

**示例：**

```cpp
Events
    OnInit()
    {
        //数值指定精度比较
        Print("Compare:" + Text(Compare(123.456, 123.4567, 4)));
        Print("Compare:" + Text(Compare(123.456, 123.4567, 3)));
        Print("Compare:" + Text(Compare(123.456, 123.4567, 2)));
        Print("Compare:" + Text(Compare(123.456789, 123.456788, 0)));
        Print("Compare:" + Text(Compare(123.456788, 124.456789, -1)));
    }
```

**输出：**

> Compare:-1<br>
> Compare:-1<br>
> Compare:0<br>
> Compare:1<br>
> Compare:-1
