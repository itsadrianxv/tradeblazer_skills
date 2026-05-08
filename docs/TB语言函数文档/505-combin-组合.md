---
title: "Combin-组合"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=505"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "505"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Combin-组合

### Combin-组合

```cpp
Integer Combin (Numeric x,Numeric chosen)
```

**说明：**

> 计算从给定数目的对象集合中提取若干对象的组合数，数字参数截尾取整。<br>
> 如果任一参数为非数值型，Combin返回无效值。 如果 x < 0、chosen < 0 或 x < chosen，Combin返回无效值。 对象组合是对象整体的任意子集，且不论其内部顺序。组合与排列不同，排列数与对象顺序有关。<br>
> 假设从 8 名候选者中选出 2 人组成一队，求所有可能的组合数：Combin (8, 2 ) 等于 28 种编队方案。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 对象总的数量 |
| chosen | Numeric | 每一组合中对象的数量 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 从给定数目的对象集合中提取若干对象的组合数 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("Combin:" + Text(Combin(5, 2)));
        //组合对象数量为0，结果为1
        Print("Combin:" + Text(Combin(5, 0)));
        //组合对象数量为负数无效
        Print("Combin:" + Text(Combin(5, -2)));
        //对象总数量为负数无效
        Print("Combin:" + Text(Combin(-5, 2)));
        //组合对象数量大于对象总数量无效
        Print("Combin:" + Text(Combin(5, 6)));
    }
```

**输出：**

> Combin:10<br>
> Combin:1<br>
> Combin:N/A<br>
> Combin:N/A<br>
> Combin:N/A
