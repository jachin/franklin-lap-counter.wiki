# Connecting to the lap counter

Plugging it in it shows up as `/dev/ttyUSB0` on Debian GNU/Linux 12 (bookworm) on a Raspberry Pi.

I can communicate with it at 9600 baud. I was able to listen to it with several different programs.

Can I communicate with it at different speeds?
Does that even matter?
What kind of device does it show up at on other operating system?


# Messages from the lap counter

## Heartbeat

These are messages that come through, on my test rig I only have one sensor hooked up.


### Kinda raw version

```
\x01#\t202\t4321\t0\txC249
```

### A little more formatting

```
#   202 4321    0   xC249
```

### What does it all mean?

I think `202` is the sensor ID. I have no idea what the `0` is or what the `xC249` is, but I think `xC249` flags this message as some sort of heartbeat message.

I think the `4321` is the message index that I think resets at the start of a new race.

## Lap

### Kinda raw version
```
\x01@\t202\t4323\t1000813\t20.64\t151\t111\t0\tx5724
```

### A little more formatting

```
@   202 4323    1000813    20.64    151    111    0 x5724
```

### What does it all mean?

I think the `@` means is message about lap. I think the `202` is the sensor ID.

`4323` is that index (I think).

`1000813` is the ID of the transmitter on the RC car (you can see the number on them)

`20.64` is the total time the race has gone on so far.

`151` no idea

`111` no idea

`0` no idea

`x5724` hopefully something that IDs this as a lap message because that's what I'm using it for.

# Messages to the lap counter

## Restart the Race

As far as I know this is the only command you can _send_ to the lap counter

### Raw Bytes

```
b'\x01\x3f\x2c\x32\x33\x32\x2c\x30\x2c\x31\x34\x2c\x30\x2c\x31\x2c\x0d\x0a',
b'\x01\x3f\x2c\x32\x33\x32\x2c\x30\x2c\x32\x34\x2c\x30\x2c\x0d\x0a',
b'\x01\x3f\x2c\x32\x33\x32\x2c\x30\x2c\x39\x2c\x30\x2c\x0d\x0a',
b'\x01\x3f\x2c\x32\x33\x32\x2c\x30\x2c\x31\x34\x2c\x31\x2c\x30\x0d\x0a',
```

### Converted to ASCII

```
?,232,0,14,0,1,
?,232,0,24,0,
?,232,0,9,0,
?,232,0,14,1,0
```

### What does it mean?

I have no idea. I do know `\x01` which starts all the messages is an ASCII control character called "start of heading" so that makes sense. The rest? No idea.

It does seem to work though