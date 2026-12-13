# Decisions

Just keep a raw form of decision making for now, later will bring the polished version...

## Aim for low latency!

Well this is important, a low latency is one of the most important thing to care about. Let's talk about the latency as well, so in simple words I can say that it is a response time, basically the amount of time in which you be getting the response from that agent.

If we talk in human terms, well, we people work with very low latencies. Usually it takes less than 100ms for a person to reply back because our brain just works that fast and processes everything. With tech, that ain't the case always. But still, if we are able to keep its latency less than 500ms, that is brilliant. Even keeping it under 1sec is good tbh.

That's why a numerous decisions and things have to be done for bringing down the latency!

## Why WebRTC?

A real time voice has different networking needs than text. You can't be like waiting for it for damn long. And here are some of options that can be used, along with their downsides:

1. **HTTP/TCP**: Good for texts and request responses, but with audio it got a problem. TCP guarantees that packets arrive in order, but if one of the packets get lost then rest of the packets will be waiting until the order is met, and all this means high latency sometimes. This is called head-of-line blocking.

2. **WebSockets**: These are still better than the above option, but they are still blocked by TCP retransmits under poor networking conditions.

3. **WebRTC/UDP** (Best for us!): Now UDP doesn't guarantee packet order or delivery, means if a packet is lost, it is lost. Now it might sound bad, but works for our usecase because waiting for a packet is worse than just getting done with whatever packets we have. And yea, WebRTC works on top of it with a smart handling.

### WebRTC features

It uses the following stuff:

- **Opus Codec**: It is a codec optimized for speech that compresses audio efficiency.
- **Packet timestamps**: Each packet contains a timestamp so the receiver knows when to play it.
- **Jitter Buffer**: It smooths out timings variations when packets arrive at uneven intervals.
- **Adaptive bitrate**: Adjusts audio quality on the fly based on network conditions.

All of this for adding up to our low-latency!