---
title: "Na1Max-一维数组的最大值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=508"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "508"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Na1Max-一维数组的最大值

### Na1Max-一维数组的最大值

```cpp
Numeric Na1Max(ArrayRef<Numeric> a, IntegerRef id)
```

**说明：**

> 返回一维数组的最大值，且用引用类型返回最大值对应的下标。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| a      | ArrayRef&lt;Numeric&gt; | 输入参数一维数组 |
| id     | IntegerRef | 返回最大元素对应的序号 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 一维数组的最大值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [1,3,5,7,9,8,6,4,2,0];
        Integer pos;
        Numeric val = Na1Max(arr, pos);//一维数组的最大值
        Print("Na1Max,value:" + Text(val) + ",pos:" + Text(pos));
    }
```

**输出：**

> Na1Max,value:9,pos:4
