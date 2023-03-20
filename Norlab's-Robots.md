# ssh config
Put this code into your `.ssh/config` file (or download the file directly with `wget -O ~/.ssh/config https://raw.githubusercontent.com/norlab-ulaval/Norlab_wiki/main/robots/config`) to get easy access to allow Norlab's robots without the hassle of remembering IP addresses
```
Host marmotte-dell
	Hostname 192.168.55.77
	User robot
Host marmotte-xavier
	Hostname 192.168.55.159
	User robot	
Host husky
	Hostname 192.168.0.2
	User husky
Host backpack
	Hostname 10.42.0.1
	User robot
Host warthog-high-level
	Hostname 192.168.0.3
	User robot
Host warthog-low-level
	Hostname 192.168.0.2
	User administrator
```
Then simply ssh e.g. `ssh husky`. Also, you can use `ssh-copy-id husky` to free yourself of writing passwords each time.