ArduRGB uses the [FastLED library](https://github.com/FastLED/FastLED) for controlling LEDs.

As such, you have complete access to all FastLED functions when creating effects.

**Some FastLED do not properly work with reversed virtual LED strips**.
To maintain compatibility, the functions have been re-implemented in a way that works with all types of virtual LED strips.

When creating effects, please remember to use these functions in place of the library built-in functions.
You can use these functions in exactly the same way as the original ones.

You can find the implementations for all these effects [here](https://github.com/milan338/ArduRGB/blob/master/src/led_util.cpp).

- `fill_solid` => `_fillSolid`.
- `fadeToBlackBy` => `_fadeToBlackBy`.
- `nscale8` => `_nscale8`.