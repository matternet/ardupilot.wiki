## Overview
DO NOT DO WHILE VEHICLE IS IN FLIGHT
1. Spacebridge into BBB of the appropriate vehicle
1. remove old versions of arducopter
1. Download px4_uploader
1. Download correct release of arducopter
1. shutdown all services
1. upload release using px4_uploader


## Commands
```bash
rm arducopter.px4
wget https://raw.githubusercontent.com/ArduPilot/PX4Firmware/8d505a020154e4e59f50b34735f9739b6f36b800/Tools/px_uploader.py
wget https://github.com/matternet/ardupilot/releases/download/<MTTR RELEASE NAME>/arducopter.px4
sudo supervisorctl stop all
python px_uploader.py --baud-bootloader 115200 --baud-flightstack 57600 --port /dev/ttyS2 arducopter.px4
sudo supervisorctl start all
```
