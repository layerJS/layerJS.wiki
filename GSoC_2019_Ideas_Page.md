# layerJS GSoC 2019 project #

layerJS applies for Google Summer of Code 2019. This page gives an overview about all tasks and ideas for students in the summer program. You can chose any of the ideas, combine several of them or add you own and use them to create your application.

It is highly recommended to get in touch with us early. This gives us the opportunity to get to know you and lets you ask us detailed questions about the project and its goals. Please contact us via [developers@layerjs.org](mailto:developers@layerjs.org).

Checkout our [How to apply](GSoC_2019_How_To_Apply) guide.

## Idea 1: Angular integration ##

Angular is a TypeScript-based open-source front-end web application framework. Angular combines declarative templates, dependency injection, end to end tooling, and integrated best practices to solve development challenges. Angular empowers developers to build applications that live on the web, mobile, or the desktop.

The idea is to integrate layerJS into Angular. We want to make the layerJS concepts (stage, layer, frame) available to Angular developers. There are 2 ways we think that this would be possible.

The first way is to create a layerJS version of the router-outlet component. This way, we can use the existing routing system of Angular and only change the way how the components are getting shown. The layerJS outlet would actually act as a layerJS stage where 1 or more frames would be shown. As frames you could use basically any Angular component (as you would do with a regular router-outlet), it just needs special layerJS HTML attributes to define how transitions should work.

The second way is to use the layerJS routing mechanism instead of Angular mechanism. This would in principle work out of the box as long as all frame components are present from the beginning on. For components that are dynamically created, a loading mechanism needs to be implemented that instantiates the Angular component and adds it to the layerJS layer.

## Idea 2: Natural navigation gestures ##

layerJS supports triggering frame transitions through gestures. Examples are pulling in a menu from the top or switching through app screens with left and right swipes. 

Currently the gesture will trigger the transition which is then executed from start to end. In future we would like to support "parametric" transitions. Here, a finger movement would start the transition, but the animation would closely follow the finger. In particular if the finger stops, the animation would stop as well. This would allow the user to stop and even reverse/abort the transition.

In order to do this, the transitions must be parameterised. This means the transitions pre-position and post-positions are calculated and a function is defined which interpolates between the two positions. Then the gesture progression is used as a parameter for this function.

## Idea 3: Simplification of Stage-Layer-Frame hierarchy

Currently layerJS requires as stage to have at least one layer. So the minimum set of elements to have a layerJS transition is a stage, a layer and a frame. However, for simple cases (where only one layer is needed), the layer wouldn't be needed at all.

The idea is to unify the code for stage and layer and then to allow a single stage element to take over the functions of the stage and the layer at the same time.

```
<stage>
  <layer>
    <frame id="frame1"><frame/>
    <frame id="frame2"><frame/>
  <layer/>
<stage/>
```
should become:
```
<stage>
  <frame id="frame1"><frame/>
  <frame id="frame2"><frame/>
<stage/>
```

## Idea 4: Static Layout (FLIP Technique)

LayerJS layouts define how one or more frames are shown in a stage. Currently slide layout (fit active frame to stage, hide all others) and canvas layout (show all frames at fixed positions and zoom to active frame) are supported. Both positions frames by explicitly setting the frame positions and it dimensions.

The static layout should let the browser define the position of the frames based on regular 
Here the idea is to create a layout, where frames are not positioned by layerJS but by classical HTML rules. The principal question is, why would we need layerJS at all, if the positioning is done by HTML anyway. The point is, that transitions should still work. So it should be possible to show and hide the frames using layerJS and interstage transitions (sending frames to another layer) should works as well. 

Since the transition needs a pre- and a post-position, we need to use the [FLIP Technique](https://css-tricks.com/animating-layouts-with-the-flip-technique/) to determine the position that is defined by classical HTML rules. 

With this layout type we can for example use CSS grids to show frames in a grid and then use layerJS transitions to hide / show certain frames or move them to a full screen layer.

## Idea 5: A Grid Layout ##

LayerJS has multiple layout's that can be used to show a view in it's layer. A layout that is still missing is the Grid layout. With this layout, all the views within a layer can be shown in a grid. Each view can be configured to be shown at a specific location (combination column and row = grid item) or in a free flow in the grid. The size of each view will be adapted to the size of it's grid item. A grid item can contain multiple rows or columns (think colspan and rowspan).

The goal will be to implement this Grid layout into LayerJS so that it can be used.

## Idea 6: Wordpress theme support ##

Wordpress is one of the most used hosting platforms for websites. It would be great for Wordpress developers to pep up their themes with some layerJS interactivity. 

The goal will be to create a sample wordpress theme that takes advantage of layerJS Stage-Frame concept. Menus and Posts should be rendered on separate frames in different layers. New content needs to be loaded dynamically, potentially be split into parts and added as new frames. 

This should be done without modifying wordpress itself, but rather by injecting layerJS and glue code into the theme.

## Idea 7: TypeScript conversion ##

TypeScript is designed for development of large applications and transcompiles to JavaScript. As TypeScript is a superset of JavaScript, existing JavaScript programs are also valid TypeScript programs. TypeScript may be used to develop JavaScript applications for both client-side and server-side (Node.js) execution. TypeScript supports definition files that can contain type information of existing JavaScript libraries, much like C++ header files can describe the structure of existing object files. This enables other programs to use the values defined in the files as if they were statically typed TypeScript entities.

LayerJS writting in plain JavaScript. The goal would be to convert the existing JavaScript codebase to a TypeScript codebase. This would make the LayerJS code mucher cleaner and clearer so that is can be easier to use in other TypeScript based applications.

## Idea 8: More Layer Layouts ##

Transitions occur between frames of the same layer. Currently, layerJS support only transition involving two frames. For that the new frame will be placed on the transitions starting position and both frames will be animated until they reach the transitions final positions. 

layerJS is extensible supporting layout engines for layers. Such layouts can modify the positions (or 3d transforms) of all frames in a layer during transitions. 

One possibility is to create a cover flow where frames are shown in a 3D stack with the current frame in the foreground. Transitions will then flip through the stack to the target frame animating all other frames as well.
