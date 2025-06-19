# Connecting to the lap counter

Plugging it in it shows up as `/dev/ttyUSB0` on Debian GNU/Linux 12 (bookworm) on a Raspberry Pi.

I can communicate with it at 9600 baud. I was able to listen to it with several different programs.

Can I communicate with it at different speeds?
Does that even matter?
What kind of device does it show up at on other operating system?


# Messages from the lap counter

## Heartbeat

These are messages that come through, on my test rig I only have one sensor hooked up.

```
Kinda raw version

\x01#\t202\t4321\t0\txC249


A little more formatting

#   202 4321    0   xC249
```

```
Hardware message: {'type': 'debug', 'message': 'Read line: None'}
Hardware message: {'type': 'debug', 'message': 'Read line: \x01@\t202\t4320\t1000813\t14.02\t255\t111\t0\tx5724'}
Hardware message: {'type': 'lap', 'racer_id': 1000813, 'sensor_id': 202, 'lap_time': 14.02}
Hardware message: {'type': 'debug', 'message': 'Read line: \x01#\t202\t4321\t0\txC249'}
Hardware message: {'type': 'heartbeat'}
Hardware message: {'type': 'debug', 'message': 'Read line: None'}
Hardware message: {'type': 'debug', 'message': 'Read line: None'}
Hardware message: {'type': 'debug', 'message': 'Read line: None'}
Hardware message: {'type': 'debug', 'message': 'Read line: None'}
Hardware message: {'type': 'debug', 'message': 'Read line: \x01#\t202\t4322\t0\txC249'}
Hardware message: {'type': 'heartbeat'}
Hardware message: {'type': 'debug', 'message': 'Read line: \x01@\t202\t4323\t1000813\t20.64\t151\t111\t0\tx5724'}
Hardware message: {'type': 'lap', 'racer_id': 1000813, 'sensor_id': 202, 'lap_time': 20.64}
Hardware message: {'type': 'debug', 'message': 'Read line: None'}
Hardware message: {'type': 'debug', 'message': 'Read line: None'}
Hardware message: {'type': 'debug', 'message': 'Read line: None'}
Hardware message: {'type': 'debug', 'message': 'Read line: None'}
Hardware message: {'type': 'debug', 'message': 'Read line: \x01#\t202\t4324\t0\txC249'}
Hardware message: {'type': 'heartbeat'}
Hardware message: {'type': 'debug', 'message': 'Read line: \x01@\t202\t4325\t1000813\t25.21\t255\t111\t0\tx5724'}
Hardware message: {'type': 'lap', 'racer_id': 1000813, 'sensor_id': 202, 'lap_time': 25.21}
Hardware message: {'type': 'debug', 'message': 'Read line: None'}
Hardware message: {'type': 'debug', 'message': 'Read line: None'}
Hardware message: {'type': 'debug', 'message': 'Read line: None'}
Hardware message: {'type': 'debug', 'message': 'Read line: None'}
Hardware message: {'type': 'debug', 'message': 'Read line: \x01#\t202\t4326\t0\txC249'}
Hardware message: {'type': 'heartbeat'}
Hardware message: {'type': 'debug', 'message': 'Read line: \x01@\t202\t4327\t1000813\t30.38\t255\t111\t0\tx5724'}
Hardware message: {'type': 'lap', 'racer_id': 1000813, 'sensor_id': 202, 'lap_time': 30.38}
Hardware message: {'type': 'debug', 'message': 'Read line: None'}
Hardware message: {'type': 'debug', 'message': 'Read line: None'}
Hardware message: {'type': 'debug', 'message': 'Read line: None'}
Hardware message: {'type': 'debug', 'message': 'Read line: None'}
Hardware message: {'type': 'debug', 'message': 'Read line: \x01#\t202\t4328\t0\txC249'}
Hardware message: {'type': 'heartbeat'}
Hardware message: {'type': 'debug', 'message': 'Read line: None'}
Hardware message: {'type': 'debug', 'message': 'Read line: None'}
Hardware message: {'type': 'debug', 'message': 'Read line: None'}
```