## Raspicam | Netcat
_Found to generally have a low latency_

`raspivid -b 4000000 -t 0 -o - | nc -l -p 5000`

Client Using ffplay (warning, ffplay introduces latency):

`$ ffplay tcp://x.x.x.x:5000`



## Streaming with VLC
**_Introduces significant latency_**
`raspivid -o - -t 0 -w 800 -h 600 -fps 12  | cvlc -vvv stream:///dev/stdin --sout '#rtp{sdp=rtsp://:8080/}' :demux=h264`

From VLC on the client side: Media > Network (or Ctrl-n)
`rtsp://raspberrypi:8080/`

## Python Picamera Library
[This recipe](https://picamera.readthedocs.io/en/latest/recipes2.html#web-streaming) from Picamera read-the-docs dot io
produces a low latency, high bandwidth mjpg stream with some simple html. (~2,120,000 B/sec).

This would not be ideal for a preview, where higher-def was recorded, but if the purpose is to live-stream, this could work.

Viewing in the browser is easy, clear and low-latency. It does freeze occasionally and a browser refresh resets it.
You can also view it with VLC with `$ vlc http://ip_address:8000/stream.mjpg`, and it should work with anything that can decode that.

