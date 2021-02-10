An animated effect is one that has a start, but loops indefinitely.

An animated effect does not have its own animation loop.
Instead, it has a single `run` method that is called from the main loop.
As such, the effect will usually need to store some internal state using the `hue_array`.

With this in mind, our effect logic needs to have 2 parts:
- Setting up an initial state for our effect.
- Transitioning from the current frame to the next frame.

## The Initial State

Before we begin our animation, we may need to set up an initial state that our animation logic can use to progress through animation frames.

For this, we can use the `effect_setup` boolean.
If `true`, we setup our effect.
We also need to set `effect_setup` to `false` after we finish setting up.

## The Animation Logic

Our animation logic needs to be able to progress through our animation frames, however it also needs to be able to implement a non-blocking delay to control the speed at which the animation runs.

For this, we can use the [`millis` function](https://www.arduino.cc/reference/en/language/functions/time/millis/), and `refresh_delay` and `current_time` integers.

We can create a non-blocking delay with the following logic:
```c++
if (millis() - refresh_delay > current_time)
    current_time = millis();
```
With this, we just track the last time the animation ran using `current_time`, and we wait until the the amount of time in milliseconds defined in `refresh_delay` has passed.

After this delay logic, we then just run our animation logic.
Remember, our logic only needs to be able to go from the current frame to the next frame.
Loop logic is handled in the main loop.

## Examples

*The following example is adapted from the [`rainbow_wave` effect](https://github.com/milan338/ArduRGB/blob/master/src/effects/rainbow_wave.cpp).*

First, we need to declare and register our effect.
```c++
// rainbow_wave.h

// Include guard
#ifndef RAINBOWWAVE_H
#define RAINBOWWAVE_H

#include <FastLED.h>

// Register effect
#define RAINBOWWAVE EFFECT

class RainbowWave
{
public:
    static void run(CRGBSet &led_array, uint8_t hue_array[], uint32_t led_num, bool &effect_setup, uint32_t refresh_delay, uint32_t &current_time);
};

#endif // RAINBOWWAVE_H
```
Notice how we need to accept a reference to `effect_setup` and `current_time`, since we'll be modifying these values.

Now, we need to create our implementaion.
```c++
#include <FastLED.h>
#include "rainbow_wave.h"

void RainbowWave::run(CRGBSet &led_array, uint8_t hue_array[], uint32_t led_num, bool &effect_setup, uint32_t refresh_delay, uint32_t &current_time)
{
    if (effect_setup)
    {
        // Set initial colors that will be shifted through the main sequence
        for (uint32_t i = 0; i < led_num; i++)
            hue_array[i] = 255 / led_num * i;
        effect_setup = false;
    }
    // Control speed of effect
    if (millis() - refresh_delay > current_time)
    {
        current_time = millis();
        // Main sequence
        for (uint32_t i = 0; i < led_num; i++)
            led_array[i] = CHSV(hue_array[i]--, 255, 255);
    }
}
```
In this example, we first go through our setup procedure, looping through all LEDs on our given strip and setting their value.
We store this value in the `hue_array` for now, without actually updating the LEDs.
We also set `effect_setup` to `false`.

After this, we have our non-blocking delay.

In our main sequence, we just go through each LED and set its hue value to the corresponding value in our `hue_array`, and we decrement it.
This has the effect is reducing our hue through each loop until it reaches 0, after which it wraps back around to 255, achieving a rainbow cycle effect.
By having a hue offset between each LED in our effect setup step, we achieve the effect of a rainbow wave.