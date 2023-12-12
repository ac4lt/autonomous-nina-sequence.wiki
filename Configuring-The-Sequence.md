There are two global constants that must be defined for the sequence to work properly. These are named THIS_OBSERVATORY and RUN_CONTINUOUSLY. They are defined on the Sequencer Powerups page in NINA.

<img width="1466" alt="Screenshot 2023-11-28 at 9 21 39 PM" src="https://github.com/ac4lt/autonomous-nina-sequence/assets/13646556/d0f6b241-6b8a-46ed-b202-9c6285a92cf8">

Set THIS_OBSERVATORY to the integer you have chosen for your rig. The sequence comes from the repository with six predefined observatories so choose a number larger than that for your setup. Note that although the sequence defines the observatory names as constants (e.g. the constant SRO_PW14 is defined as 1 and DSOC_CERAVOLO is defined as 2), you can only use those constant names in the sequence. In the Sequencer Powerups configuration screen you must use the integer value (so 7 and not MY_SETUP assuming that's the constant you define in the sequence).

If you want the sequence to run forever so long as unfinished targets exist in the Target Scheduler database, set RUN_CONTINUOUSLY to 1. If you want the sequence to run one night and then stop, set it to 0.

When the sequence is run, it will initialize the variables and then it executes a Breakpoint instruction. The Breakpoint pauses the sequence and gives you a chance to set any variables if you want to enable flat or dark collection. Once you have set the appropriate variables, click the "continue" button on the instruction in the sequencer and the sequence will continue. You won't hit the breakpoint again unless you restart the sequence.

# Variables and Constants

By convention, constants have uppercase names (e.g. THIS_OBSERVATORY) and variables have lowercase names (e.g. get_darks). Variables have an initial value which is set the first time the Define Variable instruction is executed by the sequencer. The also have a current value. This current value can be changed at any time in a running sequence and this is how flats and darks are requested by the user.

# Observatory-specific Instructions

The THIS_OBSERVATORY constant is used to identify which set of equipment the sequence should power on and power off. For example, here is an example for the pre-defined SRO_PW14 observatory:

<img width="806" alt="Screenshot 2023-12-11 at 11 11 40 PM" src="https://github.com/ac4lt/autonomous-nina-sequence/assets/13646556/39646b6b-7dcb-458a-acde-fc05ecbef509">
<img width="806" alt="Screenshot 2023-12-11 at 11 11 56 PM" src="https://github.com/ac4lt/autonomous-nina-sequence/assets/13646556/f6b29a53-44e4-4bda-8ba5-73d80c780928">

Here are the general groups of variables you need to set for your observatory:

- desired_camera_temperature

This is the temperature to which you want your camera cooled.

