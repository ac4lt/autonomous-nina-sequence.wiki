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