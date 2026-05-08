---
title: "ParabolicSAR-求抛物线转向"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=962"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "962"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ParabolicSAR-求抛物线转向

### ParabolicSAR-求抛物线转向 

```cpp
Bool ParabolicSAR(Numeric AfStep,Numeric AfLimit,NumericRef oParClose,NumericRef oParOpen,NumericRef oPosition,NumericRef oTransition)
```

**说明：**

> 求抛物线转向，通过引用参数返回数据。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| AfStep      | Numeric    | 加速因子 |
| AfLimit     | Numeric    | 加速因子的限量 |
| oParClose   | NumericRef | 引用参数，输出当前Bar的停损值 |
| oParOpen    | NumericRef | 引用参数，输出下一个Bar的停损值 |
| oPosition   | NumericRef | 引用参数，输出建议的持仓状态，1 - 多头，-1 - 空头 |
| oTransition | NumericRef | 引用参数，输出当前Bar的状态是否发生反转，1 或 -1 为反转，0 为保持不变 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 始终返回成功 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Numeric oParCl;
        Numeric oParOp;
        Numeric oPosition;
        Numeric oTransition;
        Bool ret = ParabolicSAR(0.02, 0.2, oParCl, oParOp, oPosition, oTransition);
        Print("ParabolicSAR:" + Text(oParCl) + "," + Text(oParOp) + "," + Text(oPosition) + "," + Text(oTransition));
    }
```
