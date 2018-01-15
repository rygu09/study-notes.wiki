### Bundle

我们经常使用Bundle在Activity之间传递数据

传递的数据可以是boolean、byte、short、char、int、long、float、double、string等基本类型或它们对应的数组，也可以是对象或对象数组。

当Bundle传递的是对象或对象数组时，必须实现Serializable 或Parcelable接口。


```
ntent intent = new Intent().setClassName("com.bundletest", "com.bundletest.Bundle02");  
  
Bundle bundle = new Bundle();  
bundle.putString("name", "skywang");  
bundle.putInt("height", 175);  
intent.putExtras(bundle);  
  
startActivity(intent); 
```

```
Bundle bundle = this.getIntent().getExtras();    
    
String name = bundle.getString("name");    
int height = bundle.getInt("height");  
```
