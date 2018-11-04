# What it does
The SSH watcher is a set of scripts that periodically scans the /var/log/auth.log file (the file to can be specified in the options) parsing the ssh lines looking for failed attempts of ssh logins or port scans. Once the attacking IPs are identified the scripts use one of many geoip services to geographically locate each IP and plot it in a map.

# How it does it
![Change in transparency with time](https://www.dropbox.com/s/mzmx5j491i07q5b/transparency.png?dl=0)