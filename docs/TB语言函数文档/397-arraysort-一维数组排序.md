---
title: "ArraySort-一维数组排序"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=397"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "397"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArraySort-一维数组排序

### ArraySort-一维数组排序

```cpp
void ArraySort(ArrayRef arr, Bool ascending)
```

**说明：**

> 对数组元素进行升序或降序排序

**参数：**

| 参数名    | 类型  | 说明                           |
| --------- | ----- | ------------------------------ |
| arr       | Array | 待排序数组                     |
| ascending | Bool  | 升序降序标志，True表示升序排序 |

**返回值：**无

**示例：**

```cpp
Vars
    Array<Numeric> baseArray;
Events
    OnInit()
    {
        baseArray = [1,3,5,7,9,2,4,6,8,10];
        ArraySort(baseArray, False);//数组降序排序
        Print("降序排序结果:" + TextArray(baseArray));
        ArraySort(baseArray, True);//数组升序排序
        Print("升序排序结果:" + TextArray(baseArray));
    }
```

**输出：**

> 降序排序结果:[10,9,8,7,6,5,4,3,2,1]<br>
> 升序排序结果:[1,2,3,4,5,6,7,8,9,10]
