# layerJS GSoC 2019 project #

layerJS applies for Google Summer of Code 2019. This page gives an overview about all tasks and ideas for students in the summer program. You can chose any of the ideas, combine several of them or add you own and use them to create your application.

It is highly recommended to get in touch with us early. This gives us the opportunity to get to know you and lets you ask us detailed questions about the project and its goals. Please contact us via [developers@layerjs.org](mailto:developers@layerjs.org).

Checkout our [How to apply](GSoC_2019_How_To_Apply) guide.

## Idea 1: AngularJS integration ##

layerJS and AngularJS complement each other very well. While layerJS defines which parts of a site or app are shown when and how, AngularJS defines the changes of the content due to changes in the underlying data models. Both frameworks are based on HTML markup to which functionality is connected through model binding based on data attributes. 

AngularJS knows a mechanism called "views" which works like a simplified version of layerJS' Stage-Frame concept. One goal will be to allow layerJS to take over this function in Angular projects. Furthermore, if new content is retrieved and added as additional layerJS frames to the site, Angular and layerJS need to sync each other in order to correctly render the new content. 

## Idea 2: Advanced navigation gestures ##

layerJS supports triggering frame transitions through gestures. Examples are pulling in a menu from the top or switching through app screens with left and right swipes. 

The goal will be to implement a unified gesture handling that captures the user intend (e.g. a left swipe) independently whether the users uses a touch screen, the touchpad or a mouse. 

The gesture handling should further be fluent in a way that for example scrolling and swiping to the next frame can be performed seamlessly with a single gesture. Also skipping to many frames with quick subsequent gestures should be possible without breaks.

## Idea 3: Layer Layouts ##

Transitions occur between frames of the same layer. Currently, layerJS support only transition involving two frames. For that the new frame will be placed on the transitions starting position and both frames will be animated until they reach the transitions final positions. 

layerJS is extensible supporting layout engines for layers. Such layouts can modify the positions (or 3d transforms) of all frames in a layer during transitions. 

The goal will be to develop a layer layout that supports transitions between frames fixed on a 2D layer. This will support transitions known from presentation software like Prezi inlcuding moves, rotations and zoom on a 2D layer. 

Another layout could create a cover flow where frames are shown in a 3D stack with the current frame in the foreground. Transitions will then flip through the stack to the target frame animating all other frames as well.

## Idea 4: Wordpress theme support ##

Wordpress is one of the most used hosting platforms for websites. It would be great for Wordpress developers to pep up their themes with some layerJS interactivity. 

The goal will be to create a sample wordpress theme that takes advantage of layerJS Stage-Frame concept. Menus and Posts should be rendered on separate frames in different layers. New content needs to be loaded dynamically, potentially be split into parts and added as new frames. 

This should be done without modifying wordpress itself, but rather by injecting layerJS and glue code into the theme.

## Idea 4: TypeScript conversion ##

TypeScript is designed for development of large applications and transcompiles to JavaScript. As TypeScript is a superset of JavaScript, existing JavaScript programs are also valid TypeScript programs. TypeScript may be used to develop JavaScript applications for both client-side and server-side (Node.js) execution. TypeScript supports definition files that can contain type information of existing JavaScript libraries, much like C++ header files can describe the structure of existing object files. This enables other programs to use the values defined in the files as if they were statically typed TypeScript entities.

LayerJS writting in plain JavaScript. The goal would be to convert the existing JavaScript codebase to a TypeScript codebase. This would make the LayerJS code mucher cleaner and clearer so that is can be easier to use in other TypeScript based applications.

## Idea 5: A Grid Layout ##

LayerJS has multiple layout's that can be used to show a view in it's layer. A layout that is still missing is the Grid layout. With this layout, all the views within a layer can be shown in a grid. Each view can be configured to be shown at a specific location (combination column and row = grid item) or in a free flow in the grid. The size of each view will be adapted to the size of it's grid item. A grid item can contain multiple rows or columns (think colspan and rowspan).

The goal will be to implement this Grid layout into LayerJS so that it can be used.
