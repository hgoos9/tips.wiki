# ffplay with ssh and pipe


## codec format
https://gist.github.com/yuvadm/29b8addccbbc376b5bb5


```
ssh ai-test "ffmpeg -i apink_10s.mp4 -c:v copy -an -f nut pipe:1" | ffplay -i pipe:0

or 

ssh ai-test "ffmpeg -i apink_10s.mp4 -c:v copy -an -f nut -" | ffplay -i -
```

## raw format

https://ottverse.com/ffmpeg-convert-avi-mp4-to-yuv-raw-playback-yuv-ffplay/

* yuv

```
ssh utmub "cat lg_gray.yuv" | ffplay -f rawvideo -pixel_format gray -video_size 3840x2160 -framerate 2 -i -

```

* rgb

```
ssh ai-test "cat service_example/interlaced_10s_736x480_black.rgb" | ffplay -f rawvideo -pixel_format rgb24 -video_size 736x480 -i -

```