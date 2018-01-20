#### 写

```
new BufferWriter(new OutputStreamWriter(openFileOutput)).write(data);
writer.flush;
writer.colse;
```

#### 读

```
StringBuilder builder=new StringBuilder;
BufferReader reader=new BufferReader(new InputStreamReader(openFileInput));
String line="";
while((line=reader.readline())!=null){
    builder.append;
}
reader.close;
```
#### 一个例子
```
package com.success.gry;

import java.io.File;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.io.PrintWriter;
import java.util.ArrayList;
import java.util.Arrays;

public class GetFileName
{
    public static String [] getFileName(String path)
    {
        File file = new File(path);
        String [] fileName = file.list();
        return fileName;
    }
    public static void getAllFileName(String path,ArrayList<String> fileName)
    {
        File file = new File(path);
        File [] files = file.listFiles();
        String [] names = file.list();
       
        for(String s:names){
        	if(s.contains("尚学堂_高淇")){
        		String s1=s.replace("尚学堂_高淇_java300集最全视频教程_", "").replace(".mp4","").replace(".avi", "");        		
    			fileName.add(s1);
    			}
        	else
        		fileName.add(s.replace("尚学堂_裴新_java300集最全视频教程_", ""));
        }
        
        
    }
    public static void main(String[] args) throws IOException
    {
//        String [] fileName = getFileName("F:/01 Java/视频学习资料/尚学堂_高淇_java300集视频教程/尚学堂高淇java300集第二季");
//        for(String name:fileName)
//        {
//            System.out.println(name);
//        }
//        System.out.println("--------------------------------");
        ArrayList<String> listFileName = new ArrayList<String>(); 
        getAllFileName("F:/01 Java/视频学习资料/尚学堂_高淇_java300集视频教程/尚学堂高淇java300集第三季",listFileName);
        File file=new File("F:/01 Java/视频学习资料/01.txt");
        if(!file.exists())
        	file.createNewFile();
        StringBuilder sBuilder=new StringBuilder();
        for(String s:listFileName){
        	sBuilder.append(s).append("\r\n");
        }
        FileOutputStream oo=new FileOutputStream(file);
        PrintWriter printWriter=new PrintWriter(oo);
        printWriter.write(sBuilder.toString());
        printWriter.flush();
        printWriter.close();
        oo.close();
        
//        for(String name:listFileName)
//        {
//            System.out.println(name);
//        }
//         
    }
}
```