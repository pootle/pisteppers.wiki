These installation notes are based on a new build of Raspberry Pi OS (32-bit) Lite. They should work on any build of Raspberry Pi OS.

These notes assume that after the build and first boot, **apt update** and **apt upgrade** have been run as well as the usual first setup tasks (password change, network setup, etc.)

## Preparation


`sudo apt install git`

This software uses a couple of modules from my "utils" repository - the setup for this is reproduced here:

```
git clone https://github.com/pootle/pootles_utils.git
cd pootles_utils
sudo python3 setup.py install
cd ~/
```

It also makes life easier to set pigpio to run automatically on boot:

`sudo systemctl enable pigpiod`

Note this only runs the pigpio daemon after a reboot, to run the app before a reboot:

`sudo systemctl start pigpiod`

## Installation

Just clone the repository:

`git clone https://github.com/pootle/pisteppers.git`

Next: Setup a motor configuration file