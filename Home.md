Welcome to the QtTiktaktoe wiki!

[Grid layout with 3x3 buttons](https://github.com/cuongth/QtTiktaktoe/commit/18e88041d01b9ba5af547d7fcf47043404b88b61)   

**QApplication** is a singleton class that manages the whole application, where an event loop is running. The _exec_ call in **QApplication** is responsible for entering the main event loop of the application. The function does not return until your application requests the
event loop to be terminated.   
In Qt, we group objects (such as widgets) into parent-child relationships. We set layout for our **TicTacToeWidget** then add 9 buttons into the layout. Kindly read comment in source code to understand why we don't need to deallocate layout and buttons pointers.  

[signal & slot](https://github.com/cuongth/QtTiktaktoe/commit/91d316b7561649a8f07c7cbe763cac69c9fc3a47)
- Sender object changes its state. A signal in sender.
- Receiver object contains the function to be called. A slot in receiver.   

Signals and slots can be connected and disconnected dynamically using the connect() and disconnect() statements. You can only make a connection between a signal and slot that have matching signatures with the exception that the slot can omit an arbitrary number of last arguments.   

[draw](https://github.com/cuongth/QtTiktaktoe/commit/700b5f29c365a2a5091ecd664aad07e52702f95c)

Two players are draw when the board is full.



