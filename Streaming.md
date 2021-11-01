## Raspicam | Netcat
_Found to generally have a low latency_

`raspivid -b 4000000 -t 0 -o - | nc -l -p 5000`

Client Using ffplay:

`$ ffplay tcp://x.x.x.x:500`



## Streaming with VLC
**_Introduces significant latency_**
`raspivid -o - -t 0 -w 800 -h 600 -fps 12  | cvlc -vvv stream:///dev/stdin --sout '#rtp{sdp=rtsp://:8080/}' :demux=h264`

From VLC on the client side: Media > Network (or Ctrl-n)
`rtsp://raspberrypi:8080/`

