### [Demos](http://grayyoung.github.io/jQuery.UI.Extension/demos/carousel/index.html)

### options
##### easing
>**Type**: String | **swing**: ''
######
.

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
.

##### items
>**Type**: String | **Default**: "> *"
######
.

##### keepButtons
>**Type**: Booleans | **Default**: false
######
.

##### orientation
>**Type**: String[ horizontal | vertical ] | **Default**: "horizontal"
######
.

##### speed
>**Type**: String or Number | **Default**: 'normal'
######
.

##### width
>**Type**:  String or Number | **Default**: "auto"
######
.

### Methods
#### refresh
>Refresh image of the widget, it's obvious if you add new items into the widget.<br />
This method does not accept any arguments.<br />
#####Code examples:
`$( ".selector" ).carousel("refresh");`

#### destroy
>Removes the widget functionality completely. This will return the element back to its pre-init state.<br />
This method does not accept any arguments.<br />
#####Code examples:
`$( ".selector" ).carousel("destroy");`

#### previous
>#####Code examples:
`$( ".selector" ).carousel("previous");`

#### next
>#####Code examples:
`$( ".selector" ).carousel("next");`

### Events
#### select
>Triggered when the itme is selected.<br />
* event<br />
  Type: Event
* ui<br />
  Type: Object

>#####Code examples:
`$( ".selector" ).carousel({`
  `select: function( event, ui ) {}`
`});`