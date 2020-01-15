## Measuring the End-to-end Transmission Delay

The actual end-to-end delay of every SRT data packet can be measured.
The measurement can be used to:
1. Estimate the actual end-to-end delay of every SRT data packet.
2. Validate the deviation of the end-to-end delay. SRT TSBPD mechanism should fix the end-to-end delay withing a small range, equal to RTT/2 + latency,

Two srt-xtransmit instances can be used to measure the end-to-end transmission delay.
The receiver prints the difference between the packet creation time and the packet reading time (from SRT socket of the receiver).

Important is to have clocks on both peers synchronized. If clocks are not synchronized, then the clock difference will be included in the measured delay value.

Refer to the documentation on [SRT Latency](https://maxsharabayko.github.io/srtcookbook/protocol/tsbpd/latency/)


### Sender

```
set ip=127.0.0.1
set port=4200
set latency=120
set sndbuf=1000000000
srt-xtransmit generate "srt://%ip%:%port%?sndbuf=%sndbuf%&latency=%latency%" --msgsize 1316 --timestamp --sendrate 100kbps --duration 10s
```

Sender sends SRT packets with an artificially generated payload. The system time of the packet creation time is written to the payload of each packet. This behavior is turned on by specifying the `--timestamp` flag.
The `--sendrate` option defined the frequrency of the packets generation and sending.

### Receiver

```
set ip=
set port=4200
set latency=120
set rcvbuf=1000000000
srt-xtransmit receive "srt://%ip%:%port%?rcvbuf=%rcvbuf%&latency=%latency%" --msgsize 1316 --timestamp
```

Then receiver receives the packet, reads the timestamp from the payload, compares to its local system time and prints the difference to `stdout`. This behavior is turned on by specifying the `--timestamp` flag.

Important is to have clocks on both peers synchronized. So best results I've seen in Azure. If clocks are not synchronized, then you will see some latency value, that includes the difference in clock. But it still can be used to measure the "constantness" of the end-to-end delay.