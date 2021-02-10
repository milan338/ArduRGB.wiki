A static effect is one that sets the state of the selected LED strip, either instantly or over a period of time, to some final fixed state.
In order words, a static effect has a start and an end.

### Sections

- [Instant Static Effects](#instant-static-effects)
- [Gradual Static Effects](#gradual-static-effects)

## Instant Static Effects

In an instant static effect, there is no animation.
Instead, the state of the LEDs instantly changes from one to another.

The easiest way to do this is to take advantage of the `effect_setup` boolean.
This boolean is set to `true` whenever a new effect is applied, and can be set to `false` within an effect.

In this example, we'll create a simple effect that sets the colour of the LEDs to some static colour.
*This example is from the [`solid_color` effect](https://github.com/milan338/ArduRGB/blob/master/src/effects/solid_color.cpp).*
```c++
// solid_color.h

// Include guard
#ifndef SOLIDCOLOR_H
#define SOLIDCOLOR_H

#include <FastLED.h>

// Register effect
#define SOLIDCOLOR EFFECT

class SolidColor
{
public:
    static void run(CRGBSet &led_array, uint32_t led_num, uint8_t led_args[], bool &effect_setup);
};

#endif // SOLIDCOLOR_H
```
This is just a barebones class with the `run` method for calling the effect.

The method takes `led_array` as a parameter, as this is how we interface with the LEDs.

We also need the `led_num` to be able to fill `n` number of LEDs to a certain colour.

We take `led_args` as a parameter, since this is where we will get our R, G, and B data from.

Finally, we accept `effect_setup`, as this is how we will be able to make this a static effect.
```c++
// solid_color.cpp

#include <FastLED.h>
#include "led_util.h"
#include "solid_color.h"

void SolidColor::run(CRGBSet &led_array, uint32_t led_num, uint8_t led_args[], bool &effect_setup)
{
    // Only run once
    if (effect_setup)
    {
        // Set strip colors
        _fillSolid(led_array, led_num, CRGB(led_args[0], led_args[1], led_args[2]));
        effect_setup = false;
    }
}
```
When we actually call the `run` method, we put all our logic within `if (effect_setup)`.
We then, at the end of our logic, set `effect_setup` to `false`, meaning that the logic in this method will not run again until we receive a message to set a new effect.

## Gradual Static Effects

