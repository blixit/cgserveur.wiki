# Main elements
----------

ProtoClass [+](https://github.com/blixit/cgserveur/wiki/protoclass)
==============

The protoclass class implements the communication protocol between the client program and the server. 
This protocol is inspired from TCP encapsulation system. A message contains the following informations and in this order : 
- recipient : the id of the recipient client
- source : the id of the sender client
- method : the method used (post, get, update, delete, invite, ...). In comparison with the http protocol, the method is equivalent to GET, POST, PUT or DELETE. 
- parameter : the parameter completes the method and precises the action.
- data : the message going with the parameter.   

Protoclass uses the following functions : 
- read : to read incoming messages through a socket connection.
- write : to write out coming messages through a socket connection.
- bindData : to attach some specific messages (data content) to a callback function.
- bind : to attach a couple method-parameter to a callback function. 
- build : to forge request

McClientClass [+]()
=================

This class manages the connection to the server using a socket.
In the same client program, several objects of this class can be instantiated at the same time. It cans be usefull to create different channel or provides a new feature. 


