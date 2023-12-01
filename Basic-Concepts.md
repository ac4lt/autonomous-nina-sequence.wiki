Before we get into the details of the sequence there are two global constants that must be defined for the sequence to work properly. These are named THIS_OBSERVATORY and RUN_CONTINUOUSLY. They are defined on the Sequencer Powerups page in NINA.

<img width="1466" alt="Screenshot 2023-11-28 at 9 21 39 PM" src="https://github.com/ac4lt/autonomous-nina-sequence/assets/13646556/d0f6b241-6b8a-46ed-b202-9c6285a92cf8">

Set THIS_OBSERVATORY to the integer you have chosen for your rig. The sequence comes from the repository with six predefined observatories so choose a number larger than that for your won.

If you want the sequence to run forever so long as unfinished targets exist in the Target Scheduler database, set RUN_CONTINUOUSLY to 1. If you want the sequence to run one night and then stop, set it to 0.

The sequence is broken up into two basic sections. The top section is a set of variable and constant declarations that the sequence uses to keep track of internal state. The bottom section is the sequence itself.

When the sequence is run, it will initialize the variables and then it executes a Breakpoint instruction. The Breakpoint pauses the sequence and gives you a chance to set any variables if you want to enable flat or dark collection. Once you have set the appropriate variables, click the "continue" button on the instruction in the sequencer and the sequence will continue. You won't hit the breakpoint again unless you restart the sequence.

For now, let's skip over the variable initialization and get to the logic. We'll return to how to deal with the variables once we have the basic structure in place.

<img width="1564" alt="Screenshot 2023-12-01 at 3 32 43 PM" src="https://github.com/ac4lt/autonomous-nina-sequence/assets/13646556/06d8d47d-7c78-4bd1-b802-c7444c674ad3">

The sequence itself is inside a container called "loop forever(ish)". The "(ish)" is because the sequence will end normally if Target Scheduler has no more active targets but, if RUN_CONTINUOUSLY is set to 1 and there are unfinished, active targets in the Target Scheduler database it will run forever.

Within Loop Forever(ish) there are several other containers each dedicated to a single purpose.

- check option consistency
- daytime flats
- daytime darks
- evening flats
- wait for dark enough
- night loop
- turn flat panel off
- morning flats
- power off
- handle transition to next day

##  Check Option Consistency

This container is responsible for producing warnings if darks or flats have been requested but no windows have been configured to acquire them.

## Daytime Flats

Most people will not take daytime flats. It is only advisable if there is enough light control around the telescope to ensure the light on the flat panel is even. However, if the daytime flat window is active and flats have been requested then the sequence will acquire flats using the panel from just past dawn until sunset.

## Evening Flats

During the period from sunset + 15 minutes until nautical dusk - 2 minutes the sequence will acquire flats if requested.

## Wait For Dark Enough

This container simply waits until it is dark enough. It simply waits until 60 minutes before astronomical dusk. The reason for being so early is that if no flats or darks have been requested then the camera will need time to cool and stabilize.

## Night Loop

This is where all the imaging and safety management happens.

## Turn Flat Panel Off

If the window for getting flats during unsafe conditions is active then it is possible for that flat acquisition process to be interrupted if conditions become safe. Although the sequence tries to make sure the panel is turned off if that happens this is just some insurance to make sure it is off.

## Morning Flats

If requested, flats are acquired between nautical dawn and sunrise - 15 minutes.

## Power Off

The equipment is powered off here unless daytime darks or flats are still needed. In that case this doesn't power down.

## Handle Transition To Next Day

NINA's day begins at sunrise. We need to wait until then before we let the loop complete so that we'll be ready to begin the next day's (and night's imaging). If daytime darks are requested we'll use this wait time to get a head start on the darks for the day.