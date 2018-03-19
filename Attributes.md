# layerJS Attributes
The behaviour of layerJS can be completely controlled by HTML attributes and links. This article gives you a full list attributes, their description and to which layerJS elements they can be attached to.
<table>
<thead>
<tr>
<th>Attribute</th>
<th align="center">Stage</th>
<th align="center">Layer</th>
<th align="center">Frame</th>
</tr>
</thead>
<tbody>
<tr>
<td>lj-type</td>
<td align="center">X</td>
<td align="center">X</td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
This property defines the type of the element within layerjs. Possible values are: stage, layer, frame.
</td>
</tr>
<tr>
<td>lj-name</td>
<td align="center">X</td>
<td align="center">X</td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
The name can be used to identify an element for example in links. The name takes precedence to the element's id. If not given the elements id is taken or a generic name (e.g. frame[0]) is automatically chosen.
</td>
</tr>
<tr>
<td>lj-width</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Specifies the width of a view.</td>
</tr>
<tr>
<td>lj-height</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Specifies the height of a view.</td>
</tr>
<tr>
<td>lj-x</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Specifies the X coordinate of a view.</td>
</tr>
<tr>
<td>lj-y</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Specifies the Y coordinate of a view.</td>
</tr>
<tr>
<td>lj-scale-x</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Specifies how much the width of the frame should be scaled.
</td>
</tr>
<tr>
<td>lj-scale-y</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Specifies how much the height of the frame should be scaled.</td>
</tr>
<tr>
<td>lj-fit-to</td>
<td align="center"></td>
<td align="center">X</td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
The dimensions of the frame doesn't always match the dimensions of it's stage. With this property we can specify which  fitting strategy to use. Possible values: width (default), height, elastic-width, elastic-height, responsive-width, responsive-height, fixed. <br/>
When a frame doesn't have a fitting strategy defined, it will use the fitting strategy that is defined on the layer.
</td>
</tr>
<tr>
<td>lj-elastic-left</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Elastic fitting frames have kind of margin areas which contain dispensable content. This specifies the left dispensable content.
</td>
</tr>
<tr>
<td>lj-elastic-right</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Elastic fitting frames have kind of margin areas which contain dispensable content. This specifies the left dispensable content.</td>
</tr>
<tr>
<td>lj-elastic-top</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Elastic fitting frames have kind of margin areas which contain dispensable content. This specifies the top dispensable content.</td>
</tr>
<tr>
<td>lj-elastic-bottom</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Elastic fitting frames have kind of margin areas which contain dispensable content. This specifies the bottom dispensable content.</td>
</tr>
<tr>
<td>lj-start-position</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
When the frame is too big for it's stage, you can define a start (scroll) position for the frame. Pos values are: top, bottom, center, left, right, x% (a precentage), x ( a fixed number).
</td>
</tr>
<tr>
<td>lj-neighbors.l</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Contains the frame name of the neighbor at the right direction.
</td>
</tr>
<tr>
<td>lj-neighbors.r</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Contains the frame name of the neighbor at the left direction.</td>
</tr>
<tr>
<td>lj-neighbors.t</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Contains the frame name of the neighbor at the down direction.
</td>
</tr>
<tr>
<td>lj-neighbors.b</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Contains the frame name of the neighbor at the up direction.
</td>
</tr>
<tr>
<td>lj-rotation</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Defines how much the element should be rotated.
</td>
</tr>
<tr>
<td>lj-no-scrolling</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Specifies if there should be scrolling.
</td>
</tr>
<tr>
<td>lj-layout-type</td>
<td align="center"></td>
<td align="center">X</td>
<td align="center"></td>
</tr>
<tr>
<td colspan="4">
Determines in which layout the frames are shown. Possible values: slide, canvas.
</td>
</tr>
<tr>
<td>lj-default-frame</td>
<td align="center"></td>
<td align="center">X</td>
<td align="center"></td>
</tr>
<tr>
<td colspan="4">
This will contain the initial frame(name) that the layer should show.
</td>
</tr>
<tr>
<td>lj-native-scroll</td>
<td align="center"></td>
<td align="center">X</td>
<td align="center"></td>
</tr>
<tr>
<td colspan="4">
When true, layerjs will use the native scrolling of the browser. When false it will use a non native scrolling mechanisme.
</td>
</tr>
<tr>
<td>lj-auto-width</td>
<td align="center">X</td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td colspan="4">
The width of the stage will be adapted to the width of the layer. This attributes contains the name of the layer whose width we need to adapt.
</td>
</tr>
<tr>
<td>lj-auto-height</td>
<td align="center">X</td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td colspan="4">
The height of the stage will be adapted to the height of the layer. This attributes contains the name of the layer whose height we need to adapt.
</td>
</tr>
</tbody>
</table>
