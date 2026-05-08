---
title: "ArraySort-二维数组排序"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=420"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "420"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArraySort-二维数组排序

### ArraySort-二维数组排序

```cpp
void ArraySort(ArrayRef<Array<...>> arr, Bool ascending)
```

**说明：**

> 二维数组排序。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr       | ArrayRef<Array<...>> | 需要排序的二维数组 |
| ascending | Bool | 升序还是降序排列，为True表示升序 |

**返回值：**无

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Array<Numeric>> arr = [[1,2],[11,4],[5,6],[7,8],[9,10],[3,12]];
        ArraySort(arr, False);//二维数组降序排序
        Print("size:" + Text(GetArraySize(arr)) + ",arr:" + TextArray(arr));
        ArraySort(arr, True);//二维数组升序排序
        Print("size:" + Text(GetArraySize(arr)) + ",arr:" + TextArray(arr));
    }
```

**输出：**

> size:6,arr:[[12,11],[10,9],[8,7],[6,5],[4,3],[2,1]]<br>
> size:6,arr:[[1,2],[3,4],[5,6],[7,8],[9,10],[11,12]]
