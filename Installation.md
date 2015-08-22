I will be expanding this very soon to include detailed instructions of the physical device and to include start to finish details on setting up your raspberry pi. 

#### Dependencies
###### Software
- Flask ``` $ pip install flask ```
- SQLAlchemy ``` $ pip install Flask-SQLAlchemy  ```
- PyCrypto ``` $ pip install PyCrypto ```
- GPiO ``` $ sudo apt-get install rpi.gpio ```
- Python 2.7

###### Hardware
- Raspberry Pi (preferable model b+ and above) (functioning with wifi dongle)
- [Relay](http://www.amazon.com/SainSmart-4-CH-4-Channel-Relay-Module/dp/B0057OC5O8/ref=pd_sim_422_3?ie=UTF8&refRID=0W5N4BWDCDYXT46VJ0D5), the video in the connecting your pi section will explain other needs such as wired to connect your relay and pi. 
- Spare wire (I used spare think speaker wire)

You may need to run the above commands as sudo user.
#### Clone

- ``` $ git clone https://github.com/chrisburgin95/pigarage.git ```

#### Start application
To start this application you can do one of the following.
- ``` $ sudo python server.py ```

or you can run

- ``` $ sudo npm start ```

if you have node installed. The nice thing about using npm start is that if there is an error in your application it will restart as soon as the error is resolved.

If all has worked correctly you should be able to navigate to localhost:4000/ and login using the following

    username: admin
    password: default


#### Customizing
##### Master Login
There are several things that need to be done to secure this application. The first is to change the master username and password. This username and password can never be added or removed and does not show up in the user list.

Open "server.py" and change the following information to be your master username and password. Its very important that you do this, if not your application will be vulnerable.

    USERNAME = 'admin'
    PASSWORD = 'default'

After changing this information restart your application and check to make sure that your new login information works.


##### Server Port
Next we want to change what port our application is listening too. At the bottom of the server.py file find the line that says.

    app.run(host='127.0.0.1')

Change the IP address to that of the local ip of your computer. If you now restart your server you can access your server at the following.

    yourserverslocalip:4000/


#### Connecting your PI
``` Both this step and the next step talk about relays under the assumption that you already understand how they work. This guy (skiwithpete) provides a great instructional video on how relays work. ```

Connect your [Relay](http://www.amazon.com/SainSmart-4-CH-4-Channel-Relay-Module/dp/B0057OC5O8/ref=pd_sim_422_3?ie=UTF8&refRID=0W5N4BWDCDYXT46VJ0D5) to the raspberry pi using GPIO pin 4. Checkout [this](http://www.hobbytronics.co.uk/image/data/tutorial/raspberry-pi/gpio-pinout.jpg) chart to figure out which pin is GPIO 4. ``` Note: You want the pin specifically labeled 'GPIO 4'. This chart is for raspberry pi's models B+ and up.



#### Connect to your garage door
This part is fairly simple. Your opener should have a hot wire that when connected to neutral wire will trigger the door to open. I recommend taking a spare piece of wire that is shielded for your protection and trying connecting the two wired together to test if you have found the correct pair.

When you hit the toggle button in the application the relay that is connected to GPIO 4 will trigger and the two wires will be connected for a brief moment, toggling the garage door.


#### Port Forwarding
At this point simply forward port 4000 to the world in your router admin and your ready to go!


#### Keeping Your Application Running After Closing Terminal
We can use screens to keep our application running even after we exit out of terminal.

Install Screen
``` $ sudo apt-get install screen ```

After this is installed type

``` $ screen ```

This will open a screen with lots of text, just press enter. Now it will look like you are back in terminal, but your not. You are currently in a screen. Navigate to your pigarage application folder and start the application using 

``` $ sudo python server.py ```

After this press ``` control + A ``` followed by ``` control + D ```. This will close your screen, but if  you navigate to your server address you will notice its still running. If it is your safe to close your terminal window. To get back to screen simply connect to your pi and type ``` screen ```. This will take you back to where you server is running. 