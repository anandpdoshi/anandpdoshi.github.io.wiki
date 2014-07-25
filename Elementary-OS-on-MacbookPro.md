- Boot: Brightness and Keyboard Backlight  
  Add this to `/etc/rc.local`

  ```
   echo 9 > /sys/class/backlight/apple_backlight/brightness
   echo 0 > /sys/class/leds/smc::kbd_backlight/brightness
  ```


