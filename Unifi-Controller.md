See [Linuxserver/unifi-controller](https://hub.docker.com/r/linuxserver/unifi-controller)

“For Unifi to adopt other devices, e.g. an Access Point, it is required to change the inform ip address. Because Unifi runs inside Docker by default it uses an ip address not accessable by other devices. To change this go to Settings > Controller > Controller Settings and set the Controller Hostname/IP to an ip address accessable by other devices.”

Note: does not work for me, unsure why. Instead:

ssh ubnt@ip_of_access_point

ubnt as the password

mca-cli

set-inform http://$IP_OF_CONTROLLER:8080/inform