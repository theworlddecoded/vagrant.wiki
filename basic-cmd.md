```less
// all machines running
vagrant global-status

Vagrantfile to use DHCP
replace:
# config.vm.network "private_network", ip: "192.168.33.10"
with:
config.vm.network "private_network", type: "dhcp"

// reload machine
vagrant reload [id] or [name]
````