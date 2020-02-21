Ethernet

192.168.131.1   cpr-a200-0503 # husky when connected to ethernet in computer
#172.23.0.51     cpr-a200-0503 # husky when connected to wifi

WiFi (SSID: ExtremeRoboticsStuff):

sudo gedit /etc/hosts
IP and host name: 172.23.0.51     cpr-a200-0503

To connect via terminal ssh:

ssh -Y administrator@cpr-a200-0503
pass: clearpath

administrator is the user for husky and 
the sudo is clearpath

For remote desktop:
run in husky terminal vncserver
use remmina remote desktop to connect to husky, pass: 123456789

For camera:
user: root
password: clearpath

for husky run 

slam and movebase on ocu 

for arm run 

ur drivers and moveit 


to get image run the axis.launch file in the launch folder
