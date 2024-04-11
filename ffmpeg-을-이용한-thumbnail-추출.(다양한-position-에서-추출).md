# ffmpeg 을 이용한 thumbnail 추출.(다양한 position 에서 추출)


[Create a thumbnail image every X seconds of the video     – FFmpeg 
](https://trac.ffmpeg.org/wiki/Create%20a%20thumbnail%20image%20every%20X%20seconds%20of%20the%20video)

https://superuser.com/questions/1739297/ffmpeg-and-creating-a-single-image-made-up-of-a-grid-of-thumbnails-from-a-video

https://stackoverflow.com/questions/49259648/how-to-generate-tile-with-video-thumbnails-with-right-timecode

https://superuser.com/questions/625189/combine-multiple-images-to-form-a-strip-of-images-ffmpeg


## -ss 및 -frames 으로 thumbnail파일 생성후 tile filter 이용
* 특정 시간을 지정하여 thumbnail 추출.

* 추출한 thumbnail을 tile 필터를 이용하여 하나의 jpg로 만듦.

* 가장 빠른 방법임.

```
ffmpeg -ss 100 -i long_time.mp4 -frames:v 1 -s 400x224 img10.jpg -y
ffmpeg -ss 200 -i long_time.mp4 -frames:v 1 -s 400x224 img20.jpg -y
ffmpeg -ss 300 -i long_time.mp4 -frames:v 1 -s 400x224 img30.jpg -y
ffmpeg -ss 400 -i long_time.mp4 -frames:v 1 -s 400x224 img40.jpg -y
ffmpeg -ss 500 -i long_time.mp4 -frames:v 1 -s 400x224 img50.jpg -y
ffmpeg -ss 600 -i long_time.mp4 -frames:v 1 -s 400x224 img60.jpg -y
ffmpeg -i img%01d0.jpg -vf "tile=6x1" out.jpg -y
```


## fps video filter
* 원본파일이 크면 느림.

```
Output one image every second, named out1.png, out2.png, out3.png, etc.

ffmpeg -i input.flv -vf fps=1 out%d.png

Output one image every minute, named img001.jpg, img002.jpg, img003.jpg, etc. The %03d dictates that the ordinal number of each output image will be formatted using 3 digits.

ffmpeg -i myvideo.avi -vf fps=1/60 img%03d.jpg

Output one image every ten minutes:

ffmpeg -i test.flv -vf fps=1/600 thumb%04d.bmp
```



## select video filter
* 원본파일이 크면 느림.

```
Output one image for every I-frame:

ffmpeg -i input.flv -vf "select='eq(pict_type,PICT_TYPE_I)'" -vsync vfr thumb%04d.png
```



## example



```
#ffmpeg -ss 10 -i 1min_3840x2160_h264.mp4 -frames:v 1 -s 200x112 img10.jpg -y
#ffmpeg -ss 20 -i 1min_3840x2160_h264.mp4 -frames:v 1 -s 200x112 img20.jpg -y
#ffmpeg -ss 30 -i 1min_3840x2160_h264.mp4 -frames:v 1 -s 200x112 img30.jpg -y
#ffmpeg -ss 40 -i 1min_3840x2160_h264.mp4 -frames:v 1 -s 200x112 img40.jpg -y
#ffmpeg -ss 50 -i 1min_3840x2160_h264.mp4 -frames:v 1 -s 200x112 img50.jpg -y
#ffmpeg -ss 60 -i 1min_3840x2160_h264.mp4 -frames:v 1 -s 200x112 img60.jpg -y
#ffmpeg -i img%01d0.jpg -vf "tile=6x1" out.jpg -y




#ffmpeg -ss 10 -i 1min_3840x2160_h264.mp4  -frames:v 1 -s 100x56 img10.jpg -y
#ffmpeg -ss 20 -i 1min_3840x2160_h264.mp4  -frames:v 1 -s 100x56 img20.jpg -y
#ffmpeg -ss 30 -i 1min_3840x2160_h264.mp4  -frames:v 1 -s 100x56 img30.jpg -y
#ffmpeg -ss 40 -i 1min_3840x2160_h264.mp4  -frames:v 1 -s 100x56 img40.jpg -y
#ffmpeg -ss 50 -i 1min_3840x2160_h264.mp4  -frames:v 1 -s 100x56 img50.jpg -y
#ffmpeg -ss 60 -i 1min_3840x2160_h264.mp4  -frames:v 1 -s 100x56 img60.jpg -y
#ffmpeg -i img%01d0.jpg -vf "tile=6x1" out.jpg -y




#ffmpeg -ss 337  -i 34min.mp4 -frames:v 1 -s 200x112 img10.jpg -y
#ffmpeg -ss 674  -i 34min.mp4 -frames:v 1 -s 200x112 img20.jpg -y
#ffmpeg -ss 1011 -i 34min.mp4 -frames:v 1 -s 200x112 img30.jpg -y
#ffmpeg -ss 1348 -i 34min.mp4 -frames:v 1 -s 200x112 img40.jpg -y
#ffmpeg -ss 1685 -i 34min.mp4 -frames:v 1 -s 200x112 img50.jpg -y
#ffmpeg -ss 2022 -i 34min.mp4 -frames:v 1 -s 200x112 img60.jpg -y
#ffmpeg -i img%01d0.jpg -vf "tile=6x1" out.jpg -y



#ffmpeg -ss 337  -i 34min.mp4 -frames:v 1 -s 400x224 img10.jpg -y
#ffmpeg -ss 674  -i 34min.mp4 -frames:v 1 -s 400x224 img20.jpg -y
#ffmpeg -ss 1011 -i 34min.mp4 -frames:v 1 -s 400x224 img30.jpg -y
#ffmpeg -ss 1348 -i 34min.mp4 -frames:v 1 -s 400x224 img40.jpg -y
#ffmpeg -ss 1685 -i 34min.mp4 -frames:v 1 -s 400x224 img50.jpg -y
#ffmpeg -ss 2022 -i 34min.mp4 -frames:v 1 -s 400x224 img60.jpg -y
#ffmpeg -i img%01d0.jpg -vf "tile=6x1" out.jpg -y




ffmpeg -ss 100 -i long_time.mp4 -frames:v 1 -s 400x224 img10.jpg -y
ffmpeg -ss 200 -i long_time.mp4 -frames:v 1 -s 400x224 img20.jpg -y
ffmpeg -ss 300 -i long_time.mp4 -frames:v 1 -s 400x224 img30.jpg -y
ffmpeg -ss 400 -i long_time.mp4 -frames:v 1 -s 400x224 img40.jpg -y
ffmpeg -ss 500 -i long_time.mp4 -frames:v 1 -s 400x224 img50.jpg -y
ffmpeg -ss 600 -i long_time.mp4 -frames:v 1 -s 400x224 img60.jpg -y
ffmpeg -i img%01d0.jpg -vf "tile=6x1" out.jpg -y




#ffmpeg -i 34min.mp4 -vf fps=6/2022  -s 200x112 img%03d.jpg -y


#ffmpeg -ss 10 -i 1min_3840x2160_h264.mp4  -frames:v 1 -s 200x112 10s.jpg -y
#ffmpeg -ss 30 -i 1min_3840x2160_h264.mp4  -frames:v 1 -s 200x112 30s.jpg -y
#ffmpeg -ss 50 -i 1min_3840x2160_h264.mp4  -frames:v 1 -s 200x112 50s.jpg -y
#ffmpeg -i img%01d0.jpg -vf "tile=3x1" out.jpg -y



#ffmpeg -i 1min_3840x2160_h264.mp4 -vf fps=6/60  -s 200x112 img%03d.jpg -y



#ffmpeg -i 1min_3840x2160_h264.mp4 -vf thumbnail=n=100 -s 200x112 thumb%04d.jpg -y



#### eventy 10 sec(0.1 frame is 1frame per 10sec)
#ffmpeg -i 1min_3840x2160_h264.mp4 -vf "fps=6/60,scale=200x112,tile=6x1" out.jpg -y


#### gen thumbnail in every 240(1441(24fps*60sec)/6) frame(include first frame)
#ffmpeg -i 1min_3840x2160_h264.mp4 -frames 1 -vf "select=not(mod(n\,240)),scale=200x112,tile=6x1" out.jpg -y

#### gen thumbnail in every 240((1441-1)/6=240) frame(not include first frame)
#ffmpeg -i 1min_3840x2160_h264.mp4 -frames 1 -vf "select=not(mod(n+1\,240)),scale=200x112,tile=6x1" out.jpg -y
#ffmpeg -i 1min_3840x2160_h264.mp4 -frames 1 -vf "select=not(mod(n+1\,1)),scale=200x112,tile=6x1" out.jpg -y


#### gen thumbnail in every 240((1441-1)/6=240) frame(not include first frame)
#ffmpeg -i 1min_3840x2160_h264.mp4 -frames 1 -vf "select=not(mod(n+1\,240)),scale=200x112,tile=6x1" out.jpg -y
#ffmpeg -i 1min_3840x2160_h264.mp4 -frames 1 -vf "select=not(mod(n+1\,1)),scale=200x112,tile=6x1" out.jpg -y



#### gen thumbnail in every 480((1441-1)/3=480) frame(not include first frame)
#ffmpeg -i 1min_3840x2160_h264.mp4 -frames 1 -vf "select=not(mod(n+1\,480)),scale=200x112,tile=3x1" out.jpg -y



#ffmpeg -i apink_60s.mp4 -frames 1 -vf "select=not(mod(n\,240)),scale=200x112,tile=6x1" out.jpg -y

```



