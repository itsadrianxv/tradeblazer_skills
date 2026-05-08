---
title: "ArrayCompare-二维数组元素比较"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=419"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "419"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArrayCompare-二维数组元素比较

### ArrayCompare-二维数组元素比较

```cpp
Integer ArrayCompare(ArrayRef<Array<...>> lh, Integer row, Integer column, ArrayRef<Array<...>> rh, Integer startRow, Integer startColumn, Integer count)
```

**说明：**

> 对两个二维数组的行元素进行比较。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| lh          | ArrayRef<Array<...>> | 参与比较的第一个二维数组 |
| row         | Integer              | 参与比较的第一个二维数组的起始行 |
| column      | Integer              | 参与比较的第一个二维数组的起始列 |
| rh          | ArrayRef<Array<...>> | 参与比较的第二个二维数组 |
| startRow    | Integer              | 参与比较的第二个二维数组的起始行 |
| startColumn | Integer              | 参与比较的第二个二维数组的起始列 |
| count       | Integer              | 需要比较的数组元素的个数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 为0表示比较的内容相等，1表示lh大于rh，-1表示lh小于rh |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Array<Numeric>> baseArr = [[1,2,3,4],[5,6,7,8]];
        Array<Array<Numeric>> arr = [[1,2,3,4,5],[6,7,8,9,10]];
        //比较两个数组
        Integer ret = 0;
        ret = ArrayCompare(arr, 0, 0, baseArr, 0, 0, GetArraySize(arr[0]));
        Print("ArrayCompare:" + Text(ret));
        ret = ArrayCompare(baseArr, 0, 0, arr, 0, 0, GetArraySize(arr[0]));
        Print("ArrayCompare:" + Text(ret));
        ret = ArrayCompare(arr, 0, 0, baseArr, 0, 0, GetArraySize(baseArr[0]));
        Print("ArrayCompare:" + Text(ret));
    }
```

**输出：**

> ArrayCompare:1<br>
> ArrayCompare:-1<br>
> ArrayCompare:0
