---
title: "Permutation-排列"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=504"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "504"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Permutation-排列

### Permutation-排列

```cpp
Numeric Permutation(Numeric Num,Numeric NumChosen)
```

**说明：**

> 计算Num个数中取NumChosen个数进行排列的个数。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Num       | Numeric | 总的个数 |
| NumChosen | Numeric | 所选的计算排列的个数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | Num个数中取NumChosen个数进行排列的个数 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("Permutation:" + Text(Permutation(5, 2)));
        //计算排列个数为小数，计算时会向下取整
        Print("Permutation:" + Text(Permutation(5, 1.5)));
        //总个数为小数，计算时会向下取整
        Print("Permutation:" + Text(Permutation(5.5, 2)));
        //计算排列个数为负数无效
        Print("Permutation:" + Text(Permutation(5, -2)));
        //总个数为负数无效
        Print("Permutation:" + Text(Permutation(-5, 2)));
        //计算排列个数大于总个数无效
        Print("Permutation:" + Text(Permutation(5, 6)));
    }
```

**输出：**

> Permutation:20<br>
> Permutation:5<br>
> Permutation:20<br>
> Permutation:-1<br>
> Permutation:-1<br>
> Permutation:-1
