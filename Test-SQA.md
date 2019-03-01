# Unreal FPS Test Plan

## Overview
[[Requirements]] <br/>
[Arch & Design](https://github.com/t3collett/CS428UnrealFPS/wiki/Arch-&-Design)

The objective of this test plan is to ensure that the final product properly runs and to outline our planned methods for testing. These tests which will allow us to achieve and maintain high standards of quality.

## Main Testing Areas
### Level
Testing to make sure all of the specific level names exist, so when the server "travels" to those locations we make sure those files are available to travel to. We output the file names if they do not exist so that way the option of breaking the game won't happen. The Level Designer will run through his level, testing every inch of it during the level creation process.

### Network
The server should be able to host game sessions on the internet and over the local network. One client should be able to find and join the games that a host has created. All changes made in one client (player movement, weapon discharge, etc) should be reflected in the server and thus sent as an update to all other clients in the session. Testing for the network will primarily happen during the early stages of development with creation of game sessions in various scenarios. As the gameplay environment grows, the same tests should be run to ensure network continues to function properly. 
### Gameplay
Our testing for gameplay comes through rigorous bounds testing for animations and character variables. We also have a test lobby map where our characters exist that run through the animations and test if all the characters are rigged properly with all of their skeletons, animations, and gameplay attributes. The fact that this test lobby builds is a good start indicator for us that the characters are built properly, but the rest of the testing is sustained through playtesting in this lobby map and testing inputs and combat with these character training dummies.
## User Acceptance Criteria
The most important testing that will be done is testing to ensure that the game is fun.  We will play it through to make sure that there are no bugs that were not accounted for in earlier testing.  If we do find bugs this way, we will write tests and add them to the test suite as regression tests.
