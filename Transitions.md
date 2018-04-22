# Transitions

Every Layer has an active Frame. Transitions are exchanging the current active Frame of a Layer with a target Frame using an animation. Different transition types exist, including
- left
- right 
- up
- down
- fade
- blur
- zoomin 
- zoomout

The active Frame can become the special "!none" Frame in which case no Frame is shown. You can specify the transition type in a link (see [Links](Links)) or as Frame or Layer attribute:
```
<div lj-type="frame" lj-transition="left"></div>
```

Layouts define which Frames are shown where. The default Layout is the Slide-Layout which only shows the active Frame fitted into the Stage. During a transition the current Frame and the target Frame are shown. See also [Layouts](Layouts).

Interstage transitions allow sending Frames across Layers and Stages. This allows for example to "zoom" a Frame from a grid to fullscreen.