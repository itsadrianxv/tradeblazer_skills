---
title: "ArrayEqual-二维数组是否相等"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=418"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "418"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArrayEqual-二维数组是否相等

### ArrayEqual-二维数组是否相等

```cpp
Bool ArrayEqual(ArrayRef<Array<...>> lh, ArrayRef<Array<...>> rh)
```

**说明：**

> 检验两个二维数组是否相等。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| lh     | ArrayRef<Array<...>> | 参与比较的第一个二维数组 |
| rh     | ArrayRef<Array<...>> | 参与比较的第二个二维数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 为True表示两个数组相等，为False表示两个数组不等 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Array<Numeric>> baseArr = [[1,2],[3,4],[5,6],[7,8],[9,10]];
        Array<Array<Numeric>> arr = [[1,2],[3,4],[5,6],[7,8],[9,10],[11,12]];
        Bool ret = ArrayEqual(baseArr, arr);//检验两个二维数组是否相等
        Print("ArrayEqual:" + IIFString(ret, "True", "False"));
        arr = [[1,2],[3,4],[5,6],[7,8],[9,10]];
        ret = ArrayEqual(baseArr, arr);//检验两个二维数组是否相等
        Print("ArrayEqual:" + IIFString(ret, "True", "False"));
    }
```

**输出：**

> ArrayEqual:False<br>
> ArrayEqual:True
