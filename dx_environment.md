
# SYNOPSIS

    dx_environment.py ( [--list] | [--create] | [--enable] | [--disable] | [--delete] | [--refresh] | [--update_host])
                    [--type <name>]
                    [--toolkit <toolkit>]
                    [--env_name <name>]
                    [--passwd <passwd>]
                    [--connector_name <name>]
                    [--ip <ipaddress>]
                    [--old_host_address <name> ]
                    [--new_host_address <name>]
                    [--single_thread <bool>]
                    [--host_user <hostuser>]
                    [--logdir <directory>]
                    [--config <filename>]
                    [--engine <identifier>]
                    [--poll <n>]
                    [-h | --help]
                    [-v | --version]   
 

# DESCRIPTION

  This script can be used to list, create, delete, enable, disable, refresh and update  environments.

# ARGUMENTS

## ACTIONS

Selection of an action is required to run this script

- **--list**<br/>
List all environments in an engine

- **--create**<br/>
Creates a Unix or Windows environment. 
(Does not support clustered environments)

- **--delete**<br/>
Deletes an environment in an engine

- **--enable**<br/>
Enables an environment

- **--disable** <br/>
Disables an environment

- **--refresh**<br/>
Refreshes an environment

- **--update_host**<br/>
Updates the host address of an environment


## OTHER ARGUMENTS
- **--type**_Required for create action_<br/>
Type of the host environment. Unix/Windows

- **--env_name**_Required for create,delete,enable,disable,refresh,update actions_<br/>
Name of the environment to perform the operation on.

- **--toolkit**_Required for Unix environments when action is create_<br/>
The toolkit directory path

- **--connector_name <connector_name>**_Required for Windows Target environments when action is create_<br/>
Connector on the Windows Host

- **--ip**_Required for create action_<br/>
IP address of the environment to add

- **--host_user**_Required for create environments_<br/>
Delphix OS user on the environment

- **--passwd**_Required for create environments_<br/>
Password of the Delphix OS user on the environment


## COMMON ARGUMENTS

- **-engine**_Optional_<br/>
Specify name of the Delphix Engine from dxtools.conf file. To run on all engines, provide 'all' as engine name.

- **--config** _Optional_<br/>
Location of the configuration file.<br/>
A config file search order is as follows:<br/>
 config parameter<br/>
 dxtools.conf inside /conf/ folder<br/>

- **--logdir** _Optional_<br/>
Location of the log file.<br/>
A log file search order is as follows:<br/>
 Logdir parameter which includes the filename<br/>
 File with the same name as the script under /conf/ folder<br/>

- **--single_thread** _Optional_<br/>
Defines whether the operations on an engine is run synchronously or asynchronously. <br/>
Default is False

- **--poll** _Optional_<br/>
Defines the # of seconds to sleep before polling for the status of a job. 


# EXAMPLES

List all environments on engine "mymask"

    python3 dx_environment.py --list --engine mymask

Create a unix environment named "orasrc" on engine "mymask"

    python3 dx_environment.py --create --engine mymask --type Linux --env_name orasec --host_user delphix --passwd xxxx --ip 10.0.1.30 --toolkit /home/delphix

Enable an environment named "orasrc" on default engine

    python3 dx_environment.py --enable --env_name orasrc

Disable an environment named "orasrc" on default engine

    python3 dx_environment.py --disable --env_name orasrc

Refresh an environment named "orasrc" on default engine

    python3 dx_environment.py --refresh --env_name orasrc

Delete an environment named "orasrc" on default engine

    python3 dx_environment.py --delete --env_name orasrc

Update host ip for an environment named "orasrc" on engine "mymask"

    python3 dx_environment.py --update_host --engine mymask --old_host_address 10.0.1.20 --new_host_address 10.0.1.30