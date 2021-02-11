Aside from needing to read a message, we also need to be able to write a message.
This is used, for example, to send board data to a client.

How you send your data is completely up to you.
Unlike with reading a message, there aren't really any guidelines for writing.

The only difference here, however, is we don't need to create an object.

We only need to define a function that will take some type of output and send it.
Remember, however, that we need to be able to handle different types of inputs, some examples being:
- `const __FlashStringHelper` *(`F()` macro)*.
- `char *` / `const char *`.
- `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t`, `int`, ...

In the following example, we define a function that write a message to serial.
This example is called multiple times for different types of inputs.
```c++
// serial_write.h

#ifndef SERIALWRITE_H
#define SERIALWRITE_H

#include <Arduino.h>

template <typename T>
void sendSerial(T message)
{
    Serial.print(message);
}

#endif // SERIALWRITE_H
```
We just use a template here to accept any type of message.