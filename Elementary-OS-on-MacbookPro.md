- Boot: Brightness and Keyboard Backlight  
  Add this to `/etc/rc.local`

  ```
  echo 9 > /sys/class/backlight/apple_backlight/brightness
  echo 0 > /sys/class/leds/smc::kbd_backlight/brightness
  ```
- Fonts:

  ```
  $ sudo apt-get install ttf-mscorefonts-installer
  $ cd /etc/fonts/conf.d
  $ sudo rm 10-hinting-slight.conf
  $ sudo ln -s ../conf.avail/10-hinting-full.conf .
  $ sudo ln -s ../conf.avail/10-sub-pixel-rgb.conf .
  $ sudo dpkg-reconfigure fontconfig
  ```
