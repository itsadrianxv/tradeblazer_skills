---
title: "拼接-concat"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=DataFrame帮助文档&content_id=2313"
product_id: "991"
keyword: "DataFrame帮助文档"
content_id: "2313"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# 拼接-concat

## 十四、拼接-concat

### 1.1 python

```python
df1 = pd.DataFrame([[4,3,2],[2,3,4]],columns=["a","b","c"]);
df2 = pd.DataFrame([[1,2,3,4],[2,2,3,4],[3,2,3,4]],columns=["a","b","c","d"]);
df = pd.concat([df1,df2])
```

### 1.2 TBL

```C++
/*
* 说明：拼接另一个df内容，形同的行列进行替换，否则进行拼接
* 参数：df,需要拼接的df数据对象
*/
 bool concat(DataFrame df);
```

### 1.3 示例

```c++
Vars
     DataFrame df1;
     DataFrame df2;
Events
    OnInit()
    {
        Array<Array<Numeric>> datas1 = [[1,2,3],[4,5,6],[7,8,9]];
        df1.init(datas1,["a","b","c"] /*列名，可不写 默认0-n*/);
        print(df1.toString());
        
        Array<Array<Numeric>> datas2 = [[11,21,31,100],[41,1,61,100],[71,81,91,100],[100,100,100,100]];
        df2.init(datas2,["a","b","d","e"] /*列名，可不写 默认0-n*/);
        print(df2.toString());
        
        df1.concat(df2);
        print(df1.toString());
    }
```

### 1.4 应用实例

```c++
Params
    Numeric Length1(5);
	Numeric Length2(10);
	Numeric Length3(20); 
	Numeric Length4(30);
Vars
     Global DataFrame df;
     Global DataFrame df_ma2_ma4;
     plot plt;
Events
    OnInit()
    {
        plt.setOption("MA1","x-format","time");
    	//plt.setOption("x-format","time"); //tbleader tbquant3.0及以上版本建议使用该语句替换上句写法
        plt.setOption("MA1","color",Red);
        plt.setOption("MA2","color",Green);
        plt.setOption("MA3","color",Blue);
        plt.setOption("MA4","color",Yellow);
        Array<Array<Numeric>> datas;
        df.init(datas,["dateTime","MA1","MA3"]);
        df_ma2_ma4.init(datas,["dateTime","MA2","MA4"]);
    }
    
    OnBar(ArrayRef<Integer> indexes)
    {
        df.setLoc(Text(CurrentBar),Date+Time,AverageFC(close,Length1),AverageFC(close,Length3));
        df_ma2_ma4.setLoc(Text(CurrentBar),Date+Time,AverageFC(close,Length2),AverageFC(close,Length4));
        
        if(BarStatus == 2)
        {
            df.concat(df_ma2_ma4);
            df.set_index("dateTime");
            plt.line(df);
            
            //初始化列
            Array<Array<Numeric>> datas;
            df.init(datas,["dateTime","MA1","MA3"]);
            df_ma2_ma4.init(datas,["dateTime","MA2","MA4"]);
        }
    }
```
