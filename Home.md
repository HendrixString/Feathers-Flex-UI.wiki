# Feathers-Flex-UI
 a Feather/Starling extension of responsive/flexible ui controls and general mobile
 framework.
 
## How to use
simply fork or download the project, you can also download the binary itself and link it
to your project, or import to your IDE of choice such as `Flash Builder 4.7`. We support
`Starling 1.5` and `Feathers 2` and at least version 15 of `Adobe AIR SDK`.

## Features
### UI

Every component is a `FlexComp` object, every flexible component has the following
properties:
* `percentWidth` - the width percentage of the control based on it's parent( or relativeCalcWidthParent) 
* `percentHeight` - the height percentage of the control based on it's parent( or relativeCalcHeightParent) 
* `top, bottom, left, right` - the margin in exact pixels
* `topPercentHeight, bottomPercentHeight` - the margin based on percentages of parent height 
* `leftPercentWidth, rightPercentWidth` - the margin based on percentages of parent width
* `horizontalCenter` - how far is the control from being centered horizontally
* `verticalCenter` - how far is the control from being centered vertically
* `relativeCalcWidthParent` - you can change the parent on which percentage based layout
* `relativeCalcHeightParent` - you can change the parent on which percentage based layout
* `horizontalAlign`, `verticalAlign` - layout property for children layout alignment
* `isSensitiveToParent` - should the control be sensitive to his parent changes
* `id` - identifier
* `backgroundSkin` - a skin for background

- a full set of core flexible components
  * `FlexLabel`<br/>
resizes font size according to width/height. right now only supports single line labels.
give it height, then <code>validate()</code> and you will get a label with font size according 
to height and you will get new height and width.<br>
  * `FlexImage`<br/>
a Flex comp Image container
<ul>
<li>set <code>scaleMode</code> to <code>SCALEMODE_STRECTH, SCALEMODE_LETTERBOX, SCALEMODE_ZOOM, SCALEMODE_NONE</code></li>
<li>set <code>_forceDisposeConcreteTexture</code> to control disposal of concrete textures</li>
<li>set <code>source</code> to MrGfxManager package paths ala "packA::map", or disk path "../assets/a.png"</li>
</ul>
  * `FlexButton`
a responsive flex button, resizes both default icon and font's size.
<ul><li>use <code>this.fontPercentHeight</code>
<li>use <code>this.iconPercentHeight</code></ul>
  * `FlexQuad` - flex version of Quad
  * `FlexList` - flex version of List
  * `FlexTextInput` - flex version of TextInput
  * `DynamicTextInput` - a realtime dynamic font sizing textinput to fit text in a frame

- a set of layout flexible components
  * `ActionBar`
  * `HGroup`
  * `VGroup`
  * `FlexTabBar`
  * `FlexTabBarC`

- a set of dialog flexible components
  * `DatePickerDialog`
  * `TimePickerDialog`
  * `Dialog`
  * `WarningDialog`
  * `PopupLoader`

- a set of extended flexible components
  * `PullDrawer`
  * `DatePicker`
  * `TimePicker`
  * `ZoomContainer`
  * `NumberPicker`
  * `AnimatedControl`
  * `FlexPageIndicator`
  * `LabelList`
  * `SnapList`
  * `MagnifyList`
  * `LazyList`
  * `MainWindow`
  * `HamMainWindow`
  * `AudioNote`
  * `BitmapLayersComposer`
  * `BidiTextField`

- a set of widgets
  * `ListUpdateWidget`
  * `SimpleLoader`

### Data
* data tech

  * `ImageStreamer`
  * `SQLSerialData`

* utilities
  * Serialization, Bitmap, Calendar and more utilities
