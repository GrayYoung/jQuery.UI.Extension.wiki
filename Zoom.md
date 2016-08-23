### [Demos](http://grayyoung.github.io/jQuery.UI.Extension/demos/zoom/index.html)

### options
##### alwaysOn
>**Type**: Boolean | **Default**: false
######
Always show the zoom view.
###### Code examples:
`$('#zoom').zoom({`<br />
&nbsp;&nbsp;&nbsp;&nbsp;`alwaysOn : true`<br />
`});`

##### center
>**Type**: Boolean | **Default**: true
######
Position the image to center.
###### Code examples:
`$('#zoom').zoom({`<br />
&nbsp;&nbsp;&nbsp;&nbsp;`center : false`<br />
`});`

##### extraClass
>**Type**: Object | **Default**: null
######
Add other classes to the widget.
###### frame
**Type**: String
###### content
**Type**: String
###### item
**Type**: String

##### height
>**Type**: String or Number| **Default**: "auto"
######
The height of the zoom view.

##### hide
>**Type**: Object | **Default**: null
######
How to animate the hiding of the element.
[See more](http://api.jqueryui.com/jQuery.widget/#option-hide)

##### position
>**Type**: Object | **Default**: {
 my : "left top",
 at : "right+30 top",
 collision : "none"
}
######
The position of the zoom view. This value only for type[ standard | drag ], but 'inner'.<br />
See [API.jQueryUI.Position](http://api.jqueryui.com/position/).

##### preload
>**Type**: Boolean| **Default**: true
######
If preload the larger image.

##### show
>**Type**: Object | **Default**: null
######
How to animate the showing of the element.
[See more](http://api.jqueryui.com/jQuery.widget/#option-show)

##### width
>**Type**:  String or Number | **Default**: "auto"
######
The width of the zoom view.

##### times
>**Type**:  Number | **Default**: 0
######
Magnification of the zoom image.

##### type
>**Type**:  String | **Default**: "standard" | [ standard | inner | drag ]
######
How to position the zoom image.

### Methods
#### refresh
>Refresh image of the zoom view, it's obvious if you change the image src attribute.<br />
This method does not accept any arguments.<br />
#####Code examples:
`$( ".selector" ).zoom("refresh");`

#### destroy
>Removes the dialog functionality completely. This will return the element back to its pre-init state.<br />
This method does not accept any arguments.<br />
#####Code examples:
`$( ".selector" ).zoom("destroy");`

### Events
#### create
>Triggered when the wigdet is created.<br />
* event<br />
  Type: Event
* ui<br />
  Type: Object
Note: The ui object is empty but included for consistency with other events.
This method does not accept any arguments.

>#####Code examples:
Initialize the dialog with the create callback specified:<br />
`$( ".selector" ).zoom({`
  `create: function( event, ui ) {}`
`});`

### Example
`<div id="jq_ui-zoom" style="width: 400px; height: 600px;" class="row photoViewer" data-src="http://placehold.it/1000x1252&text=Product Photo">`<br />
&nbsp;&nbsp;`<img src="http://placehold.it/400x600&text=Product Photo A" alt="Product Photo" title="Product Photo" />`<br />
`</div>`<br /><br />
`var $zoom = $('#jq_ui-zoom').zoom({`<br />
&nbsp;&nbsp;`type : 'inner'`<br />
`});`