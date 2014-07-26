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
  $ sudo ln -s ../conf.avail/10-sub-pixel-rgb.conf .
  $ sudo dpkg-reconfigure fontconfig
  ```
- Switch off Earphone jack's red light: `amixer set IEC958 off`

- dnsmasq

  - [http://www.addlime.com/blog/web-development/setting-up-a-tld/](http://www.addlime.com/blog/web-development/setting-up-a-tld/)