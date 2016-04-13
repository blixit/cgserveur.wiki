1. Instantiating main elements
------------------------------
```
asMClient cgc;    
asProto comm(false);
```
AsProto is an alias for ProtoClass and asMClient an alias for mClientClass.

2. Binding messages to functions
-------------------------
Binding allows you to listen to specific messages and to attach them to callback functions. 
To bind data, this is the syntax : 
```
comm.binds.push_back({"p-test", test, NULL});
comm.binds.push_back({"p-retrieve", retrieve, &comm});   
comm.binds.push_back({"p-shut", disconnect, &cgc});   
```
In this example, all messages with the method 'p' (post) and the parameter 'test' are bound to the callback function test. All messages with the method 'p' and the parameter 'retrieve' are bound to the callback function retrieve. 
And the function disconnect is bound to the parameter 'shut' of the method post.
You can give parameters to the callback function in a tuple like that :
```
{"method-parameter",callback-function,parameter}
```

3. Write a callback function
----------------------------
Callback functions don't take `void` pointers. These pointers can store all kind of data. To pass several arguments to the callback function, you can use tuple to store them and then give the tuple address to the function, casted as void* pointer.
Callback functions are called asynchronously, it's use full to manage both incoming and out coming messages.
This is a threaded function which manages incoming messages: 
```
void tlisten(asMClient* cgc){
	listen_thread_id = std::this_thread::get_id();
	while(cgc->isRunning){
		try{
			cgc->comm.read(cgc->sock()); //read incoming message
			cgc->comm.bind();  //execute a callback function if data message matches the attempted one
		}catch(read_exception e){
			if(cgc->comm.requete().length()==0)
				cgc->isRunning = false;
			cout << e.what() << endl;
		}catch(exception e){
			cout << "ERREUR" << endl;
			cout << e.what() << endl;
		}
	}
}
```
And here is a simple callback function : 
```
void* on_position(void* args){
	asMClient* c = (asMClient*)args;

	try{
		std::vector<string> pos;
		c->comm.split(pos,c->comm.data(),' ');
		x = atoi(pos[0].c_str());
		y = atoi(pos[1].c_str());
		in = pos[2][0];
		pthread_mutex_lock(&mutex); 
		received_cond = true;
		pthread_mutex_unlock(&mutex);   
	}catch(exception e){
		cout << e.what() << endl;
	}
	return NULL;
}
```
This function come from the tic-toc program and is has in charge to read the position sent by the remote program.

4. Connect to the remote server
-------------------------------
```
try{
    cgc.sconnect("127.0.0.1",1607); 
    cgc.init(comm,"Alain");
    // Others operations : reading and or writing
    cgc.sdisconnect();
}catch( const char  e[]){
    cout << e << endl;
}catch(write_exception e1){
    cout << "write_exception : "<< endl;
    cout << e1.what() << endl;
}
```
To connect, you just need to specify the remote `ip` and `port` number. Once done, you can write and/or read into parallel/sequential section of code. 
If no error occurres, you can init your session by sending your pseudo : `cgc.init(comm,"Alain");`
To finish the connection, you can just disconnect `cgc.disconnect();`.

To see the complete code of this example : [mainClient.cpp] (https://github.com/blixit/cgserveur/blob/master/mainClient.cpp) 