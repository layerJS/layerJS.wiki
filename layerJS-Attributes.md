The behaviour of layerJS can be completely controlled by HTML attributes and links. This article gives you a full list of attributes.

layerJS elements are structured in nested [stage-layer-frame hierarchies](Stage-Frame-Concept) which look in its simplest from as follows:
```
<div lj-type="stage">
    <div lj-type="layer">
        <div lj-type="frame">
            … your HTML code …
        </div>
    </div>
</div>
```
Each of the 3 types of elements can be controlled by various HTML attributes. All layerJS attributes start with `data-lj-`(strictly HTML compliant) or `lj-`(short form). 

Example:
```
<div lj-type="frame" lj-transition="fade">
  … your HTML code …
</div>
```

Alternatively the behaviour can be controlled by CSS custom attributes. Most attributes (except **lj-name**, **lj-type**) can also be defined in CSS. Attributes in CSS always start with `--lj-`.
```
#frameid {
  --lj-transition: left;
}
```

Note: CSS properties take precedence before HTML attributes. 

## List of attributes

The different attributes and their functions are defined below. Each attribute can be used in the `data-lj-*` or `lj-*`form in HTML or in the `--lj-*` form in CSS. For simplicity the table below only shows the `lj-`form.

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
<td>lj-fit-to</td>
<td align="center"></td>
<td align="center">X</td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
The dimensions of the frame doesn't always match the dimensions of it's stage. With this property you can specify which fitting strategy to use. <br>Possible values: <br><b>width (default), height, responsive-width, responsive-height, repsonsive, fixed, elastic-width, elastic-height, responsive-width, responsive-height, fixed</b>. <br/>
When a frame doesn't have a fitting strategy defined, it will use the fitting strategy that is defined on the layer.
</td>
</tr>
<tr>
<td>lj-start-position</td>
<td align="center"></td>
<td align="center">X</td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Most fitting strategies (see lj-fit-to) will fit either the frames width or height into the stage. The other frame dimension will generally be too short or to long for the stage. This attribute controls how the frame is aligned to the stage borders initially. For example if you specify lj-fit-to="responsive-width" and lj-start-position="bottom" the frame will initially be scrolled down completely. <br>
Possible values:<br><b>top, bottom, left, right, center, top-left, top-right, bottom-left, bottom-right</b>. Default is top-left.<br>
The combined values are good for the 'fixed' fitting strategy which has freedom in both dimensions.<br>
Note: This will work regardless of scrolling being active or not. If scrolling is not active lj-start-position will determine the frame position for ever, in case of scrolling just the start position.
</td>
</tr>
<tr>
<td>lj-no-scrolling</td>
<td align="center"></td>
<td align="center">X</td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Disables scrolling even if it would occur if one of the frame dimension is larger than the stage. Boolean ("true"/"false"). Default is "false"
</td>
</tr>
<tr>
<td>lj-transition</td>
<td align="center"></td>
<td align="center">X</td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4" markdown="1">
Specify the transition type. This is dependent on the layout (see next section). <br>
For the slide layout:<b>left, right, up, down, fade, blur, zoomin, zoomout, slideOverLeft, slideOverRight, slideOverUp, slideOverDown, none, default</b>. Default is a left transition<br>
For the canvas layout: <b>default</b>. Default is a motion that "zooms" to the position of the new active frame.<br>
Note: If you specify the transition on the frame and two frames have different transitions, the old frame will move out with its own transition, while the new active frame will move in with its transition.<br>
Note: You can also specify the transition in the link.
</td>
</tr>
<tr>
<td>lj-layout</td>
<td align="center"></td>
<td align="center">X</td>
<td align="center"></td>
</tr>
<tr>
<td colspan="4">
Determines how frames are shown in a layer. Currently 2 layouts are supported:<br>
<b>slide</b> (default): the slide layout will always show only one frame at a time (the active frame) which is fit into the stage according to the fitting mode. During a transition this frame is exchanged by the new active frame.<br>
<b>canvas</b>: all frames have fixed positions on an infinite canvas. The active frame will be fit into the stage according to the fitting mode. Other frames will be visible if they overlap with the current frame. Transitions will "zoom" to the new active frame similar to the effect known from prezi.com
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
This specifies the frame(name) that the layer should show initially.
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
When true (default), layerjs will use the native scrolling of the browser. This will have some implications. First, layerJS will insert helper div into the layer that will natively scroll in the layer div. Therefore, the layer itself will expand to the full stage. This shouldn't be used for layers on top as you can't click through. <br>
When false, layerJS will move the frame using the transform CSS property. The layer itself will have a zero size which is ideal for layers on top of other content like menues of popups.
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
Specifies the name of the frame left of the current frame. Used for swiping to the right on touchpad or touchscreens.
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
Specifies the name of the frame right of the current frame. Used for swiping to the left on touchpad or touchscreens.
</tr>
<tr>
<td>lj-neighbors.t</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Specifies the name of the frame on top of the current frame. Used for swiping to the down on touchpad or touchscreens.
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
Specifies the name of the frame below of the current frame. Used for swiping to the up on touchpad or touchscreens.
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
<tr>
<td>lj-no-url</td>
<td align="center"></td>
<td align="center">X</td>
<td align="center"></td>
</tr>
<tr>
<td colspan="4">
Will not show the state of the layer in the URL. Useful for menus, etc. which would otherwise pollute the URL once the non-default frame (e.g. #menuopen) is triggered.
</td>
</tr>
<tr>
<td>lj-no-link</td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td colspan="4">
This attribute should be entered to any link that links to pages on the same domain, but shouldn't be handled by the layerJS router.
</td>
</tr>
</tbody>
</table>

## Layout specific attributes

### Canvas layout

The Canvas layout allows placing (rotated or scaled) frames arbitrarily on an "infinite" canvas. Then the user can navigate between those frames by zooming into those frames, resulting in panning, zooming and rotating transitions. 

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
<td>lj-width</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Specifies the width of a view. This can also be done by CSS `width`.</td>
</tr>
<tr>
<td>lj-height</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Specifies the height of a view. This can also be done by CSS `height`.</td>
</tr>
<tr>
<td>lj-x</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Specifies the X coordinate of a view on the infinite canvas. This is preferred over setting the position using CSS top/left as this will be overwritten by layerjs and may lead to race conditions. Note: units (like `vw, em` etc.) are allowed.</td>
</tr>
<tr>
<td>lj-y</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Specifies the Y coordinate of a view on the infinite canvas. This is preferred over setting the position using CSS top/left as this will be overwritten by layerjs and may lead to race conditions. Note: units (like `vw, em` etc.) are allowed.</td>
</tr>
<tr>
<td>lj-scale</td>
<td align="center"></td>
<td align="center"></td>
<td align="center">X</td>
</tr>
<tr>
<td colspan="4">
Specifies how much the frame should be scaled.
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
</tbody>
</table>

## Fitting mode specific attributes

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
</tbody>
</table>
