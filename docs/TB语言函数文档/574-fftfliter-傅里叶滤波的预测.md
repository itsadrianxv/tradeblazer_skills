---
title: "FftFliter-傅里叶滤波的预测"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=574"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "574"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# FftFliter-傅里叶滤波的预测

### FftFliter-傅里叶滤波的预测

```cpp
void FftFliter(ArrayRef<Numeric> x, ArrayRef<Numeric> ty, ArrayRef<Integer> wids, Numeric wn, Numeric yn, Numeric dn)
```

**说明：**

> 傅里叶滤波的预测。<br>
> 使用引用类型数组ty返回傅里叶预测的价格序列，并使用wids返回有主要频率的编号。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | ArrayRef&lt;Numeric&gt; | 原始价格序列的一维数组 |
| ty     | ArrayRef&lt;Numeric&gt; | 预测的价格序列 |
| wids   | ArrayRef&lt;Integer&gt; | 价格序列转换为频率后，提取的主要频率的编号 |
| wn     | Numeric | 提取几个主要频率 |
| yn     | Numeric | 预测多少根BAR的价格 |
| dn     | Numeric | 主要频率之间的间隔要多大 |

**返回值：**无

**示例：**

```cpp
Vars
    Global Array<Numeric> prices;
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        ArrayPushBack(prices, Close);
        Range[0:0]
        {
            if(CurrentBar == 20)
            {
                Array<Numeric> ty;
                Array<Integer> wids;
                FftFliter(prices, ty, wids, 4, 20, 3);//傅里叶滤波的预测
                Print("FftFliter,ty:" + TextArray(ty) + ",wids:" + TextArray(wids));
            }
        }
    }
```
