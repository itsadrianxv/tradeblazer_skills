---
title: "ArrayPushBack-一维数组末尾添加元素"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=388"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "388"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArrayPushBack-一维数组末尾添加元素

### ArrayPushBack-一维数组末尾添加元素

```cpp
void ArrayPushBack(ArrayRef arr, Bool val)
void ArrayPushBack(ArrayRef arr, Integer val)
void ArrayPushBack(ArrayRef arr, Numeric val)
void ArrayPushBack(ArrayRef arr, String val)
void ArrayPushBack(ArrayRef arr, Tick val)
void ArrayPushBack(ArrayRef arr, Bar val)
void ArrayPushBack(ArrayRef arr, Position val)
void ArrayPushBack(ArrayRef arr, Fill val)
void ArrayPushBack(ArrayRef arr, Order val)
void ArrayPushBack(ArrayRef arr, CodeProperty val)
void ArrayPushBack(ArrayRef arr, Account val)
void ArrayPushBack(ArrayRef arr, AccountStatus val)
void ArrayPushBack(ArrayRef arr, OrderRequest val)
void ArrayPushBack(ArrayRef arr, Signal val)
void ArrayPushBack(ArrayRef arr, CommissionRate val)
void ArrayPushBack(ArrayRef arr, MarginRate val)
```

**说明：**

> 在arr数组末尾追加一个元素，追加元素要与arr定义的元素类型相同

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | Array | 数组 |
| val    | <div style="width:560pt">Bool、Integer、Numeric、String、Tick、Bar、Position、Fill、Order、CodeProperty、Account、AccountStatus、OrderRequest、Signal、CommissionRate、MarginRate</div> | 待插入的元素 |

**返回值：**无

**示例：**

```cpp
Vars
    Array<Numeric> myArray;
Events
    OnInit()
    {
        //在数组最后添加元素
        ArrayPushBack(myArray,10);
        ArrayPushBack(myArray,20);
        ArrayPushBack(myArray,30);
        Integer size = GetArraySize(myArray);
        Print("size:" + Text(size) + ",myArray:" + TextArray(myArray));
    }
```

**输出：**

> size:3,myArray:[10,20,30]
