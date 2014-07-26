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

  - [https://gist.github.com/vitalk/9893205](https://gist.github.com/vitalk/9893205) - edit /etc/dnsmasq.conf
  - [http://serverfault.com/questions/136332/setting-up-dnsmasq-for-a-local-network](http://serverfault.com/questions/136332/setting-up-dnsmasq-for-a-local-network)
  - [http://askubuntu.com/questions/191226/dnsmasq-failed-to-create-listening-socket-for-port-53-address-already-in-use](http://askubuntu.com/questions/191226/dnsmasq-failed-to-create-listening-socket-for-port-53-address-already-in-use)