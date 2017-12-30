### [官方解析xml，点我点我](http://hukai.me/android-training-course-in-chinese/connectivity/network-ops/xml.html)

### JSON是什么
- JSON的全程是JavaScript Object Notation，也就是JavaScript 对象表示法
- JSON是轻量级的文本数据交换格式，类似XML，但是比XML更小、更快，更易解析
### JSON语法
数据在 名称/值对 中

        "name" : "zhangsan"
  
        "age" : 15
数据由逗号分隔

花括号{}保存对象

        {"name":"zhangsan" , "age":25}
        
方括号[]保存数组

        {"student":[{"name":"zhangsan" , "age":12},{"name":"lisi" , "age":13},{"name":"wangwu" , "age":14}]}

**GSON解析实例**
```
import com.google.gson.Gson;
import com.google.gson.JsonArray;
import com.google.gson.JsonObject;
import com.google.gson.JsonParser;

import java.util.ArrayList;
import java.util.List;

import ustc.var.com.myapplication001.bean.ImageBean;

public class ImageJsonUtils {

    public static List<ImageBean> readJsonImageBeans(String res){
        List<ImageBean> imageBeanList=new ArrayList<>();
        JsonParser jsonParser=new JsonParser();
        JsonArray jsonArray=jsonParser.parse(res).getAsJsonArray();
        for(int i=1;i<jsonArray.size();i++){
            JsonObject jsonObject=jsonArray.get(i).getAsJsonObject();
            Gson gson=new Gson();
            ImageBean imageBean=gson.fromJson(jsonObject,ImageBean.class);
            imageBeanList.add(imageBean);
        }

        return imageBeanList;
    }

}
```