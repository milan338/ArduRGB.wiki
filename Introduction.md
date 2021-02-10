An effect is a method that is run to change what is displayed on a specific LED strip.

Running of the effect is handled by the main loop switch-case statement.
Obtaining information about what effect to set is handled by the current communication interface.

An effect is comprise of two files - the header file, containing the declaration, and the c++ file, containing the implementation.

**Remember that only certain [[effect parameters | Effect Parameters]] are allowed.**

**`Fastled.show()` is called within the main loop and should not be called within an effect.**

### Sections

- [The Declaration](#the-declaration)
- [The Implementation](#the-implementation)
- [Registering the Effect](#registering-the-effect)

## The Declaration

Before declaring your effect, remember to add an include guard.
You'll also need to include the FastLED header.
```c++
#ifndef EFFECTNAME_H
#define EFFECTNAME_H

#include <FastLED.h>
...
#endif // EFFECTNAME_H
```

After including relevant headers, you'll have to register your effect name.
To do this, add the following define:
```c++
#define EFFECTNAME EFFECT
```
Replace `EFFECTNAME` with the name of the effect you wish to register.
This is the name that is used to select the effect.

For example, if the effect name was set as `SOLIDCOLOR`, if the communication interface received `solidcolor` as the name of the effect to run, the [hash](https://github.com/milan338/ArduRGB/blob/master/include/char_hash.h) of this is used in the switch-case statement to call the effect's run method.
This define is just telling the [preprocessor](https://github.com/milan338/ArduRGB/blob/master/scripts/preprocessor.py) what string to hash and add as this effect's switch-case.

Now, you'll need to create a class for your effect.
```c++
class EffectName
{
public:
    static void run();
};
```
Remember to make the `run` method public; this is the method that is called to actually run your effect.
*You'll later setup the parameters for this method. You can only use [[specific parameters | Effect Parameters]].*

## The Implementation

Firstly, we need to include the FastLED header, as well as our declaration header.
[[We may also need to include the led_util header | LED Functions]].
Then we just add the implementation for our declared methods.

```c++
#include <FastLED.h>
#include "led_util.h"
#include "effect_name.h"

void EffectName::run()
{
}
```

## Registering the Effect

To register the effect, just take your `.h` and your `.cpp` files, and place them in `src/effects`.

That's it! The [preprocessor](https://github.com/milan338/ArduRGB/blob/master/scripts/preprocessor.py) handles the rest for you.