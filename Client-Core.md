# BrundleFuzzClient.py

I tried to keep the client ```core``` system to a minimum.

## Operation

Basically it does the following:

>* Initialize logging, etc.
* Initialize __shared memory__ (to communicate with PIN)
* Connect to the server (to the MQ)
* Request a _MutationObject_
    * contains the _Base64_ encoded mutation file
    * of course, write this to disk
* Run the _victim_ under PIN with the mutation as input
* Fills the _MutationObject_ with the information from the execution
* Sends this information to the server (to the MQ, actually)
    * Most important is the _bitmap_
    * Crash information in case of a crash
* Repeat :)

The shared memory object is named ```"Local\NaFlSharedMemory"```


## Code structure

The core sets up all helpers, that is, instantiate classes passing _self_ as a parameter.
This _self_ parameter is used as _parent_ by the different helpers. This way objects like _cfg_ (configuration), _logging_, etc. are centralized and can be accessed via this _parent_ parameter by them.

## Crash!

If the _PinTool_ marked the bitmap as seen below, a crash is registered.
Before sending this information, an attempt of reproducing the crash is made. This time without _PIN_ but being monitored by _Winappdbg_ instead.

```
#!python
if curr_bitmap[0] == 0x41414141 \
    and curr_bitmap[1] == 0x42424242:
    # Restore these first bytes to more appropriate values
    curr_bitmap[0] = 0
    curr_bitmap[1] = 0

    [...]

    self.mo.priority == CAUSED_CRASH

    # Analyzes the crash (and saves it, if determined interesting)
    # This sets the MutationObject crash_data attribute
    cmd = [self.cfg.get('target_info', 'filename'), input_filename]
    self.crash_analysis.analyze_crash(cmd)
```
