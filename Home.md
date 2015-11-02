Welcome to the phposm wiki!

# Installation

## Dependencies
* tmux
* php5-xmlrpc
* php5-curl

## Configuration
* Allow apache to run tmux as root (be carefull with this option)
Add a file /etc/sudoers.d/phposm containing : 

`www-data ALL=(ALL) NOPASSWD: /usr/bin/tmux`

Check if the line `includedir /etc/sudoers.d` is uncommented in /etc/sudoers

You can replace /usr/bin/tmux with a shell script that will check commands before sending them (more secure).

* Define a default shell for tmux to every user
Add a file /home/username/.tmux.conf containing : 

`set -g default-shell '/bin/bash'`

* Rename and fill the "config.php.example" file and put it outside the web root.
ie: if your php script is inside /var/www/mysite/htdocs, put the file in /var/www/mysite

* Change the path to your config.php file in the includes of the files : 
 * xmlrpc/index.php
 * archive/index.php

`include('../../config.php');`

* Follow this scrict folders organization for every user using OpenSimulator : 

```
/home/username/opensimulator
/home/username/opensimulator/oar
/home/username/opensimulator/iar
/home/username/opensimulator/sims
/home/username/opensimulator/sims/mysim.sim
/home/username/opensimulator/sims/mysim.sim/etc
/home/username/opensimulator/sims/mysim.sim/etc/OpenSim.exe.config
/home/username/opensimulator/sims/mysim.sim/etc/OpenSim.ini
/home/username/opensimulator/sims/mysim.sim/etc/Regions.ini
/home/username/opensimulator/sims/mysim.sim/bin
/home/username/opensimulator/sims/mysim.sim/bin/OpenSim.exe
/home/username/opensimulator/sims/mysim.sim/log
/home/username/opensimulator/sims/mysim.sim/log/OpenSim.log
/home/username/opensimulator/sims/mysim.sim/log/OpenSimStats.log
/home/username/opensimulator/sims/mysim.sim/log/tmux.log
```

Use symlinks for OpenSimulator config files : 

```
cd /home/username/opensimulator/sims/mysim.sim/bin
rm OpenSim.ini
rm OpenSim.exe.config
ln -s ../etc/OpenSim.ini .
ln -s ../etc/OpenSim.exe.config .
cd Regions
rm Regions.ini
ln -s ../../etc/Regions.ini .
```
Use this OpenSim.exe.config file to put the logs in the log folder : 
[[OpenSim.exe.config file|OpenSim.exe.config]]

# Use
See the [[xmlrpc-methods|xmlrpc-methods]] page for xmlrpc methods available.