This page is devoted to solving bugs related to this.
## Raspberry Pi Related
- Some wifi dongles like to go to sleep after a set time. This can be a problem, [this link](http://electronut.in/preventing-raspberry-pi-wifi-from-going-into-sleep-mode/) explains a simple solution.
- [Setting Up A Static IP](http://elinux.org/RPi_Setting_up_a_static_IP_in_Debian)



## Linux Related
#### Keeping Your Application running after you close terminal
We can use screens to keep our application running even after we exit out of terminal.

Install Screen ``` $ sudo apt-get install screen ```

After this is installed type

``` $ screen ```

This will open a screen with lots of text, just press enter. Now it will look like you are back in terminal, but your not. You are currently in a screen. Navigate to your pigarage application folder and start the application using

``` $ sudo python server.py ```

After this press ``` control + A ``` followed by ``` control + D. ``` This will close your screen, but if you navigate to your server address you will notice its still running. If it is your safe to close your terminal window. To get back to screen simply connect to your pi and type screen. This will take you back to where you server is running.
