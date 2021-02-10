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

In a gradual static effect, an animation is run before a final state is set for the LEDs.

Like with instant static effects, we'll use the `effect_setup` boolean.

We'll also need a way to store where we are in the current effect so we know when we need to finish our animation.
For this, we'll be using the `hue_array`.
We don't need to use the whole array; we only need to use the 0th element of the array.

This example is from the [`fade_black` effect](https://github.com/milan338/ArduRGB/blob/master/src/effects/fade_black.cpp).
```c++
// fade_black.h

#ifndef FADEBLACK_H
#define FADEBLACK_H

#include <Arduino.h>
#include <FastLED.h>
#include <definitions.h>

// Register effect
#define FADEBLACK EFFECT

class FadeBlack
{
public:
    static void run(CRGBSet &led_array, uint8_t hue_array[], uint32_t led_num, uint32_t &current_mode, bool &effect_setup);
};

#endif // FADEBLACK_H
```

```c++
// fade_black.cpp

#include <Arduino.h>
#include <FastLED.h>
#include "led_util.h"
#include "fade_black.h"

void FadeBlack::run(CRGBSet &led_array, uint8_t hue_array[], uint32_t led_num, uint32_t &current_mode, bool &effect_setup)
{
    // Only run once
    if (effect_setup)
    {
        hue_array[0] = 0;
        effect_setup = false;
    }
    // Main sequence
    if (hue_array[0] < 256 / FADE_BY)
    {
        // Fade LED strip to black
        _fadeToBlackBy(led_array, led_num, FADE_BY);
        hue_array[0]++;
    }
    // Fading complete
    else
    {
        // Set current mode to none
        current_mode = 0;
        // Ensure all LEDs are off
        _fillSolid(led_array, led_num, CRGB(0, 0, 0));
    }
}
```
What's important here is how we use `hue_array[0]`.

We start off with setting `hue_array[0] = 0;` in our `if (effect_setup)`, after which we set `effect_setup` to `false`.

We then run the animation `if (hue_array[0] < 256 / FADE_BY)`. Remember that the animation loop is handled in the main loop, we only need to set the loop condition inside our effect.

In our animation logic, we increment our counter, `hue_array[0]++;`.
Once we reach the maximum value that we set, we move onto the other condition in our if statement.
This is where we set the final LED state, in this case setting all LEDs to black, and then we set `current_mode = 0;`, meaning we don't want to run any other effects until another effect is selected.