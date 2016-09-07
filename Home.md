# General

```BrundleFuzz```:bomb: is a distributed Windows fuzzer. Its core is based on [AFL by lcamtuf](http://lcamtuf.coredump.cx/afl/)

## Structural Overview

Thousand miles overview:

* Windows clients (Python, C++) :octopus:
* Linux server (Python, third party stuff)

## Modules

### Client

* helpers
    * [common](client_common.md)
    * [crash_analysis](crash_analysis.md)
    * [fileops](client_fileops.md)
    * [__rpc_client__](rpc_client.md)
    * [utils](client_utils.md)

* [__BrundleFuzzClient.py__](client_core.md)

### Server

* helpers
    * [mutations](mutations.md)
    * [bitmap](bitmap.md)
    * [common](server_common.md)
    * [__cthulhu__](cthulhu.md)
    * [database](database.md)
    * [fileops](server_fileops.md)
    * [queue](queue.md)
    * [__rpc_server__](rpc_server.md)
    * [utils](server_utils.md)

* [plugins](plugins.md)
* [__BrundleFuzzServer.py__](server_core.md)
* [BrundleFuzzWeb.py](website.md)

[Third Party Software](third_party.md)

## Gotchas

A non-exhaustive list of [known issues](gotchas.md)
## Getting it

Clone it from here:

```
$ git clone https://carlosgprado@bitbucket.org/carlosgprado/brundlefuzz.git
```

## Installation

_BrundleFuzz_ is written in Python (Core) and C/C++ (the DBI core).
Most of the installation is straightforward:

* Clone the project
* There are two major directories:
    * NaFlCore: nothing to do here at installation time
    * PinTool: contains a single file "MyPinTool.cpp"
    * Compiling your own PinTool is kind of a pain so most of the people I know use this little trick:
        * _cd_ to _Pin_directory_\source\tools\MyPinTool
        * Overwrite the _MyPinTool.cpp_ file with yours
        * Open the project in Visual Studio (I used VS Community 2013, very recommended to use this one)
        * Build the project
            * NOTE: if you get errors complaining about SafeSEH just deactivate it in the linker options.
            * Right click -> Properties -> Configuration Properties -> Linker -> All Options
            * Search for "_Image Has Safe Exception Handlers_" and set it to "_NO (/SAFESEH: NO)_"
        * Move the resulting DLL to a directory of your choice (you can rename it as well)

* That should do it.


### Dependencies

* Python 2.7.x (grab it [here](https://www.python.org/downloads))
    * Recommended Python 2.7.9+ (includes pip)

* Intel PIN (download it [here](http://software.intel.com/sites/landingpage/pintool/downloads/pin-2.14-71313-msvc12-windows.zip))

These Python modules are part of the client's core:

* Winappdbg (`pip install winappdbg`)
    * This is awesome sauce, check more [here](http://winappdbg.sourceforge.net/)
* SQLAlchemy (`pip install sqlalchemy`)
* Pika (`pip install pika`)

The following Python modules are needed for the server:

* Tornado (`pip install tornado`)
* Twisted (`pip install twisted`)
* Pika (`pip install pika`)

Nice to have (server):

* PyPNG (`pip install pypng`)

### Running ###

Once currently installed, running is pretty straightforward.

* Run the server for collecting information and crash files
    * `python BrundleFuzzServer.py`

* Edit the config file
    - Location of PIN and the corresponding PinTool
    - Location of the ~~victim~~ binary to analyze

* Run the core
    * `python BrundleFuzzClient.py`
