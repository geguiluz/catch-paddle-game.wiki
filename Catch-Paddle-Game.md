## General:
* [Live Demo](http://127.0.0.1:5500/projects/catch-paddle/index.html)

## Project Scope and Objectives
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

## Game Dynamics
The game playing dynamics are very simple: random shapes fall from the top of the screen at random positions. The user must balance all the shapes on top of an horizontal bar before scoring a point. Each one of the shapes dropped on the ground will decrease one of the 4 lives or strikes.

## Physics Engine
In order to handle complex collisions, I made the decision not to program the physics on Vanilla JS, but use an existing library instead. Several options were shallowly looked into, but the one with the better references and more suitable for the project was Box2D, an open source port the original library created by [Erin Catto](https://en.wikipedia.org/wiki/Box2D) in 2007 (beware of the capitalized methods inherited from the C++ pointer identifiers). Box2D is in fact the physics engine behind Peter Rovio's infamous mobile game Angry Birds (read [article](https://www.geek.com/games/box2d-creator-asks-rovio-for-angry-birds-credit-at-gdc-1321779/))

All documentation can be found here:
* API and all classes documented: http://www.box2dflash.org/docs/2.1a/reference/
* PDF Manual from the C++ original project (reading is a MUST): http://box2d.org/manual.pdf
JS Github project: https://code.google.com/p/box2dweb/

## ZIM js Interactive Media framework
Box2D only creates the theoretical/logical shapes of the objects, however, graphic assets must be added in order to represent what happens in Box2D on an HTML canvas component. For simplicity sake, I used another library for this purpose (even though it was a bit overkill); ZIM JS is a library that integrates Box2D and [easelJS](https://www.createjs.com/docs/easeljs/classes/Stage.html) in a fairly easy to use bundle, although the project documentation is not the best, it can be found here: https://zimjs.com/docs.html

# Acknowledgements and other resources
* https://www.youtube.com/watch?v=El_QTGOupFc -- LeapMotion SDK Tutorial
* https://www.joomlashack.com/blog/tutorials -- Excellent resource for CSS Grid tips
* https://www.youtube.com/channel/UCyR7pHbcXgpGy1wgqInf3Wg -- Box2D demo, very useful to understand the underlying concepts
* http://frogstomper.com/boxy/leap/ - Puppet controlled with a LeapMotion device, using Box2D