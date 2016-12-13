## LED Access

- `void setPixel(uint32_t num, uint8_t red, uint8_t green, uint8_t blue)`

  Set pixel `num` to the given RGB color; each component is in the range 0-255.

- `void setPixel(uint32_t num, uint32_t color)`

  Set pixel `num` to the given 24 bit RGB color; the format of `color` is `0xRRGGBB`.

- `void show()`

  Update the LEDs to the latest values set using setPixel; this should be called once per 'frame'.

## Color conversion

- `int makeColor(unsigned int hue, unsigned int saturation, unsigned int lightness)`

  Convert a HSL color to RGB, the return value of this is the same format as expected by the two argument version of `setColor`.

      hue:        0 to 359 - position on the color wheel, 0=red, 60=orange,
                               120=yellow, 180=green, 240=blue, 300=violet
      
      saturation: 0 to 100 - how bright or dull the color, 100=full, 0=gray
      
      lightness:  0 to 100 - how light the color is, 100=white, 50=color, 0=black

## LED position access

The position in space of each LED can be determined using the data in [leds.h](https://github.com/tomjnixon/treebuilder/blob/master/priv/compile/leds.h).

The x position of led `i` can be found using `leds[i].x`, for example. `axis_min` and `axis_max` store the minimum and maximum value in each axis. The `rx`, `ry` and `rz` fields store the angle of each led from the centre of the tree along the relevant axis.

The z axis (probably) points up.

## Arduino-compatible API

- `millis`
- `micros`

More to come.

## Debugging

- `int printf(const char *format, ...)`

  Yep, like in C; this is only enabled in the preview, the messages are printed to the debug console, like `console.log`. Note that messages are only sent to the log when a newline is encountered.
