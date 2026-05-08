---
title: "BarStatus-当前策略应用商品当前Bar的状态值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=795"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "795"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# BarStatus-当前策略应用商品当前Bar的状态值

### BarStatus-当前策略应用商品当前Bar的状态值 

```cpp
Integer BarStatus()
```

**说明：**

> 当前策略应用商品当前Bar的状态值，返回值0表示为第一个Bar，返回值为1表示为中间的普通Bar，返回值为2表示最后一个Bar，支持bar回溯。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 返回当前Bar的状态值，0表示为第一个Bar，1表示为中间的普通Bar，2表示最后一个Bar |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        if(BarStatus == 0)
        {
            Print("第一根bar,CurrentBar:" + Text(CurrentBar));
        }
        if(BarStatus == 2)
        {
            Print("最后一根bar,CurrentBar:" + Text(CurrentBar));
        }
    }
```
