# Easy setup for user root
For ease of execution of son-profile, a vagrant file is provided with son-cli profile located in `src/son/profile/misc/son-emu-vagrant`.

To use this file, first make sure that the file `/root/.ssh/id_rsa.pub` is a valid public key to be used by root.
Second, configure son-profile to use the VM: Change the `ssh_port` to `2222` (may vary if the port is already in use) and the `ssh_user` to `vagrant`.
Last, from inside the folder containing the Vagrant file, execute `vagrant up`. This will take a while (30 mins or more).
After this is done, the vagrant VM is set up for use.
Note that because of difficulties of vagrant with home paths, this setup will only work as user root.

## Config.yml example
    descriptor_version: "0.1"
    target_platforms:
      vagrant_vm:
        address: "127.0.0.1"
        package_port: 5000
        ssh_port: 2222
        ssh_user: "vagrant"
        ssh_key_loc: "~/.ssh/id_rsa"