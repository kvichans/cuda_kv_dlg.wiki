# Purpose
- Make [an object API]  (https://github.com/kvichans/cuda_kv_dlg/wiki/API-reference-(ru)) above the procedural [dlg_proc](http://wiki.freepascal.org/CudaText_API#dlg_proc) and [menu_proc](http://wiki.freepascal.org/CudaText_API#menu_proc).
- Decrease the size of code for dialogs
- [Fix?](Correction) and [add]
# Properties

## Compactness 
The `cuda_kv_dlg` plugin provides a way to write compact code for dialogs.
- Descriptions of all controls are collected in a General list. Such a list creates all controls at once (in the constructor), and changes any of their subgroup (in response to events).
- Shortened synonyms have been added to attribute names and constants for values. For example, instead of `type='checklistbox'` you can write  `tp= 'clbx'`.
- Added new attributes that significantly shorten the description. For example, anchor `aid`, `a`, and `on` instead of `on_select`, `on_click` and `on_change`.
- Added stunt actions. For example, you can set the label alignment to the right if it starts with`>`.
 Calls `dlg_proc` is replaced by the reference to the object `DlgAg`.
 Calls `menu_proc` replaced with one structure that describes the menu you want to pass to the method `show_menu(...)` of the `DlgAg` object . 

## Natural data format
In the standard API `dlg_proc` attribute values have a limited set of formats: 
- `True` / `False`, 
- numbers, 
- strings,
- functions. 

It is often necessary to specify complex structures. For example, in the `listview` table description, that is, all headers and all cells, is in the `items` attribute. The standard API uses packaging of such complex structures into strings. The mediator relieves the developer of the dialogues of the study of the details of such a package and can convey the natural structure of a Python. Similarly, the *backwards*, i.e. when unpacking complex values. For example, for `checklistbox`, the `val` attribute passes the position of the caret and all checks in the list, the standard API packages this data into a string, and the broker returns it as `(sel,[ch0,ch1,...])`.

# Additional services

## Restore the size of the form
The mediator automatically saves and restores the size/position of resizable forms. 

The data is stored in the `settings/plugin history.json` file.

## Consider the scaling of the OS
The broker takes into account that the OS can scale the entire user interface.
The developer of the plugin asks and receives the positions and sizes as if the scale of the OS was 100%.

## Calculation of the position 
The standard API allows you to specify only the position of the upper left point of the control and its dimensions.

The mediator allows you to flexibly set the positions of the right/lower boundary to use them to calculate the left/upper boundary or to calculate dimensions.

It is possible to use negative values for positions as indents from the *opposite* border. This makes it easier to arrange controls at the right/bottom border of the form.

### Text alignment
The mediator provides a way to align any two controls that display single-line text so that their texts are at the same height. For example, it can be a label and an editor, or a combo and a drop-down list.
- For a control that requires alignment, you must specify not `y`, but `tid`, indicating the name of the control, which will be aligned.

### Alternative anchor attributes
In addition to the nine *complex* regular [anchor attributes] (http://wiki.freepascal.org/CudaText_API#Anchors) the mediator provides two *simple*: 
- `aid` - the name of the control to which the source will be attached. If not specified, then to the nearest container. 
- `a` - assembled from substrings - *bricks*:
   - `l>` `r>` `>>` - left/right / both control borders are attached to the right border of the container,
   - `t.` `b.` `..` - upper/lower / both control borders are attached to the lower border of the container,
   - `--` `||` - horizontal/vertical centering of the whole control.
  

## Translation to the regular API
There is an easy way through the constructor parameter to make the code consisting only of the standard API, which will create the same dialog as the complex API. This can be useful to separate the problem of the CudaText from the problems of the plugin.
