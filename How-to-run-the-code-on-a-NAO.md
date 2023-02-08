## Pepsi
The framework can be ran through Pepsi. Pepsi is a tool that can be used to configure, set up, and deploy NAO robots. The `--help` flag can be used to get an overview of Pepsi's capabilities, which includes the sub-commands for tasks such as connecting to a NAO shell via `ssh`, controlling the `hulk` framework, and configuring the wireless network on the NAO.
```
./pepsi help
```

## To get the the code running on a NAO, the following steps can be used:
First, we need to compile the code. The code needs to compiled with the `--target nao` flag, because it uses a different computer architecture and needs some special configuration. To compile for simulation, you can leave this flag out. 
```
./pepsi build --target nao
```
After compilation has succeeded, the code needs to be uploaded to the robot. You can refer to a robot by their number (ex. 22 for wired, 22w for wireless, robot number is 22) or their IP. The NAO will automatically connect to the wireless network in the Robolab, so it is easiest to use `20w` if you want to connect to robot number 20. The robot number can be found on the sticker on their head.
```
./pepsi upload <number>
```

The robot should now be ready for play.

## WSL fixes
When bringing this into practice there have been found some issues with WSL.

### LD_LIBRARY_PATH
When having an error about LD_LIBRARY_PATH, you can get past the error using the following command.
```
unset LD_LIBRARY_PATH
```

### Windows Path

Create a /etc/wsl.conf file, add these lines:
```
[interop]
appendWindowsPath=false
```
https://github.com/microsoft/WSL/issues/5208
## Gameplay
TODO