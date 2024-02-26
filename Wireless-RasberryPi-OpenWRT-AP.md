# Materials Needed:
- RaspberryPi
- RaspberryPi Power Cable or USB to USB Mini
- MicroSD Card
- MicroSD Card Reader
- Ethernet Cable
- Laptop
- Internet Connection

# Download:
1) Insert MircoSD card into MicroSD Card Reader
2) Insert Card Reader into computer
3) Open up your browser and go to https://openwrt.org/toh/raspberry_pi_foundation/raspberry_pi 
4) Install the OpenWRT image that matches your Pi
5) Install RaspberryPi Imager 
6) Next click on "Choose Device" and select the RaspberryPi your are using
7) Next click on "Choose OS"
8) Select "Use Custom" and select the OpenWRT image you recently installed
9) Afterwards select "Choose Storage" and select your microSD card
10) Finally, select "Write"
11) Once downloading is completed, remove microSD reader and mircoSDD card
12) Insert SD card into RaspberryPi and power it on

# SSHing:
1) Use an Ethernet cable to connect your device to the RaspberryPi
2) Configure your Ethernet adapter to have a static address of "192.168.1.10" ~ If on Windows, this can be done through the Control Panel
3) Open up your terminal and SSH into the RaspberryPi ~ On Windows: "ssh root@192.168.1.1"
  _*If ssh did not work, then ensure that you have installed it. Else install PuTTY_

# Configurations:
1) Type: "cd /etc/config"
2) Afterwards type: "cp firewall firewall.bk"
  _*This makes a backup of the default firewall configs_
3) Do it again with network & wireless: "cp network network.bk" and "cp wireless wireless.bk"
4) Configure the network file: "vi network"
5) Configure lan interface:
`"`
`config interface 'lan'`
	`option device 'br-lan'`
	`option proto 'static'`
	`option ipaddr '192.168.84.1'`
	`option netmask '255.255.255.0'`
	`option ip6assign '60'`
	`option force_link '1'`
`"`
  _*The ipaddr field can be any private ip address_

6) Create wwan interface:
> "
> config interface 'wwan'
> 	option proto 'dhcp'
> 	option peerdns '0'
> 	option dns '8.8.8.8'
> "
7) Exit and save with: "ctrl+c" and "**:wq**"

# Firewall Configurations:
1) Type: "vi firewall"
2) Go to "config zone" with option name "wan"
3) Configure "option input" to "ACCEPT"
4) Exit and save with: ctrl+c and :wq
5) Reboot device: "reboot"