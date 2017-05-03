# Changes to CNOS for ENOS  

[Github repo](https://github.com/lenovo/ansible-cnos)  

The following modifications are done in `library/cnos_command.py`  

- change;  

`output = output + cnos.waitForDeviceResponse("terminal length 0\n", "#", 2, remote_conn)`  
to (notice the dash);  
`output = output + cnos.waitForDeviceResponse("terminal-length 0\n", "#", 2, remote_conn)
`

- (conf t instead of conf d):  

`output = output + cnos.waitForDeviceResponse("configure d\n", "(config)#", 2, remote_conn)`   
to;  
`output = output + cnos.waitForDeviceResponse("configure t\n", "(config)#", 2, remote_conn)`


- Append the following parameter `look_for_keys` in the following line;

`remote_conn_pre.connect(hostIP, username=username, password=password, look_for_keys=False)`  

# Implementation details  

## ENOS Command files  
- you can put them in the ./library folder alongside your playbook  
  - which is where they are in Github  
- Official Ansible CNOS modules are located in `/usr/lib/python2.7/site-packages/ansible/modules/network/lenovo`  

## CNOS Utility  
- The file cnos_utility.py is imported into every cnos module.
- I had to copy it into a location python could find (it didn't seem to work using the local directory).  
- The "official" location of cnos_utility is in `/usr/lib/python2.7/site-packages/ansible/module_utils` but it's called simply "cnos.py"  
- The official Lenovo modules call enos.py like this;  

```python  
try:
    from ansible.module_utils import cnos
    HAS_LIB = True
except:
    HAS_LIB = False
```

### Other ways to add Utilitys and modules  
- To find where python installed other libraries (pip installed, etc.) I used;

```python
>>> import site
>>> site.getsitepackages()
['/usr/local/lib/python2.7/dist-packages', '/usr/lib/python2.7/dist-packages']
```

- I ended up installing them cnos_utility.py to  
`/usr/lib/python2.7/site-packages`  which seems to work ok  

- you can use this location (defined in ansible.cfg);  
`module_utils   = /usr/share/my_module_utils/`  

> Be advised, that Ansible will compile (.pyc) the file for speed, if you make changes, be sure to delete the compiled version.  


## Library path  
- Default is; `library = /usr/share/ansible`  
  - can be overriden in `ansible.cfg`  

Ansible can look in multiple locations if you feed it a colon
separated path, and it also will look for modules in the `./library`
directory alongside a playbook.

This can be used to manage modules pulled from several different locations.
For instance, a site wishing to checkout modules from several different git
repositories might handle it like this:

```

    $ mkdir -p /srv/modules
    $ cd /srv/modules
    $ git checkout https://vendor_modules .
    $ git checkout ssh://custom_modules .
    $ export ANSIBLE_LIBRARY=/srv/modules/custom_modules:/srv/modules/vendor_modules
    $ ansible [...]
```

In case of modules with the same name, the library paths are searched in order and the first module found with that name is used.

- `export ANSIBLE_LIBRARY=/usr/share/ansible/library`  

## Changes to ansible config for paramiko  
```
[paramiko_connection]

# uncomment this line to cause the paramiko connection plugin to not record new host
# keys encountered.  Increases performance on new host additions.  Setting works independently of the
# host key checking setting above.
# record_host_keys=False

# by default, Ansible requests a pseudo-terminal for commands executed under sudo. Uncomment this
# line to disable this behaviour.
# pty=False

# paramiko will default to looking for SSH keys initially when trying to
# authenticate to remote devices.  This is a problem for some network devices
# that close the connection after a key failure.  Uncomment this line to
# disable the Paramiko look for keys function
look_for_keys = False

# When using persistent connections with Paramiko, the connection runs in a
# background process.  If the host doesn't already have a valid SSH key, by
# default Ansible will prompt to add the host key.  This will cause connections
# running in background processes to fail.  Uncomment this line to have
# Paramiko automatically add host keys.
host_key_auto_add = True
```

# Other Resources  

## Ansible built-in modules  
These utils can be found in `ansible-devel/lib/ansible/module_utils/`  
- Netcli  
- Netcfg  
- Network_common.py  
- Network.py  

