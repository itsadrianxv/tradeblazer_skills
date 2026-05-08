---
title: "ArrayPushBack-二维数组尾部追加行"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=411"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "411"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArrayPushBack-二维数组尾部追加行

### ArrayPushBack-二维数组尾部追加行

```cpp
void ArrayPushBack( ArrayRef<Array<...>> arr, ArrayRef val)
```

**说明：**

> 二维数组尾部追加行。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef<Array<...>> | 二维数组 |
| val    | ArrayRef             | 待插入的一维数组 |

**返回值：**无

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Array<Numeric>> arr = [[1,2],[3,4],[5,6]];
        Array<Numeric> tempArr = [7,8,9];
        ArrayPushBack(arr, tempArr);
        Print("size:" + Text(GetArraySize(arr)) + ",arr:" + TextArray(arr));
    }
```

**输出：**

> size:4,arr:[[1,2,0],[3,4,0],[5,6,0],[7,8,9]]
