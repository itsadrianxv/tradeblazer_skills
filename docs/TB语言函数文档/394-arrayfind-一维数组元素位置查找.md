---
title: "ArrayFind-一维数组元素位置查找"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=394"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "394"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArrayFind-一维数组元素位置查找

### ArrayFind-一维数组元素位置查找

```cpp
Bool ArrayFind(Array<Bool> arr,Bool val, ArrayRef<Integer> indexs)
Bool ArrayFind(Array<Integer> arr,Integer val, ArrayRef<Integer> indexs)
Bool ArrayFind(Array<Numeric> arr,Numeric val, ArrayRef<Integer> indexs)
Bool ArrayFind(Array<String> arr,String val, ArrayRef<Integer> indexs)
```

**说明：**

> 查找数组中指定元素是否存在，如果存在返回位置集合

**参数：**

| 参数名 | 类型                           | 说明                       |
| ------ | ------------------------------ | -------------------------- |
| arr    | Array                          | 待查找元素数组             |
| val    | Bool、Integer、Numeric、String | 待查找元素                 |
| indexs | Array                          | 查找元素在数组中的位置集合 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示数组中包含有指定元素 False表示数组中没有查询到指定元素 |

**示例：**

```cpp
Vars
    Array<Numeric> baseArray;
Events
    OnInit()
    {
        baseArray = [1,2,4,3,5,4,3,7];
        Array<Integer> pos;
        Bool isContain = ArrayFind(baseArray,3,pos);
        //数组包含查询元素
        Print(IIFString(isContain,"数组包含查询元素","数组不包含查询元素"));
        Print("pos="+TextArray(pos)+",size="+Text(GetArraySize(pos)));
    }
```

**输出：**

> 数组包含查询元素
> pos=[3,6],size=2
