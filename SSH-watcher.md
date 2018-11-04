# What it does
The SSH watcher is a set of scripts that periodically scans the /var/log/auth.log file (the file to can be specified in the options) parsing the ssh lines looking for failed attempts of ssh logins or port scans. Once the attacking IPs are identified the scripts use one of many geoip services to geographically locate each IP and plot it in a map.

# How it does it
## ssh.py
This script first looks for the sshd entries in an auth.log file to reduce the number of lines to deal with (at the moment using grep). Among these lines, the script parses (code in parse.py) the lines looking for different strings such as "Failed password", "Invalid user" and "Connection closed by" to store the failed login attempts. It looks for "reverse mapping checking getaddrinfo" and "Did not receive identification string from" for other kind of attacks.
The results are saved in "attacks.npy", as four columns:
latitude, longitude, number of attacks, "time since the attack"
The last column is not exactly the time since the attack but the inverse of the time (1/time) in seconds which is maxed to 1 wherever it exceeds that value.

To avoid looking repeatedly for the geo-information of the same IPs, the script keeps a "backup" with each ip, the geographic information and the date where that info was stored. After a certain threshold (Ndays) the information is refreshed again from the web.


## plot_attacks.py
A grid data about the elevation of the terrain all over the world is stored in mundo.npy. It is already plotted in mundo.png and can be plotted again (with more data, or a different interpolation, for instance) uncommenting the corresponding section. For now, the image is the following:
![Physical representation of the world](mundo.png)

This script also creates a transparent png image with red dots in the (lon,lat) points where the attacks took place. The size of the points is proportional to the number of attacks and the transparency is proportional to the inverse of the time since the attack as shown in the image bellow.
![Change in the transparency with time](transparency.png)

The attacks layer will look something like this:
![Example of the attacks layer](attacks.png)

Which results in a final image like the following:
![Final attacks image](attacks.png)
