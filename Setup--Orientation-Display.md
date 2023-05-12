To rotate right, left, or invert (flip) the display, use one of these commands:

 
`DISPLAY=:0 xrandr --output HDMI-1 --rotate right`



`DISPLAY=:0 xrandr --output HDMI-1 --rotate left`



`DISPLAY=:0 xrandr --output HDMI-1 --rotate inverted`
 

You can also reset the display rotation on a Raspberry Pi 4 with

` `
`DISPLAY=:0 xrandr --output HDMI-1 --rotate normal`
 ``