# layerJS GSoC 2019 project #

layerJS applies for Google Summer of Code 2019. This page gives an overview about all tasks and ideas for students in the summer program. You can chose any of the ideas, combine several of them or add you own and use them to create your application.

It is highly recommended to get in touch with us early. This gives us the opportunity to get to know you and lets you ask us detailed questions about the project and its goals. Please contact us via [developers@layerjs.org](mailto:developers@layerjs.org).

Checkout our [How to apply](GSoC_2019_How_To_Apply) guide.

## Idea 1: AngularJS integration ##

layerJS and AngularJS complement each other very well. While layerJS defines which parts of a site or app are shown when and how, AngularJS defines the changes of the content due to changes in the underlying data models. Both frameworks are based on HTML markup to which functionality is connected through model binding based on data attributes. 

AngularJS knows a mechanism called "views" which works like a simplified version of layerJS' Stage-Frame concept. One goal will be to allow layerJS to take over this function in Angular projects. Furthermore, if new content is retrieved and added as additional layerJS frames to the site, Angular and layerJS need to sync each other in order to correctly render the new content. 

## Idea 2: Advanced navigation gestures ##

layerJS supports triggering frame transitions through gestures. Examples are pulling in a menu from the top or switching through app screens with left and right swipes. 

Currently the gesture will trigger the transition which is then executed from start to end. In future we would like to support "parametric" transitions. Here a finger movement would start the transition, but the animation would closely follow the finger. In particular if the finger stops, the animation would stop as well. This would allow the user to stop and even reverse/abort the transition.

In order to do this, the transitions must be parameterised. This means the transitions pre-position and post-position are calculated and a function is defined which interpolates between the two positions. Then the gesture progression is used as a parameter for this function.

## Idea 3: Simplification of Stage-Layer-Frame hierarchy

Currently layerJS requires as stage to have at least on layer. So the minimum set of elements to have a layerJS transition is a stage, a layer and a frame. However, for simple cases (where only one layer is needed), the layer wouldn't be needed.

The idea is to unify the code for stage and layer and then to allow a single stage element to take over the functions of the stage and the layer at the same time.

## Idea 4: Static Layout (FLIP Technique)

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
