
## Overview
This project includes a set of python scripts that leverage delphixpy module to interact with Delphix engines.  To use these scripts, no knowledge of python or programming experience is required unless you wish to extend or modify these scripts. 

## Wait... What's Delphix?
In the most simplest answer, [Delphix](http://www.delphix.com) is an
awesome software that allows you to provision full 
databases and applications anywhere (on-prem or cloud) in a matter of minutes. 
Delphix is far more than that, and you can learn more [here](http://www.delphix.com)

## What is delphixpy?
delphixpy is a python module created by Delphix to enable users to directly invoke the Delphix APIs using python.


## Working with delphixpy-examples

- [Installation](#Installation)
- [Configuration](#configuration)
- [Connecting to Delphix engines](#connecting-to-delphix-engines)
- [Scripts in this project](#scripts-in-this-project)
- [Usage examples](#usage-examples)


### Installation

### Where can I get delphixpy?
delphixpy is available on PyPy, so you can install it by invoking pip

    pip3 install delphixpy

### How do I use these scripts?
Clone this repository to your system where python is installed. Then
install the pip packages in the requirements.txt file as follows

    pip3 install --upgrade -r requirements.txt

Once that is complete, you are ready to use the scripts with your
Delphix environment. 
Each of the scripts have POSIX compliant help. 
The options are also explained along with examples. 

**Prerequisites**
* _python3_ is required to run these scripts
* _docopt_ to parse POSIX compliant help documentation as arguments
* _delphixpy_ module to interact with the Delphix Engine APIs


### Configuration
The  python scripts in this project read a configuration file in a JSON format.
By default the scripts are looking for _dxtools.conf_ file in under /config/ folder.
A different configuration file can be specified by _-configfile_ parameter.

Description of fields in dxtools.conf

* _ip__address_ - Delphix appliance IP address or hostname
* _hostname_ - Delphix identifier
* _username_ - Delphix username
* _password_ - Delphix username password 
* _port_ - Delphix Engine port number
* _default_ - is this Delphix Engine, a default one - true | false
* _protocol_ - what protocol will be used for communication - http|https
* _timeout_ - API call timeout - default 60 sec


**Default Engine**
In dxtools.conf file, the engine with _"default":"true"_ is the default engine. 
At a time, there should only be one default engine. 

Example

    {
    	"myvirtualization":[
	    	{
	    		"hostname" : "myvirtualization",
	    		"ip_address" : "10.0.1.20",
	    		"username" : "admin",
	    		"password" : "password123",
	    		"port" : "80",
	    		"default" : "false",
	    	}
    	],
    	"mymasking":[
	    	{
	    		"hostname" : "mymasking",
	    		"ip_address" : "10.0.1.50",
	    		"username" : "admin",
	    		"password" : "password123",
	    		"port" : "80",
	    		"default" : "true",
	    	}
    	]
    }





### Connecting to Delphix engines

The scripts in this module can run an operation on one or all engines configured in configuration file. After successful
connection using username and password to the Delphix Engine a session is saved for a future usage.
Default expiration time for a session is set to 30 min and it's a Delphix Engine parameter. 

* _--engine_ _enginename_ - Run the script for Delphix Engine specified by _enginename_
* _--engine_ _all_ - Run the script on all Delphix Engines in the dxtools.conf file
* _--engine_ parameter not provided - Run the script on the default Delphix Engine


### Common parameters for all scripts

* _-configfile file_ - Location of configuration file [ default: /config/dxtools.conf]
* _-log file_ - Location of the log file including the file name [ default: /logs/_scriptname_.log]
* _-single_thread_ - Run the operations synchronously or asynchronously on an engine
* _-help_ - Display help
* _-version_ - Display version


### Scripts in this project

There are _three_ groups of scripts in this project. 

_First_ group contains scripts to perform actions at the datasets (dsource or VDB) level. 
Examples are:
Adding a dSource, Provisioning a VDB, Refreshing a VDB, etc. 

_Second_ group contains scripts to create and control Self Service objects (template or container). 
Examples are:
Creating a container, Create a bookmark, etc. 

_Third_ group contains scripts to perform action on objects that are not datasets or containers. 
Examples are: 
Add an environment, Update an environment, etc

Runtime Logs:
Every script will create a log file by the same name under the /logs/ directory. 


Dataset Group:

* [_dx_provision_dsource.py_](https://github.com/delphix/delphixpy-examples/wiki/dx_provision_dsource) - To create a dSource. 
* [_dx_snapshot_db.py_](https://github.com/delphix/delphixpy-examples/wiki/dx_snapshot_db) - To create a snapshot of a dSource or VDB
* [_dx_refresh_vdb.py_](https://github.com/delphix/dxtoolkit/wiki/dx_refresh_db) - To refresh a VDB using snapshot or point in time
* [_dx_rewind_vdb.py_](https://github.com/delphix/dxtoolkit/wiki/dx_rewind_db) - To rewind a VDB using snapshot or point in time
* [_dx_operations.py_](https://github.com/delphix/dxtoolkit/wiki/dx_operations) - To list, start, stop, enable, disable VDBs
* [_dx_delete_vdb.py_](https://github.com/delphix/delphixpy-examples/wiki/dx_delete_vdb) - To delete a VDB or dSource

Self-Service Group:

* [_ss_template.py_](https://github.com/delphix/delphixpy-examples/wiki/ss_template) - To list, create, delete self service templates
* [_ss_container.py_](https://github.com/delphix/delphixpy-examples/wiki/ss_container) - To perform all container operations (excludes branch & bookmark) 
* [_ss_bookmark.py_](https://github.com/delphix/delphixpy-examples/wiki/ss_bookmark) - To perform all bookmark related operations
* [_ss_branch.py_](https://github.com/delphix/delphixpy-examples/wiki/ss_branch) - To perform all branch related operations

Admin Group:

* [_dx_environment.py_](https://github.com/delphix/delphixpy-examples/wiki/dx_environment) - To list, create, refresh, delete, update environments


### Usage Examples

A full list of scripts can be found in [Inventory](https://github.com/delphix/delphixpy-examples/wiki/Inventory)

To view additional details and usage examples for a script, click on the script name above or from the [Inventory](https://github.com/delphix/delphixpy-examples/wiki/Inventory) page
