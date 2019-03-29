Content

# General scheme
Here's how you can use a mediator to show a dialogue and respond to events in it.

1. To create an object DlgAg, including transfer functions for the reactions to events and invoke its method `show()`. In most cases, this is enough.
```python
DlgAg(ctrls=...   # Description of all controls: [(name: dict(...)),...].
                  # In addition to the attributes to display, event captures with controls are also specified here.
     , form=...   # Dictionary of attributes of the form.
                  # Here you set the event captures with the form.
    [, vals=...]  # Dictionary of initial values for controls.
                  # Alternative way to set 'val' attributes.
    [, fid=...]   # The name of the control for starting focus.
                  # Alternative way to set form attribute 'fid'.
     ).show()
```
Alternative descriptors `vals` and `fid` have been added for convenience - they will most often need to be changed later, and *change declarations* have the same format as *creation Declaration*. 

2. Create a function for capturing events. 

These can be either functions outside of classes or methods of a class of this kind
```python
def c_callback (ag, name, data=") # for events with controls
def f_callback (ag, key=-1, data=") # for form events
def m_callback (ag, tag) # for menu events
class Smth:
    def c_callback (self, ag, name, data=") # for events with controls
    def f_callback (self, ag, key=-1, data=") # for form events
    def m_callback (self, ag, tag) # for menu events
```
Interception of events is made as follows
```python
def on_menu(ag, name, data="): # to intercept PCM
    ag.show_menu(name, [..., dict(cmd=m_callback,...),...])
DlgAg (ctrls=[(name, dict(..., on_change=c_callback, on_menu=on_menu, ...))]
     , form= dict(..., on_resize=f_callback, ...)
     ).show()

class Smth:
    def on_menu (self, ag, name, data="): # to intercept PCM
        ag.show_menu(name, [..., dict (cmd=self.m_callback,...),...])
smth = Smth()
DlgAg (ctrls=[(name, dict(..., on_change=smth.c_callback, on_menu=smth.on_menu,...))]
     , form= dict(..., on_resize=smth.f_callback,...)
     ).show()
```

