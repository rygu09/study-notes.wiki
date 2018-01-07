## 通过创建多个ServerThread线程响应多个client
### Client 1
```
package socket;

import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.OutputStreamWriter;
import java.net.Socket;
import java.net.UnknownHostException;

public class Client01 {
	
	public static void main(String[] args) throws UnknownHostException, IOException {
		Socket client=new Socket("localhost", 8888);
		BufferedReader bufferedReader=new BufferedReader(new InputStreamReader(client.getInputStream()));
		BufferedWriter bufferedWriter=new BufferedWriter(new OutputStreamWriter(client.getOutputStream()));
		String str="client-01";
		bufferedWriter.write(str);
		bufferedWriter.newLine();
		bufferedWriter.flush();
		String echo=bufferedReader.readLine();
		System.out.println(echo);
		if(client!=null){
			client.close();
		}
	}
}
```
### Client 2

```
package socket;

import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.OutputStreamWriter;
import java.net.Socket;
import java.net.UnknownHostException;

public class Client02 {
	
	public static void main(String[] args) throws UnknownHostException, IOException {
		Socket client=new Socket("localhost", 8888);
		BufferedReader bufferedReader=new BufferedReader(new InputStreamReader(client.getInputStream()));
		BufferedWriter bufferedWriter=new BufferedWriter(new OutputStreamWriter(client.getOutputStream()));
		String str="client-02";
		bufferedWriter.write(str);
		bufferedWriter.newLine();
		bufferedWriter.flush();
		String echo=bufferedReader.readLine();
		System.out.println(echo);
		if(client!=null){
			client.close();
		}
	}
}
```
### ServerThread

```
package socket;

import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.OutputStreamWriter;
import java.net.Socket;

public class ServerThread extends Thread{
	
	Socket client=null;
	BufferedReader bufferedReader=null;
	BufferedWriter bufferedWriter=null;
	
	public ServerThread(Socket client) {
		this.client=client;
	}
	@Override
	public void run() {
		System.out.println("建立连接");
		try {
			bufferedReader=new BufferedReader(new InputStreamReader(client.getInputStream()));
			bufferedWriter=new BufferedWriter(new OutputStreamWriter(client.getOutputStream()));
			System.out.println("收到 "+bufferedReader.readLine());
			String msg="echo "+bufferedReader.readLine();
			bufferedWriter.write(msg);
			bufferedWriter.flush();
		} catch (IOException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}finally {
			try {
				bufferedWriter.close();
				client.close();
			} catch (IOException e) {
				// TODO Auto-generated catch block
				e.printStackTrace();
			}
		}		
	}

}

```
### Server 
//这个是响应多个client的server
```
package socket;

import java.io.IOException;
import java.net.ServerSocket;
import java.net.Socket;

public class Server {
	public static void main(String[] args) throws IOException {
		ServerSocket serverSocket=new ServerSocket(8888);
		Socket client=null;
		while(true){
			client=serverSocket.accept();
			new ServerThread(client).start();
		}
//		serverSocket.close();
	}
}
```
### Serverz
//这个是响应单个client的server
```
package socket;

import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.OutputStreamWriter;
import java.net.ServerSocket;
import java.net.Socket;

public class Serverz {
	public static void main(String[] args) throws IOException {
		ServerSocket serverSocket=new ServerSocket(8888);
		Socket client=serverSocket.accept();
		System.out.println("一个客户端建立连接");
		String msg=new String("欢迎使用");
//		BufferedReader bufferedReader=new BufferedReader(new InputStreamReader(client.getInputStream()));
		
		BufferedWriter bufferedWriter=new BufferedWriter(new OutputStreamWriter(client.getOutputStream()));
		bufferedWriter.write(msg);
		bufferedWriter.newLine();
		bufferedWriter.flush();
	}

}
```