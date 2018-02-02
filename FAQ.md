# FAQ #

1. LJ attributes doen't seem to work.
> This may be related to the browser becomming very strict about html5. This will break the use of lj-* attributes. A fix is to use data-lj-* attributes.

2. All my frames overlap.
> Check the console output of your browser. There might be an erorr in the setup. The console shows extra information is case of an error. <br/>
It could also be that you are in the canvas layout and that you didn't define x and y coordinates for your frame(s).

2. I can't see any frames in the Stage.
> In order to show the frames/layers the stage needs to have dimensions defined. Make sure that you defined some dimensions for the stage.

3. Multiple frames found.
> LayerJS has found frames that have the same name. Frame names need to be unique.

4. No view type found for an element
 > Investigate the value for the lj-type attribute of the element. Make sure that the value is either stage, layer or frame.

5. Auto-width is not working
> Check what value you used for the fit-to. The stage can't adapt it's width if the frame is fit into the width direction.

6. Auto-height is not working
> Check what value you used for the fit-to. The stage can't adapt it's height if the frame is fit into the height direction.
