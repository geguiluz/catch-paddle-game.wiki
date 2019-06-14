## General Scope and Objectives
This game was created as a project for the Ironhack Web Development Bootcamp in México City. The purpose of the game is to provide the player with a more hands-on involvement in the game dynamics.

## Touchless Hand Control:

Ever since it's conception, the game was designed in a way that the user would not have any interactions with regular input devices such as keyboards, mouse or joysticks, but have a motion detection mechanism in place that would allow the user to control the game with just hand movement, without actually touching or holding any physical controls.

A number of technologies were evaluated to provide the touchless hand control for the game. Refer to the list below for the technologies evaluated:
* [Handtrack.js](https://towardsdatascience.com/handtrackjs-677c29c1d585)
  * Pro's: It does not require any additional equipment. Just a browser and a webcam will suffice.
  * Cons: Library is single threaded, which means is that the UI thread can easily be locked up and freeze since every frame is processed by this single thread (such thread is shared with the rest of the UI and video operations handled in the browser. During the tests performed, poor performance was noticed on PC and MacOS devices running 500MB or less on GPU dedicated memory.
* [Web Gazer eye detection](https://webgazer.cs.brown.edu/)
  * Pro's: Just like Handtrack.js, it does not require any additional equipment. Just a browser and a webcam will suffice. Performance was way better than that observed on the Handtrack.js imlpementation.
  * Cons: This library is mostly used to create "heat maps" on web applications with UI/UX research purposes, therefore its primary focus is not precision. Technology proved not to be precise enough to provide a pleasant experience as a game controller interface.
* [LeapMotion hand controller](https://www.leapmotion.com/): This proved to be the best option. Despite the fact that an external device and related drivers are needed for operation, precision and performance are such that it does serve as a very feasible replacement for a traditional gaming control. As a matter of fact, LeapMotion devices are currently being used on VR applications as an auxiliary input device for tracking gestures and interactions with objects in a 3D virtual world. (See the video [here](https://www.youtube.com/watch?v=oZ_53T2jBGg))