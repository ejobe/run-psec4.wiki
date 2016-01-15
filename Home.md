Welcome to the run-psec4 wiki!
#### PSEC4 evaluation board software -- for linux systems

This is linux-based software (Ubuntu and RedHat tested) for the PSEC4 eval board.

[Eval board](http://hep.uchicago.edu/~eric/content/2.hardware/5.PSEC4_eval/annotated_eval2.jpg)

#### 1) Required Packages:
* g++
* libusb-dev (libusb-devel on RedHat/SL) (need 'development headers' for USB interface)
* gnuplot (for oscilloscope feature)

#### 2) Check working board [USB plugged in and +5 V powered on]:
* Power: ~300 mA at 5 V
* Check device:
```
$ lsusb
Bus 002 Device 005: ID 6672:2920  
```
* LEDs: top and bottom LED should blink [1 Hz and ~10 Hz respectively] to indicate usb and chip working. Middle LED is toggled when triggered/readout.


#### 3) Add USB device read/write privileges to non-sudo user [optional step]:

Put the following line in the file [or create this file] /etc/udev/rules.d/uclab.rules:
```
SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device",SYSFS{idVendor}=="6672" , SYSFS{idProduct}=="2920", MODE="0666"
```

and then

```
sudo udevadm control --reload-rules
```

#### 4) Compiling:
*  download run-psec4.tar.gz
```
$ tar -xzf run-psec4.tar.gz
$ cd run-psec4
$ if [ ! -e cal_data ] ; then mkdir cal_data ; fi
$ make
```

#### 5) Running:

* Make sure a directory 'cal_data' exists
* BNC external trigger input toggles on rising edge
* When running on a hardware (hw) trigger, make sure external trig is plugged into board BNC input
* Note: If skipped section (3): running an executable requres 'sudo' prefix

Make calibration data:

* Linearity (takes a bit of time, only needs to be run ~once):
```
$ ./bin/LinScan
```

* and Pedestal data (quick, can be run often):
```
$ ./bin/SetPed 2048
$ ./bin/TakePed
```

Other executables:

* 'refresh', prints some diagnostics
```
$ ./bin/refresh 
```

* oscilloscope, arguments: [num_frames] [trig_mode = 0 for sw, 1 for hw]
```
$ ./bin/ScopeData 10 0
```

* set pedestal level, arguments [value: 0-4096], where ped voltage = 1.2*value/4096
```
$ ./bin/SetPed 2048
```

* save data, arguments [filename] [num events] [trig mode = 0 for sw, 1 for hw]
```
$ ./bin/LogData test_data 1000 0
```
#### 6) Triggering:

There are 3 trigger modes:

1. software (trigger from PC over USB)
  
  - useful when saving CW signals or baseline levels (pedestals) 

2. hardware external (BNC input, 3.3V logic level, triggers on rising edge)
  
  - To record data with reference to external signal, you want hardware trigger (set trig_mode to 1 in LogData or ScopeData).
  
  - BNC trigger input takes CMOS level; triggers on rising edge. To capture the pulse of interest in the PSEC4 window, the rising edge of the trigger signal should be close-in-time with the pulse of interest (this accounts for PCB and FPGA delays to the trigger signal)

3. hardware internal (self-triggering on RF SMA inputs into PSEC4). Inputs to PSEC4 should be < 1 Vpp!!!!

* To use the internal ('self') trigger of the PSEC4, here are the relevant functions:
  
  - Set threshold level and pulse polarity, where trig_thresh 12 bit number between 0 and 4095. Trig sign indicates pulse polarity: [0] for (-) pulse, [1] for (+) pulse:
  ```
  $ ./bin/SetInternalTrig [trig_thresh] [sign]
  ``` 

  - Enable channel and self-trigger mode, where 1=on 0=off, channel = 0 (no channel) and 1-6 (select live channel):
  ```
  $ ./bin/EnableTrig [on/off] [channel]
  ``` 
     

* For example, if you're digitizing PMT pulses on the first channel of PSEC4:
  ```
  $ ./bin/SetPed 2048
  ``` 
     (sets pedestal is at 2048 counts)
  ```
  $./bin/SetInternalTrig 1800 0  
  ```
  (sets threshold to 1800 counts, and negative PMT pulse polarity. pedestal is at 2048 counts)
  ```
  $ ./bin/EnableTrig 1 1
  ```
  (enable trigger on first channel)

  and look at pulses...
  ```
  $ ./bin/ScopeData 100 1
  ```
