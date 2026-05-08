---
title: "IsAllPickCondition-判断当前Bar是否选中"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1018"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1018"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# IsAllPickCondition-判断当前Bar是否选中

### IsAllPickCondition-判断当前Bar是否选中 

```cpp
Bool IsAllPickCondition()
```

**说明：**

> 判断当前Bar是否选中。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 所有含SetPickCondition函数的公式都选中当前bar，返回True，否则返回False |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount - 1]
        {
            //每个月的第一根bar选股
            if(intPart(Date/100) > intPart(Date[1]/100))
            {
                SetPickCondition();
                Print("SetPickCondition:" + Text(Date));
            }
            //所有含SetPickCondition公式都选中当前bar，IsAllPickCondition才会返回成功
            if(IsAllPickCondition())
            {
                Print("IsAllPickCondition:" + Text(Date));
            }
        }
    }
```
