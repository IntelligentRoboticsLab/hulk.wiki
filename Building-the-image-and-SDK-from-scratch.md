# Building the image and SDK from scratch

make a folder `hulks-dnt/`
```
$ mkdir hulks-dnt/
$ cd hulks-dnt/
```

clone hulk, meta-hulks and meta-nao repositories
```
$ git clone https://github.com/HULKs/hulk/
$ git clone https://github.com/HULKs/meta-hulks/
$ git clone https://github.com/HULKs/meta-nao/
```

install kas
```
$ python3 -m pip install kas
```

download repos in meta-hulks/kas-project.yml
```
$ python3 -m kas checkout meta-hulks/kas-project.yml
```

The NAO v6 uses LoLA and HAL for communication with the chestboard. All these binaries and libraries necessary to operate the NAO properly are shipped with the .opn RoboCupper image (`nao-2.8.5.11_ROBOCUP_ONLY_with_root.opn`) which can be found in the shared DNT Google Drive. To extract the necessary binaries the extract_binaries.sh script is used. This script fetches all binaries from inside the RoboCupper image and collects them in an archive for the upcoming build phase. 

First, move the image  to `meta-nao/recipes-support/aldebaran/`, then run:
```
$ cd meta-nao/recipes-support/aldebaran/
$ mkdir -p aldebaran-binaries
$ ./extract_binaries.sh -o aldebaran-binaries/aldebaran_binaries.tar.gz 
```

Open the kas shell 
```
$ cd hulks-dnt/
$ python3 -m kas shell meta-hulks/kas-project.yml
```

Build image
```
$ bitbake nao-image
```

Build SDK
```
$ bitbake -c populate_sdk nao-image
```

## Some extra steps if we are using the `https://github.com/HULKs/*/` repos instead of `https://github.com/IntelligentRoboticsLab/*/` (This shouldn't be needed!)

### FOR BUILDING IMAGE & SDK DIRECTLY FROM HULKS REPO: ALL DNT CHANGES  
*hulks-dnt/meta-hulks/recipes-hulks/network-config/network-config/configure_network:* Change all IPs to correct team number from 24 to 8 (ex. 10.1.24.x to 10.1.8.x)

*hulks-dnt/meta-hulks/recipes-hulks/network-config/network-config/id_map.json:* Change all hardware IDs and names to match with our robots and robot numbers (current IDs can be found [here](https://github.com/IntelligentRoboticsLab/DNT2013/wiki/Nao-administration)). Make sure to have the robot number start from the 8th character in the name (ex. `dntnao#22` for robot 22)

*/home/robolab/hulks-dnt/meta-nao/recipes-conf/nao-wifi-conf/nao-wifi-conf/\*.psk:* Optionally change wifi settings. Default should be fine because our field router is called `SPL_A` with password `Nao?!Nao?!`, but you might want to set autoconnect to `true` so you don't need to use a wired connection to enable a wifi network.  

*meta-hulks/conf/distro/HULKs-OS.conf:* Optionally change the image/sdk version and distro name. If the `DISTRO` variable is changed this must be reflected by changing the file name from `HULKs-OS.conf` to `<new distro name>.conf` and changing the distro name in `meta-hulks/kas-project.yml`.

### FOR RUNNING FRAMEWORK DIRECTLY FROM HULKS REPO: ALL DNT CHANGES  

*hulks-dnt/hulk/crates/spl_network/src/lib.rs:* Set `HULKS_TEAM_NUMBER` from 24 to 8.  

*hulks-dnt/hulk/tools/pepsi/src/parsers.rs:* A couple places where we need to change a hardcoded 24 to 8.  

*hulks-dnt/hulk/tools/twix/src/completion_edit.rs:* A couple places where we need to change a hardcoded 24 to 8.

*hulks-dnt/hulk/etc/configuration/hardware_ids.json:* Replace the robot numbers & hardware IDs with our ones. (current IDs can be found [here](https://github.com/IntelligentRoboticsLab/DNT2013/wiki/Nao-administration))