---
title: "NthCon-第N个满足条件的Bar距当前的Bar数目"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=530"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "530"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# NthCon-第N个满足条件的Bar距当前的Bar数目

### NthCon-第N个满足条件的Bar距当前的Bar数目

```cpp
Numeric NthCon(Bool Con, Numeric N)
```

**说明：**

> 第N个满足条件的Bar距当前的Bar数目，即满足条件的Bar和当前Bar的偏移值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Con    | Bool | 传入的条件表达式 |
| N      | Numeric | 第N个满足条件中的N值，N=1表示最近的一个，N=2为倒数第二个 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 第N个满足条件的Bar距当前的Bar数目 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount - 1]
        {
            if(CurrentBar <= 10)
            {    
                Numeric num = NthCon(Open > Close, 1);
                Print("Symbol:" + Symbol + ",NthCon num:" + Text(num));
            }
        }
    }
```
