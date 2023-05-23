Convert .mov to raw Video .bin: (used for WS only?)

```
ffmpeg -i TM.mov -vf "scale=192:160" -pix_fmt rgb24 -r 30 -f rawvideo TM.bin
```

playback of video:

```
sudo ./video-viewer ../../Videos/TM.mov  --led-slowdown-gpio=2 --led-rows=32 --led-cols=64  --led-chain=5 --led-parallel=3 --led-pixel-mapper=V-mapper -f
```


conversion of videos to image-stream: (all options should be the same like used for playback)
```
video-viewer --led-slowdown-gpio=2 --led-rows=32 --led-cols=64 --led-chain=4 --led-parallel=2  --led-pixel-mapper='Rotate:180;V-mapper:Z' --led-rgb-sequence='BGR' -T4 red.mov -O red3.stream
```

playback of image-stream (should have same options like ab0ve)
```
sudo led-image-viewer  --led-slowdown-gpio=2 --led-rows=32 --led-cols=64 --led-chain=4 --led-parallel=2 --led-pixel-mapper='Rotate:180;V-mapper:Z' --led-rgb-sequence='BGR' {video_file}
```
