```less
// all machines running
vagrant global-status
```

### Vagrantfile to use DHCP , 3GB of ram , 2core
```ini
Vagrant.configure("2") do |config|
	config.vm.box = "ubuntu/xenial64"
	config.vm.network "private_network", type: "dhcp"

	config.vm.provider "virtualbox" do |v|
		v.memory = 3072
		v.cpus = 2
	end
end
```

```less
// reload machine , equivalent to halt/up
vagrant reload [id] or [name]

// connect to machine
vagrant ssh

// vagrant destroy machine
vagrant destroy [id] or [name]
````