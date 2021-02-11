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

*These examples are derived from [`serial_read`](https://github.com/milan338/ArduRGB/blob/master/src/serial/serial_read.cpp).*