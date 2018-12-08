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

The position in space of each LED can be determined using the data in [leds.h](https://github.com/tomjnixon/treebuilder/blob/master/apps/treebuilder/priv/compile/leds.h).

The x position of led `i` can be found using `leds[i].x`, for example. `axis_min` and `axis_max` store the minimum and maximum value in each axis. The `rx`, `ry` and `rz` fields store the angle of each led from the centre of the tree along the relevant axis, normalised to +-127.

The z axis points up.

## Arduino-compatible API

- `millis`
- `micros`

More to come.

## Debugging

- `int printf(const char *format, ...)`

  Yep, like in C; this is only enabled in the preview, the messages are printed to the debug console, like `console.log`. Note that messages are only sent to the log when a newline is encountered.

## PubSub

There is a publish/subscribe server, which can be accessed from sketches and
over a WebSocket interface.

Messages have a topic (an ASCII string), and a payload (arbitrary binary data).
After subscribing to a topic, any messages published on that topic will be sent
to the sketch/socket.

### Sketch interface

#### Publishing Messages

- `void publish(const char *topic, size_t payload_len, const char *payload)`

  Publish a message on a given topic. `payload_len` is the number of bytes in the payload.

#### Receiving messages

- `void subscribe(const char *topic)`

  Register a subscription for a given topic.

- `size_t message_available()`

  Get the number of messages in the queue waiting to be read

- `message_t message_read()`

  Read a message from the queue; this must be freed once you've finished with it.

- `void message_free(message_t msg)`

  Free data pointed to by msg.

Received messages have the following structure:

```C++
struct message_t {
  char *topic;
  char *payload;
  size_t payload_len;
};
```

#### Example

An example sketch demonstrating the above API, which receives messages on the
topic `foo`, and re-publishes the payload on topic `bar`:

```C++
#include "pattern.h"

void setup() {
    subscribe("foo");
}

void loop() {
    while (message_available()) {
        message_t message = message_read();
        publish("bar", message.payload_len, message.payload);
        message_free(message);
    }
}
```

### WebSocket

A WebSocket interface for the service lives at `ws://tree.tomn.co.uk/ws`. The
functionality is the same as available in sketches, but encoded in json, with
base64 strings for binary data.

WebSocket messages use the text type. Messages with an unknown `type` key
should be ignored.

If an error occurs, the socket will be closed, hopefully with a reasonable error message in the `reason` field. In JS for example you can show this with:

```js
ws.addEventListener("close", function(e) { console.log(e.code, e.reason); });
```

#### Publishing Messages

- client -> server `{"type": "publish", "topic": TOPIC, "payload64": PAYLOAD}`

  Publish a message on topic TOPIC (a plain string) with payload PAYLOAD
  (base64 encoded binary data).

#### Receiving messages

- client -> server `{"type": "subscribe", "topic": TOPIC}`

  Subscribe to TOPIC, which should be a plain string.

- server -> client `{"type":"message","topic":TOPIC,"payload64":PAYLOAD}`

  Notification of a message on topic TOPIC (a plain string) with payload
  PAYLOAD (base64 encoded binary).

#### Example

With the above sketch example running, the
[ws](https://github.com/hashrocket/ws) tool can interact with it like this:

```
£ ws ws://tree.tomn.co.uk/ws
> {"type": "subscribe", "topic": "bar"}
> {"type": "publish", "topic": "foo", "payload64": "aGF4"}
< {"type":"message","topic":"bar","payload64":"aGF4"}
```
### Tips

-   The when a sketch is previewed it will interact with the server in the same way as the one running on the tree, and so if you are using bidirectional communication this could be annoying. To get around this, you can use the `JS_MODE` `#define`, which is only defined in the preview:
    ```c++
    #ifdef JS_MODE
    subscribe("foo-preview");
    #else
    subscribe("foo");
    #endif
    ```
-   All sketches run on the same server, so pick something descriptive or unique for your topic names. Namespaces are one honking great idea -- let's do more of those! Don't use topics starting with `priv/`, as they may not be allowed in a future version.
-   Some sketches using pubsub will only look good if another service is running or they are being interacted with. Conversely, 30 seconds might not be enough time if a user is interacting with the tree. `priv_set_timeout(n)` can be called to set the sketch timeout to `n` msec in the future. The only valid use for this function is to handle the two above cases.