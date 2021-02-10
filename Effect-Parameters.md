When creating effects, there are only specific parameters allowed, consisting of the main [LEDDict `strips`](https://github.com/milan338/ArduRGB/blob/master/include/structs.h) as well as its elements.

The [preprocessor](https://github.com/milan338/ArduRGB/blob/master/scripts/preprocessor.py) handles creating hooks from the main loop to your effect, so the naming of these parameters must match exactly what is expected.

### Sections

- [Regular Parameters](#regular-parameters)
- [Global Parameters](#global-parameters)

## Regular Parameters

Within the main loop, each effect is called for each registered virtual LED strip.
The following parameters are directly tied to each individual virtual LED strip.
Each method is run multiple times for each virtual LED strip, with its own parameters passed to the effect.

**These parameters should be used by default by an effect.**

- `CRGBSet &led_array`: A reference to the current LED array. This is what the effect will be manipulating.
- `uint8_t hue_array[]`: An array for the current led array with the same size. Used for storing a state for the effect, whether a global effect state, or a state for each individual LED.
- `uint8_t led_args[]`: An array to store the current arguments received for the effect through the communication interface. This array is of size `ARGS_NUM` found in `include/definitions.h`. Should be read-only by the effect.
- `uint32_t led_num`: Number of LEDs in current LED array. Should be read-only by the effect.
- `uint32_t current_mode`: Hash of current mode string literal. Usually used as a reference, and set to either the previous mode to resume it or to 0 to stop any other effects running until the user selects a new effect.
- `uint32_t previous_mode`: Hash of previous mode string literal. Should be read-only by the effect.
- `uint32_t &current_time`: Used to store the output of [`millis`](https://www.arduino.cc/reference/en/language/functions/time/millis/) for use in setting effect update delays. Needs to be a reference to update.
- `uint32_t refresh_delay`: Time, in milliseconds, that has been defined by the user as the period of time that should pass between updating the next effect animation frame. Should be read-only by the effect.
- `bool &effect_setup`: Stores whether the effect should go through an optional setup routine. Needs to be a reference to update.

## Global Parameters

It is possible to also accept global parameters that affect all registered virtual LED strips.
This is useful for effects that need to affect all LED strips at the same time.
An example of this can be see in the [`toggle_leds` effect](https://github.com/milan338/ArduRGB/blob/master/src/effects/toggle_leds.cpp).

*By accepting any of these parameters, there is no connection to the elements part of the currently selected LED strip.*

- `LEDDict *strips`: This is the main struct used to store data for all registered virtual LED strips. You'll have to also [`#include <structs.h>`](https://github.com/milan338/ArduRGB/blob/master/include/structs.h) to have access to the `LEDDict` type.