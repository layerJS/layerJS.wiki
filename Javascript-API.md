While layerJS can be controlled completely from HTML (through attributes and links) it is still possible to interact through a JavaScript API. This can be helpful if the UI should change based on an event in the app (instead of a user interaction) or if the app needs to react to changes in the UI.

## layerJS Methods ##

### select

```
layerJS.select(selector: string)
```
get a specific layerJS object (a stage, layer or frame)
<table>
<tr>
<td><b>Parameter</b> </td><td> <b>Description</b> </td>
</tr>
<tr>
<td>selector </td><td> a css selector for any layerJS object </td>
</tr>
</table>
Example:

```
layerJS.select('#layerid');
```

## layer Methods ##
### transitionTo

```
Layer.transitionTo(framename: string, transitionOptions: object)
```
can be used to change the active frame of a layer. This will be animated according to the transitionOptions.
<table>
<tr>
<td><b>Parameter</b> </td><td> <b>Description</b> </td>
</tr>
<tr>
<td>framename </td><td> the name of the frame to which it should transition </td>
</tr>
<tr>
<td> transitionOptions </td><td> an object:<pre>
{
   type: transition type, e.g. "left",
   duration: time in milliseconds,
   startPosition: initial scroll position, e.g. "top"
}
</pre>
</td>
</tr>
</table>
Example:

```
layerJS.select('#layerid').transitionTo('frame1',{type:'left', duration: '500'});
```
