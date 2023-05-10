Convert .mov to raw Video .bin: (used for WS only?)

```
ffmpeg -i TM.mov -vf "scale=192:160" -pix_fmt rgb24 -r 30 -f rawvideo TM.bin
```

playback of video:

```
sudo ./video-viewer ../../Videos/TM.mov  --led-slowdown-gpio=2 --led-rows=32 --led-cols=64  --led-chain=5 --led-parallel=3 --led-pixel-mapper=V-mapper -f
```
