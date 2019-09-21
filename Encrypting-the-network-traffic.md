I created this tool because syslog support in FRITZ!OS is not yet available.

The syslog connection is currently implemented as an unencrypted UDP stream, since the PHP program 'talks' with the local Log Center instance.

The connection with the FRITZ!Box can be encrypted by using the https protocol instead of http. The default SSL certificate of your FRITZ!Box is not sufficient, because that certificate has been generated with the Common Name (CN) set to your external (Internet facing) IP address.