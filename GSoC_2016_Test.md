# Javascript and Unit Test Test #

This fiddle shows a sample HTML page.

[http://jsfiddle.net/thomnah/gndx64nd/3](http://jsfiddle.net/thomnah/gndx64nd/3/)

There are two "frames" (green) and one "stage" (blue). The two frames are thought to be fixed to a plane, i.e. if the plane is moved, scaled or rotated, the two frames move in sync. 

## Task 1: ##

Write a function that transforms the plane such, that either frame 1 or frame 2 (selected by a parameter of that function) are fit into the stage (the stage is fixed), i.e. the border of the stage and the border of one of the two frames are exactly overlaid. The other frame transforms accordingly. 

Store the geometries of the stage and the frames in data structures such that the function can work without accessing the DOM. Apply the result of the function as a CSS transform to the two frames. If you also set a CSS transition, the transformation will be animated. 

Create two buttons "transform to frame 1" and "transform to frame 2" that trigger the calculation and transformation.

The kind of transform that should be programmed is in principle shown in this demo
[http://testdemo.layerjs.com](http://testdemo.layerjs.com).
Click on the green rectangles to start the transitions.


## Task 2: ##

Write a test (preferably in jasmine) that tests the behaviour of the function (without the DOM).


if you have any questions fell free to contact us through [developers@layerjs.org](mailto:developers@layerjs.org) or Slack.