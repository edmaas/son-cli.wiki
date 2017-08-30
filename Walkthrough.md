The following is a step by step walkthrough of how to create an environment in which son-profile works and how to generate and execute an example experiment.

1. Install the necessary software with `sudo apt-get install git ansible docker virtualenvwrapper`
1. Clone the git repository containing the necessary files with `git clone https://github.com/edmaas/son-cli.git` (or later on `git clone https://github.com/sonata-nfv/son-cli.git`)
1. Installing son-cli
    1. Create a virtual environment in which the standard python version is 3.4 or higher with  
       `mkvirtualenv -p /usr/python34 sonata`
    1. Activate this environment with `workon sonata`
    1. Navigate to the folder `~/son-cli/ansible` and execute `ansible-playbook install.yml` (this may take a few minutes)
    1. Navigate to the folder `~/son-cli` and execute `python bootstrap.py`. Afterwards execute `bin/buildout`
    1. Lastly, execute `python setup.py develop`
1. Starting a VM which works as a remote host
    1. Make sure you have a valid ssh key at `~/.ssh/id_rsa.pub`. This key can not require a password, it is recommended to just use defaults when generating it
    1. Navigate to `~/son-cli/src/son/profile/misc/son-emu-vagrant`
    1. Execute `vagrant up`
    1. This operation will take a few minutes and end with an error reporting it could not connect to the VM to check on the installation. This is normal.
1. Configuration of son-cli
    1. To configure son-cli, the config file at `~/son-cli/src/son/profile/config.yml` has to be modified
    1. An example configuration file which should work for this case is provided further down
1. Generating and starting an experiment
    1. To start the experiment, run  
       `son-profile --mode active -p ~/son-cli/src/son/profile/tests/misc/active_test_ped.yml`  
       This should generate the services and execute them. Gathered results can be found at `~/son-cli/results`

# Example config file
    descriptor_version: "0.1"
    target_platforms:
     - name: "vagrant_vm"
       address: "127.0.0.1"
       package_port: 5000
       ssh_port: 2222
       ssh_user: "vagrant"
       ssh_key_loc: "~/.ssh/id_rsa"
