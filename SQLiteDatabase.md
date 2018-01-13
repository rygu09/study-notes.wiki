![SQL操作](https://github.com/rygu09/image_cache/blob/master/3.png)

![SQL操作](https://github.com/rygu09/image_cache/blob/master/4.png)

[IBM 在 Android 中使用 SQLite 数据库管理工具](https://www.ibm.com/developerworks/cn/opensource/os-cn-sqlite/index.html)
## SQLite

安卓中通过SQLiteopenhelper()的getwritableDatabase或getreadableDatabase获取数据库

`SQLiteDatabase db=new SQLiteopenhelper().getwritableDatabase;  `

### 建表

    db.execSQL("create table book(" 
              +"id integer primary key autoincreatment," 
              + " author text," 
              + "price real,"  
              + "pages integer,"  
              + "name text)";
### 增


```
db.execSQL("insert into book(name,price) values(?,?)"
            ,new string[]{"zhangsan",18}");
```
### 改

```
db.execSQL("update Book set price = ? where name = ?"
            ,new String[]{"10","The Book Name"});
```

### 删

```
db.execSQL("delete from Book where pages > ?"
            ,new String[]{"100"});
```

### 查

```
db.rawQuery("select * from Book",null);
```
