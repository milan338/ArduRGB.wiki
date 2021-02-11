The first part to any communication interface is being able to read a message, and based on this message, set the current LED effect.

A message reader is just a class that contains relevant methods for reading a message from the main loop.
The methods it contains an how you interface with this class is up to you, however there are some guidelines you should follow.

### Sections

- [The Constructor](#the-constructor)
- [The Reader](#the-reader)
- [Examples](#examples)

## The Constructor

The idea of a message reader is to have an object before entering the main loop that can be used within the main loop to read messages.

As such, a message reader should have a constructor method.
This constructor method should take two parameters:
- `bool &reading_message`.
- `LEDDict *strips`.

The `reading_message` boolean is used by the main loop to identify whether to update effect frames or to continue reading a message.
If your message reader needs to read, for example, multiple inputs through serial, each pass of the reader method from the main loop will be able to look for a different part of the message to read, and during this time effects will not be updated while `reading_message` is set to `true`.

The `strips` LEDDict is the main struct used to store data for all registered LED strips, such as their current mode.
As such, the message reader may need to modify this struct.

To gain access to the `LEDDict` type, you'll need to `#include <structs.h>`.

## The reader

The reading part of the message reader has the job of receiving a message and doing something with the data.

Some things you'll have to do inside your reader at one point or another:
- Receive the index of a 'current strip' from within the message to know which strip's elements to modify. Assume we store this in some `uint8_t current_strip`.
- Set `strips[current_strip].effect_setup` to `true` after you've successfully read a full message. This is to let effects know to run the setup routines.
- Set `strips[current_strip].previous_mode` to the value of `strips[current_strip].current_mode`.
- Set `strips[current_strip].current_mode` to the hash of the message's 'current mode' input. You can gain access to the `hash` function by `#include <char_has.h>`.
- Store effect arguments from the message in `strips[current_strip].led_args[i]`. You'll need to place this is some loop that will iterate through the the `led_args` array, such as `for (uint8_t i = 0; i < ARGS_NUM; i++)`. You can acess to `ARGS_NUM` by `#include <definitions.h>`. Additionally, you'll have to reset the 'off' state of LEDs with `ToggleLeds::isOn() = true`, after `#include "effects/toggle_leds.h"`. Finally, you'll need to put all of this logic inside some condition that will not run if `strips[current_strip].current_mode` is equal to `hash("toggleleds")`.
- Set `reading_message` to `false` once done reading.

## Examples

*These examples are derived from [`serial_read`](https://github.com/milan338/ArduRGB/blob/master/src/serial/serial_read.cpp). Some code has been ignored.*

First, we need to declare our class.
```c++
// serial_read.h

#ifndef SERIALREAD_H
#define SERIALREAD_H

#include <Arduino.h>
#include <definitions.h>
#include <structs.h>

class SerialRead
{
public:
    SerialRead(bool &reading_message, LEDDict *strips);
    void readSerial();

private:
    LEDDict *strips;
    bool reading_message;

    // Store mode from serial
    char serial_mode_input[EFFECT_NAME_CHARS];
    // Temporarily store effect args
    uint8_t serial_args_input[ARGS_NUM];
    // Store currently selected strip
    uint8_t current_strip = 0;
    // Store current message element to read
    uint8_t serial_counter = 0;
    // Store time for non-blocking delays
    uint32_t time_now = 0;
};

#endif // SERIALREAD_H
```
Firstly, we make sure to declare our constructor method and reader method with appropriate parameters.

As you can see here, we also need to have access to `strips` LEDDict and `reading_message` boolean.

Aside from this, we store some temporary data before updating the main `strips` LEDDict.

Now that we have our declarations, we need to create our implementations.
```c++
// serial_read.cpp

SerialRead::SerialRead(bool &reading_message, LEDDict *strips)
{
    this->reading_message = reading_message;
    this->strips = strips;
}
```
Here we have our constructor method.
All it does is store references to the `reading_message` boolean and `strips` LEDDict inside the object.

Next, we need to create our reader method.
```c++
// serial_read.cpp

void SerialRead::readSerial()
{
    if (Serial.available())
    {
        int serial_input = Serial.read();
        if (serial_input != -1)
        {
            if (serial_input == SERIAL_BEGIN && !reading_message)
            {
                reading_message = true;
                serial_counter = 0;
            }
```
In this part of our method, we create a way to detect when we begin reading a valid message.
Once we are reading such a message, we set `reading_message` to `true`.

In this example, we also store a `serial_counter` index to keep track of where we are in our message.
This is because in this example, we don't loop through the message inside the reader, rather we rely on the main loop.
This example uses this because we only want to read serial message parts if `Serial.available`, however for different types of messages, it is perfectly fine to create some sort of reader loop.

Now we need to handle updating LED data.
```c++
            else if (serial_input == SERIAL_TERMINATE && reading_message)
            {
                clearSerial();
                strips[current_strip].effect_setup = true;
                strips[current_strip].previous_mode = strips[current_strip].current_mode;
                strips[current_strip].current_mode = hash(serial_mode_input);
                // Keep previous effect args to store in EEPROM
                if (strips[current_strip].current_mode != hash("toggleleds"))
                {
                    for (uint8_t i = 0; i < ARGS_NUM; i++)
                        strips[current_strip].led_args[i] = serial_args_input[i];
                    ToggleLeds::isOn() = true;
                }
            }
```
Here, we check for the end of our message.
Once at that point, we set relevant elements in the `strips` LEDDict to their new values.
We also reset any 'off' state the device might have had.

Finally, we have our main reading logic.
There will be significant differences between each message reader.
```c++
            else if (reading_message)
            {
                switch (serial_counter)
                {
                case 0:
                    if (serial_input < STRIP_NUM && serial_input >= 0)
                        current_strip = serial_input;
                    else
                        clearSerial();
                    break;
                case 1:
                    if (Serial.readBytes(serial_mode_input, serial_input) == (uint32_t)serial_input)
                        serial_mode_input[serial_input] = '\0';
                    else
                        clearSerial();
                    break;
                case 2:
                    if (Serial.readBytes(serial_args_input, serial_input) == (uint32_t)serial_input)
                        serial_args_input[serial_input] = '\0';
                    else
                        clearSerial();
                    break;
                }
                serial_counter++;
            }
            else
                clearSerial();
        }
    }
    ...
}
```
In this example, we just use our `serial_counter` index and a switch-case to read different parts of the message.