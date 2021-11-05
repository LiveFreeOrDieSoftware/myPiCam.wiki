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

## FFMPEG notes
[From....](https://superuser.com/questions/999400/how-to-use-ffmpeg-to-extract-live-stream-into-a-sequence-of-mp4)

Capturing a stream

`ffmpeg -i rtmp://source.com/live/stream -r 5 -t 60 c:\test.mp4`

Capturing a stream in a series of files with minimal loss:

`ffmpeg -i rtmp://source.com/live/stream -c copy -flags +global_header -f segment -segment_time 60 -segment_format_options movflags=+faststart -reset_timestamps 1 test%d.mp4`

`ffmpeg -i http://10.0.0.12:8000/stream.mjpg -c copy -flags +global_header -f segment -segment_time 60 -segment_format_options movflags=+faststart -reset_timestamps 1 test_ffmpeg%d.mp4`

`ffmpeg -i http://192.168.100.164:8000/stream.mjpg -i http://10.0.0.12:8000/stream.mjpg -i http://10.0.0.11:8000/stream.mjpg -i http://10.0.0.32:8000/stream.mjpg -filter_complex "nullsrc=size=640x480 [base]; [0:v] setpts=PTS-STARTPTS, scale=320x240 [upperleft]; [1:v] setpts=PTS-STARTPTS, scale=320x240 [upperright]; [2:v] setpts=PTS-STARTPTS, scale=320x240 [lowerleft]; [3:v] setpts=PTS-STARTPTS, scale=320x240 [lowerright]; [base][upperleft] overlay=shortest=1 [tmp1]; [tmp1][upperright] overlay=shortest=1:x=320 [tmp2]; [tmp2][lowerleft] overlay=shortest=1:y=240 [tmp3]; [tmp3][lowerright] overlay=shortest=1:x=320:y=240"  -c:v libx264 output3.mkv`

## Python Picamera Library
[This recipe](https://picamera.readthedocs.io/en/latest/recipes2.html#web-streaming) from Picamera read-the-docs dot io
produces a low latency, high bandwidth mjpg stream with some simple html. (~2,120,000 B/sec).

This would not be ideal for a preview, where higher-def was recorded, but if the purpose is to live-stream, this could work.

Viewing in the browser is easy, clear and low-latency. It does freeze occasionally and a browser refresh resets it.
You can also view it with VLC with `$ vlc http://ip_address:8000/stream.mjpg`, and it should work with anything that can decode that.