3. If you need to change the state of controls and forms.
Inside interceptor methods through the parameter `ag` (an object of type `DlgAg`) you can explore [details about sostoyanii](https://github.com/kvichans/cuda_kv_dlg/wiki/Lib-API-reference-%28ru%29#Процедурный-способ-извлечения-состояния-контролов/формы) controls and forms. You can then close the dialog (return `None`), not changing anything (return `[]`) or to describe the desired change through the return of the dictionary `dict(ctrls=..., form=..., vals=..., fid=...) ` (all keys are optional).

4. Can be obtained from the call `(name,vals)=ag.show` information about which control was the last to react to events (for example, the last button pressed) and the last values in the controls.

***
# Declarative descriptions
Declarative description is used in the constructor
```python
DlgAg (ctrls=[('name', dict(...)),...], form=dict (...))
```
Each control must have a unique name. All names must be different.
In addition to these limitations of the description are completely free. If the key does not point to some control/form property, it is skipped.

Another declarative description is used in event handlers to change controls/ form: via an explicit `ag.update ()` or via dictionary return:
```python
def my_callback(ag, name, data="):
    ag.update (ctrls=[('name', dict(...)),...], form=dict (...))
    return dict (ctrls=[('name', dict(...)),...], form=dict (...))
```
There is an additional restriction on* descriptions * inside handlers - you can refer only to existing controls. References to new controls lead to errors. Type changes are ignored.

## Description of one control
It's always a pair of `('name', dict(...))` from a unique name and attribute dictionary.

### The names of the attributes of the control 
The following attribute names are expected:
- [Properties](http://wiki.freepascal.org/CudaText_API#Control_properties) [events](http://wiki.freepascal.org/CudaText_API#Control_events) API CudaText.
- Additional keys from the intermediary
   - name abbreviations: 
      - `tp` = `type`, 
      - `au` = `autosize`, 
      - `cols` = `columns`, 
      - `ali` = `align`, 
      - `sto` = `tab_stop`, 
      - `tor` = `tab_order`,
   - to calculate position: `b`, `r`, `tid` ([details] (#Calculate-positions)),
   - to attach: `a`, `aid` ([details] (#Alternative-attributes-to-attach-controls)),
   - *distinct* names for *tricky* settings: 
      - 'def_bt=1' instead of `ex0=1` for button, 
      - `min_max_inc= '0.8.2'` instead of `ex0=0, ex1=8, ex2=2` for spinedit,
      - `url='...'` instead of `ex0='...'` for linklabel,
      - `grid=1` instead of `ex0=1` for listview,
      - `at_bottom=1` instead of `ex0=1` for tabs 
      - `ralign=1 `instead of` ex0=1 `for label (or'cap='>..."),
      - `ro_mono_brd= '1.0.1'` instead of `ex0=1, ex1=0, ex2=1` for edit and memo,
   - generic replacement: 
      - `on 'instead of` `on_select` for `listview` and `treeview`, 
      - `on 'instead of` `on_click` for `linklabel`, 
      - `on 'instead of` `on_change` for the rest, 
   - compression of identical: 
      - `sp_lr=2` instead of `sp_l=2, sp_r=2`, 
      - `sp_lrt=2` instead of `sp_l=2, sp_r=2, sp_t=2`, 
      - `sp_lrb=2` instead of `sp_l=2,sp_r=2,sp_b=2`.
      
### Control attribute values
1. If a value of numeric or logical type is expected, the broker does not change anything.

2. Types of controls, that is, the values of the attribute `tp`/`type` can be written in both abbreviated and full [API form](http://wiki.freepascal.org/CudaText_API#Types_2):

| Short    | Full          | Short    | Full             | Short    | Full              |
|    --:   | :--           |    --:   | :--              |      --: | :--               |
| `labl`   | `label`       | `rdgp`   | `radiogroup`     | `  flvw` | `filter_listview` | 
| `lilb`   | `linklabel`   | `cmbx`   | `combo`          | `  bvel` | `bevel`           | 
| `edit`   | `edit`        | `cmbr`   | `combo_ro`       | `  pnel` | `panel`           | 
| `edtp`   | `edit_pwd`    | `libx`   | `listbox`        | `  grop` | `group`           | 
| `sped`   | `spinedit`    | `clbx`   | `checklistbox`   | `  splt` | `splitter`        | 
| `memo`   | `memo`        | `livw`   | `listview`       | `  pags` | `pages`           | 
| `bttn`   | `button`      | `clvw`   | `checklistview`  | `  trvw` | `treeview`        | 
| `rdio`   | `radio`       | `tabs`   | `tabs`           | `  edtr` | `editor`          | 
| `chck`   | `check`       | `clpn`   | `colorpanel`     | `  stbr` | `statusbar`       | 
| `chbt`   | `checkbutton` | `imag`   | `image`          | `  btex` | `button_ex`       | 
| `chgp`   | `checkgroup`  | `flbx`   | `filter_listbox` |          |                   |

3. Complex values.
   - `val` for 'memo' can be specified as a list of strings (can contain '\t').
   - `val` for `chgp`/`checkgroup` can be specified as a list of `0`/`1` or `False`/`True`.
   - `val` for `clbx` /`checklistbox` and `clvw` / `checklistview` can be specified as`(7,['0','1',...])`: the first element of the pair indicates the index of the selected element, the second - the arrangement of daws.
   - `items` for `livw` / `listview` and `clvw` / `checklistview` can be specified as 
      - ([(name, width),...], [[cell,...], [cell,...],...]) 
      - the first element of the pair contains names and widths of columns
      - in the second - values of cells on lines.
   - `cols` / `columns` for `livw` / `listview` and `clvw` / `checklistview` can be specified as a list of dictionaries with keys


| Key name  | Value Type        | Contains            | Default   |
| --------- | ----------------- | ------------------- | --------- |
| `nm`      | строка            | Column name         |           |
| `wd`      | число             | Column widthки      |           |
| `mi`      | число             | Minimal width       | 0         |
| `ma`      | число             | Maximal width       | 0         |
| `al`      | "", "L", "R", "C" | Alignment           | ""        |
| `au`      | True/False        | Auto width          | False     |
| `vi`      | True/False        | Visibility          | True      |

4. The reduction of named constants for values:
   - `ALI_CL`=`ALIGN_CLIENT`,
   - `ALI_LF`=`ALIGN_LEFT`,
   - `ALI_RT`=`ALIGN_RIGHT`,
   - `ALI_TP`=`ALIGN_TOP`,
   - `ALI_BT`=`ALIGN_BOTTOM`.

### Event handler
In the standard API, all engines had such [of signatures](http://wiki.freepascal.org/CudaText_API#Callbacks):
```python
def my (id_dlg, id_ctl, data="):...         #function
class MyClass:
  def my (self, id_dlg, id_ctl, data="):... #method
```
In this form, they can not be tried on in the mediator. 
It is necessary to declare differently for controls, for the form and for the menu.
1. [Event controls](http://wiki.freepascal.org/CudaText_API#Control_events) you need to use the format 
```python
def my (ag, name, data="):...         #function
class MyClass:
  def my (self, ag, name, data="):... #method
```
Here
- name-unique name of the control that intercepted the event,
- ag-copy of the intermediary,
- data - additional information to some events, e.g. pressed keys for `on_mouse_down`.

2. To intercept [form events](http://wiki.freepascal.org/CudaText_API#Form_events) you need to use the format
```python
def my (ag, data="):...         #function
class MyClass:
  def my (self, ag, data="):...	#method
```

2. To trap the events menu, you need to use format (see [Support local menu](https://github.com/kvichans/cuda_kv_dlg/wiki/Lib-API-reference-%28ru%29#Поддержка-локального-меню))
```python
def my (ag, tag):...             #function
class MyClass:
  def my (self, ag, tag):...	    #method
```

### Position calculation
1. Added attributes `r`, `b` together with the standard attributes `x`, `w`, `y`, `h` allow you the flexibility to specify the position of controls. For example
   - By `r` and `x`is calculated by 'w'.
   - By `r` and `w`is calculated 'x'.
   - By `b` and `y`is calculated by 'h'.
   - For `b` and `h` is calculated to `y`.

2. You can configure the proxy (via the `negative_coords_reflect 'key in the` opts' parameter of the constructor) so that negative values of the `x`, `y`, `t`, `b`, `l`, `r` attributes are treated as indents from the *opposite* border of the form or other parent container. For example, 
   - in `ctrls=[('...', dict(x=-100,r=-10))],form=dict (w=400)` will calculate `x` and `r`, so it will be `..., dict (x=300,r=390),...`,
   - in `ctrls=[('...', dict(y=-40,b=-5))],form=dict (h=300)` will calculate `y` and `b`, so it will be `..., dict (y=260,b=295)...`.

3. Some controls have a * natural * (for the platform) height. For them, you can not set the attribute 'h', it will be substituted by an intermediary. In particular, this applies to 
   - `bttn`  / `button`, `chbt` / `checkbutton`,
   - `edit`, `sped` / `spinedit`,
   `'chck`/`check`,`rdio` / `radio`.

4. The following controls cannot be set to a height, but will use *natural* height instead
   - `labl` / `label`, `lilb` / `linklabel`,
   - `cmbx`/`combo`,`cmbr` / `combo_ro`.

5. The `tid ' attribute indicates the name of another control. The vertical position of the control with the `tid ' attribute is selected so that the * text* is in it (not the border!) was on the same level as the text of the said control. It is assumed that both controls have * natural * heights, that is, they are not explicitly set. For example

| Description | dialogue |
| -------------- | ----------- |
| ` ...(tp= 'labl', cap='===', y=0)...(tp= 'edit', val='====', y=0)...` | ![bad](https://user-images.githubusercontent.com/7419630/52805020-b4ea6a80-3096-11e9-9ace-0880bc8cc2e7.png) |
| ` ...(tp= 'labl', cap='===', tid='e1')...('e1', dict(tp='edit', val='====', t=0))...` | ![bad](https://user-images.githubusercontent.com/7419630/52804945-87052600-3096-11e9-9e14-4b192840abfa.png) |

Comments
- The `tid` attribute can be applied to any control displaying single-line text.
- The `tid` attribute can refer to any control that displays single-line text.
- Alignment is performed differently depending on the platform (window Manager in Win, Linux, Mac).
- One-time manual tuning may be required if the platform is unknown or modified. To do this, call the `Tuning vertical alignment for text into control pairs` command and move the controls to * text alignment* in the dialog

![tuning-va](https://user-images.githubusercontent.com/7419630/53467812-c6554e80-3a68-11e9-9230-41bf33a4cdbb.png)

### Alternatively, the attributes for labeling controls
The standard API provides attributes for attaching a control to the control/form/panel borders: 
- `sp_l`, `sp_r`, `sp_t`, `sp_b`, `sp_a` - fixed distance from the borders control to the borders of the form,
- `a_l`,` a_r`,` a_t`,`a_b` - anchors for moving control boundaries together with other control / form

The use of these standard attributes gives more flexibility, but requires excessive complexity in the description.

For simple cases, the broker provides two attributes `aid` and `a` with the following options:
- If `aid` is specified and it points to the name of an existing control/panel, all attachments refer to it.
- If `aid` is not specified, the attachments refer to the *nearest container*, i.e. to the form/panel.



| String in `a` |  *All* control        | Comment                                                    |
| :-----------: | --------------------- | ---------------------------------------------------------- |
| `--`          | Hor. Centering        | Values of `x`,`l`,`r` are ignored, the `w` is only used    |
| `\|\|`        | Ver. Centering        | Values of `y`,`t`,`b` are ignored, the `h` is only used    |

| String in `a` | *Left* side of the control                   | *Right* side of the control           |
| :-----------: | -------------------------------------------- | ------------------------------------- |
| `l>`          | Attaches to the *right* side of the form     |                                       |
| `r>`          |                                              | Ataches to the right side of the form |
| `>>`          | Attaches to the *right* side of the form     | Ataches to the right side of the form |

| String in `a` | *Top* side of the control                  | *Bottom* side of the control           |
| :-----------: | ------------------------------------------ | ---------------------------------------|
| `t.`          | Attaches to the *bottom* side of the form  |                                        |
| `b.`          |                                            | Ataches to the *left* side of the form |
| `..`          | Attaches to the *bottom* side of the form  | Ataches to the *left* side of the form |

You do not need to attach to the left and top edges because this is the default behavior.

Example. Dialog to rename a file

![rename-start](https://user-images.githubusercontent.com/7419630/52858248-ae153380-313a-11e9-811d-799399f85478.png)

should be changed in tension so

![rename-long](https://user-images.githubusercontent.com/7419630/52858289-c2593080-313a-11e9-97a9-93dad8be6898.png)

The description of its controls can be as follows
```python
ctrls=[
 ('l1', dict(tp= 'labl', y = 5, x=5, w=300, cap= ' Enter n&ew file name:' ))
, ('e1', dict(tp= 'edit', y =23, x=5, w=310 ,a= ' r>' ))
, ('l2',dict (tp='labl' ,tid='e1' ,x=315 ,w=10 ,cap='. ', a='>>' ))
, ('e2', dict(tp= 'edit', tid= 'e1', x=325, w=80, a='>>' ))
, ('ok', dict(tp= 'bttn', y =57, x=235, w=80, cap= 'OK', def_bt= '1', a='>>' ))
, ('cl', dict(tp= 'bttn', y =57, x=325, w=80, cap= 'Cancel', a='>>' ))]
```

## Form description
The mediator uses a dictionary `form` from the designer or specifier changes to set the properties of the form.

Keys of this dictionary:
- [Staff]http://wiki.freepascal.org/CudaText_API#Form_properties) names.
- A synonym of `fid` to `focused`.
- Added a `frame` for the description of the boundaries of the header and the possibility to change the size. 
This key is ignored if there is a `border`key. 
The value can be a substring:
   - `'no'` - there is no border and caption (the rest of the substring are ignored),
   - `'min-max'` - the header has buttons to minimize / maximize the shape,
   - `'full-cap'` - show title bar with height like normal Windows,
   - `'resize'` - resize available.

Automatic action
- If you have interceptor events `on_resize`, the mediator changes the settings of the border to allow you to change the size.
- If the settings allow you to change the size, the mediator considers * the original size* as * minimum* and sets (if there is no explicit `w_min '/`h_min') for the form
   - `w_min=w` 
   - `h_min=h`.
   
## Local menu support
The mediator completely eliminates the plugin from explicit calls of the regular 'menu_proc'. Instead, the plugin proposes to use the object method `DlgAg`:

`def show_menu(self, mn_content, name, where= '+h', dx=0, dy=0, repro_to_file=None)`

or module function

`def show_menu(mn_content, x, y, ag=None, repro_to_file=None)`

Here
`mn_content` - description of all menu items in a single structure (details below).
- `name` is the name of the control, next to which will be displayed the local menu.
`where`, `dx`,`dy` - refiners of the place where the menu will be displayed.
   - If `where` is omitted or specified as `+h`, the menu will appear *under`name` control.
   - If ' where 'is set to `+w`, the menu will appear *to the right* of the`name` control.
   - If ' where 'is specified as `dxdy`, the menu will appear at the point on the left side of the control on `dx`, from the top - on`dy`. This can be useful if you want to show the menu directly at the click location.
- `x`, `y` - the exact location on the screen where the menu will be displayed.
- `ag` - optional object of DlgAg type. If it is set, interceptors can change the form through it, including simply returning a description of the changes.
- `repro_to_file` - optional name of file without path (to be completed before the file in the temporary folder of the OS) where to write the sequence of calls `menu_proc` to reproduce the same menu without a mediator.

### Handle the menu
The `mn_content` parameter is a list of dictionaries describing menu items.
Dictionary keys for one menu item:

| Key name    | value Type     | what contains                                                                                 | Default     |
| :---------: | :------------: | ------------                                                                                  | :---------: |
| `cap`       | String         | Signature. May contain " & " to specify the accelerator. If it matches `-`, it is a separator.|             |
| `tag`       | Strnig         | String to be passed to the capture procedure.                                                 | `''`        |
| `cmd`       | Functio        | Procedure in the` def(ag, tag)` format, which will be called when the menu item is selected.  | `None`      |
| `sub`       | List           | list of dictionaries for submenu items.                                                       | `[]`        |
| `mark`      | List           | set label:                                                                                    | ''          |
|             |                | If the line starts with "c" (from "check"), the label is *Daw*.                               |             |
|             |                | If the string starts with "r" (from "radio"), the label *radio* is put.                       |             |
| `ch`        | `True`/`False` | Synonym for 'mark=' c ' to put *Tick*.                                                        | `False`     |
| `rd`        | `True`/`False` | Synonym for 'mark=' r ' to put *radio*.                                                       | `False`     |
| `en`        | `True`/`False` | setting *unavailable* state.                                                                  | `True`      |
| `key`       | String         |  String describing the hotkey that calls the same command as the menu item.                   | `''`        |

The result from the interceptor procedure is used (if `ag` is specified) in the same way as from all reactions to events in the mediator:
   - you can return a new state descriptor for controls / forms,
   - you can return `False` (or empty list / dictionary) to indicate `nothing has changed`,
   - you can return `None` to indicate that the dialog should be closed.

***

# Procedural method of extracting the state of the controls and forms
There are two versions of control status data and a form at each time
- *in memory*, that is the last of the given description,
- *on the screen*, that is, the one that the user sees and changes.

They can be significantly different, because between the last status update and the event interception, the user can change the text, arrange the Daw, move the carriage and focus, stretch the shape. The broker stores the state *in memory* and helps to know the state *on the screen*.

A proxy, that is, an object of type DlgAg, provides the following survey methods
```python
def focused (self, live=True) # name of the active control, None if none
def fattr (self, attr, defv=None, live=True) # One form attribute
def fattrs (self, attrs=None, live=True) # Specified (or all) form attributes
def cattr (self, name, attr, defv=None, live=True)# one attribute of one control 
def cattrs (self, name, attrs=None, live=True) # Specified (or all) attributes of one control
def val (self, name, live=True) # Val Attribute of one control
def vals (self, names=None, live=True) # Val Attribute of multiple (all) controls
```
Here
- `live` - indicates where to get the value(I): 
   - when `True` from status *on screen*,
   - if `False` from the last declarative description (*from memory*).
- 'attr' - any of the valid control/form attributes (together with the added mediator).
- `attrs` - list from `attr` (any enumeration). 
- `name` - control name from `ctrls=[('name', dict(...)),...]'.
- 'names` - list of names (any enumeration).
- `defv` - the value to be returned if there is no attribute to be queried.

## Formats of extracted values
1. Value formats *from memory*, that is, when polling' =* * * `(..., live=False)`, does not change. What was specified in the description is returned.
2. Value formats *from the screen*, that is, when polling' =* * * (..., live=True)', are given to the format that the value had in the description. For example,
   - if `val` from `memo` was set to a string, then the survey will return a string derived from the regular API,
   - if `val` in `memo` was specified by the list, the poll will return the list by processing the string from the regular API,
   - other complex values (`val`,` items`,`cols`/` columns`) are treated the same way, 
   - the Boolean value will be converted to True/False or to `1`/`0`.

***

# Implicit management options
Parameter `opts` object creation `DlgAg` can contain following options

- `negative_coords_reflect` (default False) - to replace the negative values in attributes on the difference

x - > w| / x|
y - > h- / y|
l - > w - |l|
t - > h| / t|
r - > w - |r|
b - > h- / b|

That is, consider negative values as indents from the right/bottom edge of the form.

- `form data key` is an explicit key to store the position and size of the form in the `settings\plugin history file.json`. Without this option, the key obtained from the form header by dropping the end in parentheses will be used. 

- `gen_repro_to_file` is the file name (without path) for the broadcast of the description of controls and forms in the sequence of calls `dlg_proc`. The file will be created in a folder to accommodate temporary files. The console displays the description of how to implement it, such as `exec(open(r"...\Temp\repro_ag.py", encoding="UTF-8").read ())`. 


Field `ag.opts` contains a copy of the `opts` constructor parameter. You can use it to transfer focus when you close the dialog.
   - In the default mode, the mediator will give the focus to the editor that was active when the dialog was called.
   - If `ag.opts ['on_exit_focus_to_ed']` contains a link to an open editor, then the mediator will give it focus after closing the dialog. This can be useful if the dialog opens this editor or finds an open editor by tabs.

***

# Part of the plugin
Plugin API
1. `DlgAg` - class for creating dialogs and manipulation.
```python
class DlgAg:
    # Init
    def __init__(self, ctrls, form, vals=None, fid=None, opts=None)
    def reset(self, ctrls, form, vals=None, fid=None)
    def dock(self, ag_parent=None, side='B')
    def show(self, modal=True, on_exit=None, onetime=True)
    # Update state
    def update(self, upds, retval=None)
    def hide(self, retval=None)
    def activate(self)
    # Query state
    def focused(self, live=True)
    def fattr(self, attr, defv=None, live=True)
    def fattrs(self, attrs=None, live=True)
    def cattr(self, name, attr, defv=None, live=True)
    def cattrs(self, name, attrs=None, live=True)
    def val(self, name, live=True)
    def vals(self, names=None, live=True)
    # Helpers
    def version()
    def fhandle(self)
    def chandle(self, name)
    def show_menu(self, mn_content, name, where='+h', dx=0, dy=0, repro_to_file=None)
    def gen_repro_code(self, rtf=None)
```

2. Module functions `cuda_kv_dlg`:
   - `def version ()` - module version in the format N. N. NN, for example, `0.8.02`.
   `'def show_menu (mn_content, x, y, ag=None, repro_to_file=None)` to display the local menu.
   - `CB_HIDE` - to intercept the event from the control to close the dialog.
   - `CBP_WODATA` Converter interceptor events, which deletes the parameter `data`. Can be useful to display the local menu.
   - `def dlg_tuning_valigns()` to call the dialog to adjust the alignment.

CudaText Commands
1. `plugin`: Tuning vertical alignment for text into control pairs - command to open a dialog where you can adjust the vertical alignment of controls by their texts.

Tests / demos
1. `Cuda_kv_dlg/tests/test_dlg_ag.py` the described class `TestDlgAg`, every method which is a test for the API module.


***

# Specific
1. The change descriptor that is generated in response to an event can be 
   - dictionary of the form `dict (ctrls=[], form={}, vals={}, fid='...')`,
   - list of such dictionaries `[dict (ctrls=[], ...), dict (ctrls=[], ...),...]`, which are applied sequentially.
   - The list can be useful if the reaction to the event is divided into several stages, and each stage forms its own changes.

2. In the creation and modification descriptors, the `ctrls` branch can be in one of two forms 
   - as a list of pairs (name, properties): `[(name1, dict(...)), (name2, dict(...)),...]`,
   - as a dictionary of {name:property}: `a dict(name1=dict(...), name2=dict (...),...)`.
   - Starting with Python 3.7, these descriptions match. And in previous versions they are different, because the sequence of keys in dictionaries does not coincide with the sequence of their declarations. In the dialogue that leads to a different alignment assignments of the default `tab_order`, ie changes the order of navigation between controls with Tab.
   - Since `tab_order` is already assigned and does not change in reactions to events, any of the forms can be used.

3. If you specify the control value twice:
    the value of `vals` block `ctrls`. 

4. Double specifying which control to give focus to: 
    parameter `fid` block key `fid` in `form`.

5. After changing the dimensions of the shape at the start the facilitator calls the interceptor events `on_resize`, if it is set.

6. 'CB_HIDE' - ready control event interceptor that closes the dialog. It is convenient to assign it to the `on`/`on_change` attribute of the `Cancel`/`Close` buttons to avoid writing `lambda ag, name,data= None`.

7. After closing the dialog,the `(name, vals)=ag pair is returned.show`) ' describing the *reason* for closing and the last values in the controls. There are four ways to close the dialog.

| Close method                          | Return `name`                                       |
| ------------------------------------- | --------------------------------------------------- |
| `Esc`                                 | `None`                                              |
| Return `None` from any interceptor    | Name of the last control that intercepted the event |
| Call `ag.hide (retval)`               | `retval`                                            |
| Call `ag.update (None, retval)`       | `retval`                                            |

   - If the dialog needs to be closed in response to the control event, it is enough to return `None`. The name of this control will be returned automatically.
   - If the dialog needs to be closed in response to a form/menu event, it is advisable to use explicit `ag.hide` / `ag.update` to avoid ambiguity in the return value.

8. The mediator adds a form event `on_exit`. His hook is not in the specifier of the form, and the parameter `on_exit` method `DlgAg().show ()`. From this interceptor, you can query the States of controls/forms, but you cannot change them because the form is no longer displayed.

9. The mediator adds * redundant * attributes to calculate the control position. Priorities:
   - `tid` will block `y`,
   - pair `x`, `w` will block `r`,
   - a pair of `y`, `h` block a `b`.

10. You can describe the dialogue completely re-through method `ag.reset ()`, to which pass the same parameters as in the constructor `DlgAg ()`.

11. After calling `ag.show ()` normally frees memory, so it cannot be called again. But there is a `onetime` parameter regulating this:
```python
ag.show(onetime=False)
ag.show()
```

12. When intercepting `on_key_down`/`on_key_up` events, the following parameters are passed to the `def f_callback(ag, key=-1, data=")` interceptor
   - `key` - code of pressed / pressed key (see `cudatext_keys`),
   - `data` - the state of the`Shift`/`Ctrl`/`Alt`/` Meta` modifier keys via the presence of the characters  `s`  /  `c`  /  `a`  /  `m`  (in this sequence). 

13. You can generate a repro file using the `ag` `method.gen_repro_code (fn=None)`.
   - If you call it without parameters, the name from the constructor parameter `opts`, i.e. `opts['gen_repro_to_file']`will be used. If such a name is not specified, the generation will not take place.
   - You can specify an explicit file name (without a path).
   - You can pass `True` and the name will be used `repro_dlg_proc.py`.
   - In all cases, the previous contents of the repro file will be lost.

14. Methods `ag.fhandle ()` and `ag.сhandle(name)` provide access to neskoromnyi the directions on the form/control that can come in handy to call the other functions from the standard API except `dlg_proc` and `menu_proc`: `statusbar_proc`, `listbox_proc`, `tree_proc`, etc.

