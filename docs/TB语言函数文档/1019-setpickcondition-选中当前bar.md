---
title: "SetPickCondition-选中当前Bar"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1019"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1019"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetPickCondition-选中当前Bar

### SetPickCondition-选中当前Bar 

```cpp
void SetPickCondition()
```

**说明：**

> 选中当前Bar。 

**参数：** 无

**返回值：** 无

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
        }
    }
```
