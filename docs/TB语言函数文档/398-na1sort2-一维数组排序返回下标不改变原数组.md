---
title: "Na1Sort2-一维数组排序返回下标不改变原数组"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=398"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "398"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Na1Sort2-一维数组排序返回下标不改变原数组

### Na1Sort2-一维数组排序返回下标不改变原数组

```cpp
void Na1Sort2(ArrayRef<Numeric> mydata, ArrayRef<Integer> id, Integer lefti, Integer righti, Bool sortflag)
```

**说明：**

> 求一维数组排序带下标,不改变原数组

**参数：**

| 参数名   | 类型    | 说明                                   |
| -------- | ------- | -------------------------------------- |
| mydata   | Array   | 待排序数组                             |
| id       | Array   | 数组下标为新排序号，数组值为数组原序号 |
| lefti    | Integer | 数组新排序的起始序号                   |
| righti   | Integer | 数组新排序的终止序号                   |
| sortflag | Bool    | True表示升序排序，False表示降序排序    |

**返回值：**无

**示例：**

```cpp
Vars
    Array<Numeric> arr;
    Array<Integer> id;
Events
    OnBar(ArrayRef<Integer> indexs)
    {     
        arr = [8,6,9,7];
        id = [1,2,3,4];
        Commentary("未排序 id=" + TextArray(id) + ",arr=" + TextArray(arr));
        Na1Sort2(arr, id, 0, 3, False);
        Commentary("降序排序后 id=" + TextArray(id) + ",arr=" + TextArray(arr));        
    }
```

**输出：**
> 未排序 id=[1,2,3,4],arr=[8,6,9,7]  
> 降序排序后 id=[3,1,4,2],arr=[8,6,9,7]
