http://techedemic.com/2014/08/04/raspberry-pi-disable-screensaver-blank-screen/

`sudo nano /etc/X11/xinit/xinitrc`  
Edit the /etc/X11/xinit/xinitrc file and add the following three lines at the bottom of the file  
> xset s off # don't activate screensaver  
> xset -dpms # disable DPMS (Energy Star) feature  
> xset s noblank # don't blank the video device  

http://www.raspberry-projects.com/pi/pi-operating-systems/raspbian/screensaver

`sudo nano /home/pi/.config/lxsession/LXDE-pi/autostart`  
Comment out the screensaver line, e.g.:  
>#@xscreensaver -no-splash  

Then add these lines:  
>#Disable screensaver:  
>@xset s noblank  
>@xset s off  
>@xset -dpms  

`sudo nano /etc/kbd/config`  
Find the following lines and set the values accordingly:
>BLANK_TIME=0  
>BLANK_DPMS=off  
>POWERDOWN_TIME=0  
