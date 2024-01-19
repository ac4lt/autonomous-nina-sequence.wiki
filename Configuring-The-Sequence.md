There are two global constants that must be defined for the sequence to work properly. These are named THIS_OBSERVATORY and RUN_CONTINUOUSLY. They are defined on the Sequencer Powerups page in NINA.

<img width="1005" alt="Screenshot 2024-01-19 at 1 21 19 PM" src="https://github.com/ac4lt/autonomous-nina-sequence/assets/13646556/b8f52194-1311-4b7b-b282-a47e7311bfa0">

Set THIS_OBSERVATORY to the integer you have chosen for your rig. The sequence comes from the repository with six predefined observatories so choose a number larger than that for your setup. Note that although the sequence defines the observatory names as constants (e.g. the constant SRO_PW14 is defined as 1 and DSOC_CERAVOLO is defined as 2), you can only use those constant names in the sequence. In the Sequencer Powerups configuration screen you must use the integer value (so 7 and not MY_SETUP assuming that's the constant you define in the sequence).

If you want the sequence to run forever so long as unfinished targets exist in the Target Scheduler database, set RUN_CONTINUOUSLY to 1. If you want the sequence to run one night and then stop, set it to 0.

# Variables and Constants

By convention, constants have uppercase names (e.g. THIS_OBSERVATORY) and variables have lowercase names (e.g. get_darks). Variables have an initial value which is set the first time the Define Variable instruction is executed by the sequencer. The also have a current value. This current value can be changed at any time in a running sequence and this is how darks are requested by the user.

# Observatory-specific Instructions

The THIS_OBSERVATORY constant is used to identify which set of equipment the sequence should power on and power off. For example, here is an example for the pre-defined SRO_PW14 observatory:

<img width="759" alt="Screenshot 2024-01-03 at 3 53 49 PM" src="https://github.com/ac4lt/autonomous-nina-sequence/assets/13646556/80f9f1fb-a825-4592-9559-933297bc9580">
<img width="759" alt="Screenshot 2024-01-03 at 3 54 05 PM" src="https://github.com/ac4lt/autonomous-nina-sequence/assets/13646556/c76172f8-86b0-443a-8556-8116fd12ce5e">

Here are the general groups of variables you need to set for your observatory:

- desired_camera_temperature

This is the temperature to which you want your camera cooled.

- get_(bb|nb)_bin(1|2)_(darks|bias)

Set these variable to 1 to instruct the sequence to take the darks or biases and 0 to not take them. The naming convention is
- bb is intended as a dark or bias for a broadband sub 
- nb is intended as a dark or bias for a narrowband sub
- bin1 or bin2 is for camera binning
- bias or dark is for the type of calibration frame

Here's how to interpret one: get_nb_bin1_darks is the variable to enable or disable darks intended for bin1 narrowband lights

- get_xx_flat_darks

If you are using flat darks (matched dark length frames to your flat exposure length instead of bias) then you can set any of these to 1 to enable getting flat darks. The naming convention is the first letter of the filter name followed by a number to indicate the binning. For example, get_o1_flat_darks is the variable to enable or disable flat darks for bin1 O-III.

- (bb|nb)_bin(1|2)_gain
- (bb|nb)_bin(1|2)_offset

These variables are used to set the gain and offset for CMOS cameras when getting darks and biases. The are named in the same manner as the variable to enable or disable darks or biases so bb_bin2_gain is the variable for setting the gain for getting the broadband bin2 darks.

If you are using a camera with fixed gain and offset then you may omit these variables.

- has_flat_panel_cover

Set this to 1 if your rig has a device like a flip-flat that can open and close. Set it to 0 if you do not.

- in_shared_observatory

Set this to 1 if you are in an observatory where you do not control the roof directly. Set it to 0 if you do control the roof.




