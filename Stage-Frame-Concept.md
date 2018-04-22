# Stage-Frame concept #

layerJS introduces the Stage-Frame concept. Frames are arbitrary HTML fragments - the content of your site - that can be fit into Stages (viewports) dynamically. The root Stage is usually the browser window and its Frames represent sub pages or app screens. Frames can be exchanged within Stages using animated transitions like swipes, fades or 3D transitions. Stages and Frames can be nested such that a slider can exists within an animated frame. Frames can be placed on overlapping layers allowing effects like floating menus or parallax backgrounds.

A stage in layerJS represent a viewport, a rectangular area within which frames are shown. Usually there is one frame shown at a time, the active frame. A transitions “fits” a new frame in the stage, moving the former frame out of focus, making the new frame the active frame. 

In the most simple case, if the stage and the frame have the same aspect ratio, fitting means that frame’s top left corner will be at the stage’s top-left corner and frame’s top right corner will be at the stage’s top-right corner and so on for the other 2 corners. If the aspect ratios are different, the fitting depends on the `fit-to`property of the frame. Details can be found in the [Frames](Frame-Fitting) page. 

![Stage-Frame-Layers](img/layers_white_wiki.jpg)

Above picture shows a menu frame on top of a content frame (main frame) fit into the root stage (the browser window. Within the content frame is a nested stage that contains 3 frames between which the user can swipe vertically. [This video](https://youtu.be/fqbivbflDXs) shows the example in action. 

# Stage-Layer-Frame concept #

While the Stage-Frame concept as explained above would be in principle sufficient to allow all kind of transitions, introducing a Layer as organizational level has a number of advantages. First, by creating several layers in a stage, frames (in the top layer) can float on top of other frames (in the lower layer).

Second, transitions in one layer are independent of the other layer. So each Layer has it's own active frame that can be exchanged independently by a transition. Also, each layer can have a different [Layouts](Layouts) assigned allowing a different placement of frames and different transitions types. 

Stages, Layers and Frames are defined `<div>`s in your HTML code. 
```
<div lj-type="stage">
    <div lj-type="layer" lj-default-frame="main" >
        <div lj-type="frame" id="main" lj-fit-to="responsive-width" lj-start-postion="top">
            … your HTML content …
        </div>
        … next frame … 
    </div>
    … next layer … 
</div>
```