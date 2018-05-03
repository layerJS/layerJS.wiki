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
### getState

```
layerJS.getState(document)
```
get the state object for a document. See below for what you can do with it.
<table>
<tr>
<td><b>Parameter</b> </td><td> <b>Description</b> </td>
</tr>
<tr>
<td>document </td><td> optional document for which you would like to get the state. defaults to window.document </td>
</tr>
</table>
Example:

```
layerJS.getState();
```
## State Methods ##
### transitionTo

```
State.transitionTo(state: array, transitionOptions: object|array)
```
can be used to change the state of one or more layers. This will be animated according to the transitionOptions.
<table>
<tr>
<td><b>Parameter</b> </td><td> <b>Description</b> </td>
</tr>
<tr>
<td>state </td><td> an array of paths. A path is a string representing the active frame in a layer. e.g. "stage1.contentlayer.frame2" will make frame2 the active frame in contentlayer which is in stage1. The begining of the path can be omitted if the path is unique e.g. "contentlayer.frame2" or even "frame2" </td>
</tr>
<tr>
<td> transitionOptions </td><td> array of transitons object or a single object:<pre>
{
   type: transition type, e.g. "left",
   duration: time in milliseconds,
   startPosition: initial scroll position, e.g. "top"
}
</pre>
if only one object is given it will be used for all layers that are changed. otherwiese provide one transitionObject for each path your specify.
</td>
</tr>
</table>
Example:

```
layerJS.getState().transitionTo(['menulayer.!none','backdrop.!none','contentlayer.frame2'],{type:'left', duration: '500'});
```
### exportState

```
State.exportState():array
```
returns an array of active paths in the current document
<table>
<tr>
<td><b>Parameter</b> </td><td> <b>Description</b> </td>
</tr>
<tr>
<td>returns: array </td><td> returns an array of paths. This has the same syntax as the parameter to State.transitionsTo(), eg. ["stage1.contentlayer.frame2","stage1.menulayer.menu"]. You can feed this (or a subset) back into transitionTo. </td>
</tr>
</table>
Example:

```
layerJS.getState().exportState();
```
## Router Methods ##
### navigate

```
Router.navigate(url_fragment: string)
```
can be used to change the state using the link syntax of the [hashrouter](Links).
<table>
<tr>
<td><b>Parameter</b> </td><td> <b>Description</b> </td>
</tr>
<tr>
<td>url_fragment </td><td> the "hash" part of the url in the format of the hashrouter. e.g. "#contentlayer.frame2;menulayer.!none" </td>
</tr>
</table>
Example:

```
layerJS.router.navigate('#contentlayer.frame2;menulayer.!none');
```

## Layer Methods ##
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
### scrollTo

```
Layer.scrollTo(x: number, y: number, transitionOptions: object)
```
scroll to a specific position in the current frame
<table>
<tr>
<td><b>Parameter</b> </td><td> <b>Description</b> </td>
</tr>
<tr>
<td>x </td><td> horizontal scroll position </td>
</tr>
<tr>
<td>y </td><td> vertical scroll position </td>
</tr>
<tr>
<td> transitionOptions </td><td> an object:<pre>
{
   duration: time in milliseconds,
}
</pre>
</td>
</tr>
</table>
Example:

```
layerJS.select('#layerid').scrollTo(0, 200,{duration: '500'});
```
## Events ##
### stateChanged

```
State.on('stateChanged', callback: function())
```
will trigger the callback function whenever thes state is changed.

Example:
```
layerJS.getState().on('stateChanged', function(){ ... });
```

### transitionPrepared

```
Layer.on('transitionPrepared', callback: function())
```
will trigger right before the transition animation actually starts. if more than one transition will be run at the same time those will actually start at the same time.
```
layerJS.select('menulayer').on('transitionPrepared', function(){ ... });
```
### transitionFinished

```
Layer.on('transitionFinished', callback: function(framename))
```
will trigger after the transition animations ends. Will provide the new active framename as parameter.
```
layerJS.select('menulayer').on('transitionFinished', function(framename){ ... });
```
