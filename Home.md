Welcome to the QtTiktaktoe wiki!

[Grid layout with 3x3 buttons](https://github.com/cuongth/QtTiktaktoe/commit/18e88041d01b9ba5af547d7fcf47043404b88b61)   

**QApplication** is a singleton class that manages the whole application, where an event loop is running. The _exec_ call in **QApplication** is responsible for entering the main event loop of the application. The function does not return until your application requests the
event loop to be terminated.   
In Qt, we group objects (such as widgets) into parent-child relationships. We set layout for our **TicTacToeWidget** then add 9 buttons into the layout. Kindly read comment in source code to understand why we don't need to deallocate layout and buttons pointers.  


