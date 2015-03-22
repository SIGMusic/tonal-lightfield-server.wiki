Raspberry Pi computers are well suited to running the interactive light server. These instructions will help you install the dependencies and get everything working properly.

Note: These instructions are based on the original Raspberry Pi Model B. They have not been tested start to finish yet.

1. Set up Raspbian and connect to Ethernet or WiFi.
    - In the initial raspi-config, the hostname you set will be the name you use to access the Pi from the web
    - Make sure to change the default password!
2. Update your packages: `sudo apt-get update && sudo apt-get upgrade`
3. Install avahi to access the server from hostname.local, where hostname is the name of your Pi: `sudo apt-get install avahi-daemon`
4. Install PHP and Apache: `sudo apt-get install apache2 php5`
    - You should be able to see "It works!" from http://hostname.local at this point
5. Download the repository and point Apache at it:
    - `mkdir ~/GitHub`
    - `cd ~/GitHub`
    - `git clone https://github.com/SIGMusic/tonal-lightfield-server.git`
    - `sudo rm -r /var/www`
    - `sudo ln -s ~/GitHub/tonal-lightfield-server/public /var/www`
    - You should see the light scripting page from http://hostname.local at this point
6. Install Bluetooth and PyBluez: `sudo apt-get install bluetooth bluez-utils blueman python-bluez`
7. Get the Bluetooth addresses of the lights: `hcitool scan`
8. Pair with each light: `sudo bluetooth-agent 1234 <address>`, replacing `<address>` with each address from the previous step
9. Profit!