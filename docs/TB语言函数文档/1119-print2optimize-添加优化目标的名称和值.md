---
title: "Print2Optimize-添加优化目标的名称和值 "
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1119"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1119"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Print2Optimize-添加优化目标的名称和值 

### Print2Optimize-添加优化目标的名称和值 

```cpp
void Print2Optimize(String name, Numeric value)
```

**说明：**

> 添加优化目标的名称和值，回测时用于筛选报告。

**参数：**

| 参数名 | 类型    | 说明         |
| ------ | ------- | ------------ |
| name   | String  | 优化目标名称 |
| value  | Numeric | 优化目标值   |

**返回值：** 无

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print2Optimize("Open", Open);
        Print2Optimize("Close", Close);
    }
```

<a href="/helper?product_id=999&search=[ 案例：自定义优化目标输出 ]&type=search" target=_blank>[ 案例：自定义优化目标输出 ]</a>
