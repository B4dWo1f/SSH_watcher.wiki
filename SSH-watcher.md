# What it does
The SSH watcher is a set of scripts that periodically scans the /var/log/auth.log file (the file to can be specified in the options) parsing the ssh lines looking for failed attempts of ssh logins or port scans. Once the attacking IPs are identified the scripts use one of many geoip services to geographically locate each IP and plot it in a map.

# How it does it
The transparency of each attack is set based on the time elapsed, so old attacks will dim away while new attacks are plainly visible. For the first 2 hours the transparency is constant and set to its maximum value, after that, it decreases roughly as _1/t_
![](https://github.com/B4dWo1f/SSH_watcher/blob/master/transparency.png)