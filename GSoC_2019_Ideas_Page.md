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

LayerJS layouts define how one or more frames are shown in a stage. Currently the "slide layout" (fit active frame to stage, hide all others) and the "canvas layout" (show all frames at fixed positions and zoom to active frame) are supported. Both position frames by explicitly setting the frame positions and dimensions.

The static layout shall let the browser define the positions of the frames based on regular layout rules. So for example frames can be arranged using a CSS grid or flex layout. But if a frame is sent to such a layer or is shown/hidden, the final positions can't actually be calculated by layerJS, but actually need to be measured from the layout the browser will create. The only way to do this is using the [FLIP Technique](https://css-tricks.com/animating-layouts-with-the-flip-technique/)

The implementation will need to go very deep into layerJS transition functions, so the task can be hard. But in the end, this layout will be very flexible and will reduce the need for further custom layouts strongly. 

## Idea 5: A Grid Layout ##

An important layout is the Grid layout. With this layout, all the views within a layer will be shown in a grid. Each view can be configured to be shown at a specific location (combination column and row = grid item) or in a free flow in the grid. The size of each view will be adapted to the size of it's grid item. A grid item can contain multiple rows or columns (think colspan and rowspan).

This layout will be similar but different than the static layout with CSS grid described above. Here, layerJS will calculate the frame positions in advance and hence doesn't need the FLIP technique. Also, layerJS can use the layerJS fitting modes to place a frame into a particular grid position (FLIP wouldn't). 

Altogether, the grid layout may have additional merits above the static layout, but we probably won't support both during this summer of code.

## Idea 6: Refactor state and transitions / layerJS 2

State in layerJS defines which Frame is in which layer/stage and which frames are shown/active. Currently this information is kept in a data structure and needs to be kept in sync with the DOM. However, we think, that we could merely rely on DOM since looking up the elements today only takes a few milliseconds. 

In order to trigger transitions, state change requests like the following:
```
state.transitionTo([
  'slider.slide1',
  'menulayer.!none'
]);
```
need to be resolved based on the current DOM state (find layer 'slider' and the frame 'slide1' and then activate this frame and hide all frames in the layer 'menulayer'). 

The state's transitionTo() method will resolve the above request and calculate which frames need to transform where and hence calculate the next state. At the same time a number of frames animations need to be calculated to visualize the state transition.

Currently, transition are layer based. However, with new features like static layout and interstage transitions we would like to refactor to frame based animation, where a state transition triggers a number of frame transitions, where each frame has a starting layer, a starting position, an ending layer and a ending position. As the other frames in a layer may react to the state change of another frame, a frame transition may trigger a number of dependent frame transitions.

This idea is probably the hardest task, but also the most rewarding. It will change the core of layerJS. You will be working on that core, creating an universal composition and navigation library that can drive future user interfaces of the web. This will be the basis for layerJS 2.

## Idea 7: 3d Transitions / More Layer Layouts ##

Layouts have been explained in idea 4 & 5. Feel free to propose more layouts, for example a 3D cover flow layout or a stack layout. Please note, that we probably won't choose this idea on its own but it may be a good extension if you get through one of the other tasks quite quickly.

## Idea 8: Wordpress theme support ##

Wordpress is one of the most used hosting platforms for websites. It would be great for Wordpress developers to pep up their themes with some layerJS interactivity. 

The goal will be to create a sample wordpress theme that takes advantage of layerJS Stage-Frame concept. Menus and Posts should be rendered on separate frames in different layers. New content needs to be loaded dynamically, potentially be split into parts and added as new frames. 

This should be done without modifying wordpress itself, but rather by injecting layerJS and glue code into the theme.

## Idea 9: TypeScript conversion ##

TypeScript is designed for development of large applications and transcompiles to JavaScript. As TypeScript is a superset of JavaScript, existing JavaScript programs are also valid TypeScript programs. TypeScript may be used to develop JavaScript applications for both client-side and server-side (Node.js) execution. TypeScript supports definition files that can contain type information of existing JavaScript libraries, much like C++ header files can describe the structure of existing object files. This enables other programs to use the values defined in the files as if they were statically typed TypeScript entities.

LayerJS is written in plain JavaScript. The goal would be to convert the existing JavaScript codebase to a TypeScript codebase. This would make the LayerJS code much cleaner and clearer so that is can be easier to use in other TypeScript based applications.

