The `AddInput()` function is used in the [[Create()|Fuse:Create()]] callback to add inputs (controls) to the Fuse. An input can be one of several control types that are shown in the tools inspector pane, or an image type input which appears on the Fuses node.

```lua
self::AddInput(label, identifier, attributes)
```

with 
* label a string that is typically shown on the left  (e.g. for sliders) or within (e.g. for buttons) of the control.
* identifier a string used for scripting, i.e. when saving the controls value to a lua file
* attributes a table the attributes determining the controls type and properties

# Attributes

## Common Attributes

* `LINKID_DataType` as string that specifies the data type of the control. Set this according to the INPID_InputControl used; e.g., Number for a SliderControl, or Text for a FileControl. Use Image to specify an image input channel for the tool.
  * `FuID`
  * `Gradient`
  * `Image`
  * `Number`
  * `Particles`
  * `Point`
  * `Text`
* LINK_Main


## Input Control Types 

When calling `AddInput()` use one of the following for `INPID_InputControl`:

* ButtonControl
* CheckboxControl
* ColorControl
* ComboControl
* ComboIDControl
* FileControl
* FontFileControl
* GradientControl
* LabelControl
* MultiButtonControl
* MultiButtonIDControl
* OffsetControl
* RangeControl
* ScrewControl
* SliderControl
* TextEditControl

## Preview Control Types

Values for `INPID_PreviewControl` are:

* AngleControl
* CrosshairControl
* ImgOverlayControl
* RectangleControl
* PointControl
* TransformControl
