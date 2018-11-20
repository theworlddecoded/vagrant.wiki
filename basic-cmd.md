```less
// all machines running
vagrant global-status
```

### Vagrantfile to use DHCP
```ini
replace:
# config.vm.network "private_network", ip: "192.168.33.10"
with:
config.vm.network "private_network", type: "dhcp"
```

```less
// reload machine , equivalent to halt/up
vagrant reload [id] or [name]

// connect to machine
vagrant ssh

// vagrant destroy machine
vagrant destroy [id] or [name]
````