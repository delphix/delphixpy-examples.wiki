
# SYNOPSIS

	  dx_operations_vdb.py 	  (--vdb <name> [--stop | --start | --enable |  --disable] | --list | --all_dbs <name>)
							  [--engine <identifier> ]
							  [--force --parallel <n> --poll <n> --single_thread <bool>]
							  [--config <path_to_file>] [--logdir <path_to_file>]
	  
	  dx_operations_vdb.py -h | --help | -v | --version
      
     

# DESCRIPTION

  List all VDBs or Start, stop, enable, disable a VDB

# ARGUMENTS

## ACTIONS

- **--stop**_Required_<br/>
Stop a VDB

- **--enable**_Required_<br/>
Enables a vDB

- **--disable**_Required_<br/>
Disables a VDB

- **--list**_Required_<br/>
List all VDBs on an engine

## OTHER ARGUMENTS

- **--vdb**_Required_<br/>
Name of the VDB to refresh

- **--all_dbs**<br/>
Perform the operation on all vdbs in the engine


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
  

Stop vdb named "testvdb" on engine "mymask"

    python3 dx_operations_vdb.py --engine mymask --vdb testvdb --stop

Start "testvdb" on default engine

    python3 dx_operations_vdb.py --vdb testvdb --start

Disable all vdbs on default engine

    python3 dx_operations_vdb.py --all_dbs disable 

List all vdbs on all engines

    python3 dx_operations_vdb.py --list --engine all