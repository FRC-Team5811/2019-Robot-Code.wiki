**The goal of this is to all be automated into one button
# what be kneaded
* 3 Neo's (2 for lifting bot and one for the vacuum)
* 1 Bag Motor(for slapper)
# Raise bot
* run the two neo motors for lifting (lm) for some number of rotations // until a certain height is reached
* lock the motors (Grang says there should be a break feature)
# Slap down slapper
* start the bag motor, continously to slap the slapper on the platform and keep it there
# Vacuum it up
* use the third neo to spin for the rest of the match to create vacuum
# Raise legs
* at end of match turn of the lms and have them in coasting mode, the legs should be spring loaded w/surgical tubing to raise them

# Buttons
* one to make whole system work
* one to interupt system and make motors hold robot in place where it is **emergency stop might work for this

# Sources 
### any of these can show you how to create the motors in robot map or whatever
* [main page to get to many examples for the motors](https://github.com/REVrobotics/SPARK-MAX-Examples/tree/master/Java)
* [Basic Reading Encoder Value](https://github.com/REVrobotics/SPARK-MAX-Examples/blob/master/Java/Read%20Encoder%20Values/src/main/java/frc/robot/Robot.java)
* [something about limit switches (is this buit in or just how to use??)](https://github.com/REVrobotics/SPARK-MAX-Examples/blob/master/Java/Limit%20Switch/src/main/java/frc/robot/Robot.java)
* [Needed Java API Code and Client Applications/Firmware](http://www.revrobotics.com/sparkmax-software/#java-api)

# how to do
* general subsystem
* create motors in robot map and such
* make sure we label the motors on the can motor bus(?)thingy at somepoint
* Might need to do a restore factory default in init
