Once we've created our [[reader | Reading Messages]] and [[writer | Writing Messages]], we can go onto registering the interface.

**You're going to need to create a name for your communication interface e.g. `serial` which is selected by the user in `user_config.ini`. HOWEVER, the preprocessor will generate an internal name in full uppercase with a leading underscore e.g. `_SERIAL`.**

First, create a new directory in the `src` directory and place your code here.

Next, in [`main.cpp`](https://github.com/milan338/ArduRGB/blob/master/src/main.cpp) you'll need to initialise your reader.
Above `void setup`, there should be a code block that looks something like
```c++
#ifdef _SERIAL
#include "serial/serial_read.h"
SerialRead SerialReader = SerialRead(reading_message, strips);
...
#endif
```
Here, you just need to add an extra preprocessor condition to initialise your reader e.g.
```c++
...
#elif defined _MYMESSAGE
#include "mymessage/my_message.h"
MyMessage MyMessageReader = MyMessage();
...
```
If you go down into `void loop`, you should find a code block along the lines of 
```c++
#ifdef _SERIAL
  SerialReader.readSerial();
  ...
#endif
```
Here, you just need to call your reader method and any other logic you need to run your reader.

Finally, we need to register our writer.
In [`effects/board_info.cpp`](https://github.com/milan338/ArduRGB/blob/master/src/effects/board_info.cpp), you should find a code block similar to
```c++
#ifdef _SERIAL
#include "serial/serial_write.h"
...
#endif
```
Just conditionally include your writer here.
The position here is important since a write may use templates.

Then in `void BoardInfo::run`, there should be a code block similar to
```c++
#ifdef _SERIAL
    sendSerial(F(OUT_SERIAL_MESSAGE));
    sendSerial(current_brightness);
    sendSerial("\r\n");
    ...
#endif
```
Here, just add another condition for your writer, and add any writing logic here.

That's it! Your interface should now be complete.