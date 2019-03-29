Content

# General scheme
Here's how you can use agent (wrapper) to show a dialog and react to events in it.

1. Create an object of DlgAg, including functions for event handling, then call its method `show()`. In most cases, this is enough.
```python
DlgAg(ctrls=...   # Description of all controls: [(name: dict(...)),...].
                  # Attributes to show, event handlers of controls.
     , form=...   # Dictionary of attributes of the form.
                  # Event handlers of the form.
    [, vals=...]  # Dictionary with initial values of controls.
                  # Alternative way to set 'val' attributes.
    [, fid=...]   # The name of the control for initial focus.
                  # Alternative way to set form attribute 'fid'.
     ).show()
```
Alternative descriptors `vals` and `fid` have been added for convenience - they will most often need to be changed later, 
and *change declarations* have the same format as *creation declaration*. 

2. Create a function for event handling. 

These can be either functions outside of classes or methods of a class.
```python
def c_callback (ag, name, data=") # for events of controls
def f_callback (ag, key=-1, data=") # for form events
def m_callback (ag, tag) # for menu events
class Smth:
    def c_callback (self, ag, name, data=") # for events of controls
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
        ag.show_menu(name, [..., dict(cmd=self.m_callback,...),...])
smth = Smth()
DlgAg (ctrls=[(name, dict(..., on_change=smth.c_callback, on_menu=smth.on_menu,...))]
     , form= dict(..., on_resize=smth.f_callback,...)
     ).show()
```

3. If you need to change the state of controls and forms.
Inside the agent methods, you can use parameter `ag` (an object of type `DlgAg`) to get *details about states* of controls and form.
You can then close the dialog (return `None`), not changing anything (return `[]`) or 
to describe the desired change through the return of the dictionary `dict(ctrls=..., form=..., vals=..., fid=...) ` (all keys are optional).

4. From the call `(name,vals)=ag.show()` you can get information about which last control reacted to events 
(for example, the last button pressed) and can get the last values of controls.

***
# Declarative descriptions
Declarative description is used in the constructor
```python
DlgAg (ctrls=[('name', dict(...)),...], form=dict(...))
```
Each control must have a unique name. All names must be different.
Except these limitations, descriptions are completely free in form. If the key does not refer to some control/form property, it is skipped.

Another declarative description is used in event handlers to change controls/form: via an explicit `ag.update()` or via returning a dict:
```python
def my_callback(ag, name, data="):
    ag.update (ctrls=[('name', dict(...)),...], form=dict(...))
    return dict(ctrls=[('name', dict(...)),...], form=dict(...))
```
There is an additional restriction for descriptions inside handlers - you can refer only to existing controls. 
References to new controls lead to errors. Control type changes are ignored.

## Description of one control
It's always a pair like `('name', dict(...))` from a unique name and attribute dictionary.

### The names of the attributes of the control 
The following attribute names are expected:
- [Properties](http://wiki.freepascal.org/CudaText_API#Control_properties) and [events](http://wiki.freepascal.org/CudaText_API#Control_events) from CudaText API.
- Additional keys from the agent:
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
      - `def_bt=1` instead of `ex0=1` for `button`,
      - `min_max_inc='0.8.2'` instead of `ex0=0, ex1=8, ex2=2` for `spinedit`,
      - `url='...'` instead of `ex0='...'` for `linklabel`,
      - `grid=1` instead of `ex0=1` for `listview`,
      - `at_bottom=1` instead of `ex0=1` for `tabs`,
      - `ralign=1` instead of `ex0=1` for `label` (or `cap='>...'`),
      - `ro_mono_brd='1.0.1'` instead of `ex0=1, ex1=0, ex2=1` for `edit` and `memo`,
   - generic replacement: 
      - `on` instead of `on_select` for `listview` and `treeview`, 
      - `on` instead of `on_click` for `linklabel`, 
      - `on` instead of `on_change` for others, 
   - compression of similar properties: 
      - `sp_lr=2` instead of `sp_l=2, sp_r=2`, 
      - `sp_lrt=2` instead of `sp_l=2, sp_r=2, sp_t=2`, 
      - `sp_lrb=2` instead of `sp_l=2, sp_r=2, sp_b=2`.
      
### Control attribute values
1. If a value of numeric or logical type is expected, the agent does not change anything.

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
   - `val` for `memo` can be specified as a list of strings (can contain `'\t'`).
   - `val` for `chgp`/`checkgroup` can be specified as a list of `'0'`/`'1'` or `False`/`True`.
   - `val` for `clbx` /`checklistbox` and `clvw` / `checklistview` can be specified as `(7,['0','1',...])`: 
   the first element of the pair indicates the index of the selected element, the second - the list of checkmarks.
   - `items` for `livw` / `listview` and `clvw` / `checklistview` can be specified as 
      - ([(name, width),...], [[cell,...], [cell,...],...]) 
      - the first element of the pair contains names and widths of columns
      - in the second - values of cells on lines.
   - `cols` / `columns` for `livw` / `listview` and `clvw` / `checklistview` can be specified as a list of dictionaries with keys

| Key name  | Value Type        | Contains            | Default   |
| --------- | ----------------- | ------------------- | --------- |
| `nm`      | str               | Column name         |           |
| `wd`      | int               | Column width        |           |
| `mi`      | int               | Minimal width       | 0         |
| `ma`      | int               | Maximal width       | 0         |
| `al`      | 'L', 'R', 'C'     | Alignment           | 'L'       |
| `au`      | True/False        | Auto width          | False     |
| `vi`      | True/False        | Visibility          | True      |

4. The reduction of named constants for values:
   - `ALI_CL`=`ALIGN_CLIENT`,
   - `ALI_LF`=`ALIGN_LEFT`,
   - `ALI_RT`=`ALIGN_RIGHT`,
   - `ALI_TP`=`ALIGN_TOP`,
   - `ALI_BT`=`ALIGN_BOTTOM`.

### Event handlers
In the usual API, all handlers have [such form](http://wiki.freepascal.org/CudaText_API#Callbacks):
```python
def my (id_dlg, id_ctl, data="):...         #function
class MyClass:
  def my (self, id_dlg, id_ctl, data="):... #method
```
Such handlers cannot be used in agent.
You need to declare handlers separately for controls, for the form and for menus.
1. For [event controls](http://wiki.freepascal.org/CudaText_API#Control_events), you need to use the format 
```python
def my (ag, name, data="):...         #function
class MyClass:
  def my (self, ag, name, data="):... #method
```
Here:
- `name`: unique name of the control that handles the event,
- `ag`: agent object,
- `data`: additional information for some events, e.g. pressed keys for `on_mouse_down`.

2. For [form events](http://wiki.freepascal.org/CudaText_API#Form_events), you need to use the format
```python
def my (ag, data="):...         #function
class MyClass:
  def my (self, ag, data="):...	#method
```

3. For menu events, you need to use the format
```python
def my (ag, tag):...             #function
class MyClass:
  def my (self, ag, tag):...	    #method
```

### Position calculation
1. New attributes `r`, `b` together with the standard attributes `x`, `w`, `y`, `h` allow you the flexibility to specify the position of controls. For example
   - by `r` and `x` - `w` is calculated.
   - by `r` and `w` - `x` is calculated.
   - by `b` and `y` - `h` is calculated.
   - by `b` and `h` - `y` is calculated.

2. You can configure the agent (via the `negative_coords_reflect` key in the `opts` parameter of constructor) so 
   that negative values of the `x`, `y`, `r`, `b` attributes are treated as indents from the *opposite* border of the form or other parent container. For example, 
   - in `ctrls=[('...', dict(x=-100,r=-10))],form=dict(w=400)` - calculated `x` and `r`, 
   so it will be `..., dict(x=300,r=390),...`,
   - in `ctrls=[('...', dict(y=-40,b=-5))],form=dict(h=300)` - calculated `y` and `b`, 
   so it will be `..., dict(y=260,b=295)...`.

3. Some controls have a *native* (for the OS) height. For them, don't set the attribute `h`, it will be calculated by agent. This applies to 
   - `bttn` / `button`, `chbt` / `checkbutton`,
   - `edit`, `sped` / `spinedit`,
   - `chck` / `check`, `rdio` / `radio`.

4. The following controls cannot change height, but will use *native* height instead
   - `labl` / `label`, `lilb` / `linklabel`,
   - `cmbx` / `combo`, `cmbr` / `combo_ro`.

5. The `tid` attribute indicates the name of another control. 
   The vertical position of the control with the `tid` attribute is selected so that the *text* (not the border!) was on the same level as the text of the referred control. 
   It is assumed that both controls have *native* heights, that is, they are not explicitly set. For example

| Description    | Dialog      |
| -------------- | ----------- |
| ` ...(tp= 'labl', cap='===', y=0)...(tp= 'edit', val='====', y=0)...` | ![bad](https://user-images.githubusercontent.com/7419630/52805020-b4ea6a80-3096-11e9-9ace-0880bc8cc2e7.png) |
| ` ...(tp= 'labl', cap='===', tid='e1')...('e1', dict(tp='edit', val='====', t=0))...` | ![bad](https://user-images.githubusercontent.com/7419630/52804945-87052600-3096-11e9-9e14-4b192840abfa.png) |

Comments
- The `tid` attribute can be applied to any control displaying single-line text.
- The `tid` attribute can refer to any control that displays single-line text.
- Alignment is performed differently depending on the platform (window manager, Win, Linux, macOS).
- One-time manual tuning may be required if the platform is unknown to agent. 
To do this, call the `Adjust vertical alignment of control pairs by text` command, and adjust the controls in the dialog.

![tuning-va](https://user-images.githubusercontent.com/7419630/53467812-c6554e80-3a68-11e9-9230-41bf33a4cdbb.png)

### Alternatively, the attributes for labeling controls
The standard API provides attributes for attaching a control to the control/form/panel borders: 
- `sp_l`, `sp_r`, `sp_t`, `sp_b`, `sp_a` - fixed distance from the borders control to the borders of the form,
- `a_l`,` a_r`,` a_t`,`a_b` - anchors for moving control boundaries together with other control / form

The use of these standard attributes gives more flexibility, but requires excessive complexity in the description.

For simple cases, the agent provides two attributes `aid` and `a` with the following options:
- If `aid` is specified and it points to the name of an existing control/panel, all attachments refer to it.
- If `aid` is not specified, the attachments refer to the *nearest container*, i.e. to the form/panel.

| String in `a` |  *Whole* control      | Comment                                                     |
| :-----------: | --------------------- | ----------------------------------------------------------- |
| `--`          | Hor. Centering        | Values of `x`,`l`,`r` are ignored, the `w` is only used     |
| `\|\|`        | Ver. Centering        | Values of `y`,`t`,`b` are ignored, the `h` is only used     |

Если у контрола задано свойство `au`/`autosize` как `True`, то для центрирования не нужны даже `w`/`h`, 
так они будут вычисленны автоматически. 

| String in `a` | Control *left* edge                        | Control *right* edge                   |
| :-----------: | ------------------------------------------ | -------------------------------------- |
| `l>`          | Attaches to the *right* edge of the form   |                                        |
| `r>`          |                                            | Ataches to the right edge of the form  |
| `>>`          | Attaches to the *right* edge of the form   | Ataches to the right edge of the form  |

| String in `a` | Control *top* edge                         | Control *bottom* edge                  |
| :-----------: | ------------------------------------------ | ---------------------------------------|
| `t.`          | Attaches to the *bottom* edge of the form  |                                        |
| `b.`          |                                            | Ataches to the *left* edge of the form |
| `..`          | Attaches to the *bottom* edge of the form  | Ataches to the *left* edge of the form |

You do not need to attach to the left and top edges because this is the default behavior.

Example. Dialog to rename a file

![rename-start](https://user-images.githubusercontent.com/7419630/52858248-ae153380-313a-11e9-811d-799399f85478.png)

should be changed in tension so

![rename-long](https://user-images.githubusercontent.com/7419630/52858289-c2593080-313a-11e9-97a9-93dad8be6898.png)

The description of its controls can be as follows
```python
ctrls=[
 ('l1',dict(tp='labl' ,y  = 5   ,x=  5 ,w=300 ,cap='Enter n&ew file name:'))
,('e1',dict(tp='edit' ,y  =23   ,x=  5 ,w=310                     ,a='r>' ))
,('l2',dict(tp='labl' ,tid='e1' ,x=315 ,w=10  ,cap='. '           ,a='>>' ))
,('e2',dict(tp='edit' ,tid='e1' ,x=325 ,w=80                      ,a='>>' ))
,('ok',dict(tp='bttn' ,y  =57   ,x=235 ,w=80  ,cap='OK',def_bt='1',a='>>' ))
,('cl',dict(tp='bttn' ,y  =57   ,x=325 ,w=80  ,cap='Cancel'       ,a='>>' ))]
```

## Form description
The agent uses a dictionary `form` from the designer or specifier changes to set the properties of the form.

Keys of this dictionary:
- [Core](http://wiki.freepascal.org/CudaText_API#Form_properties) form properties.
- `fid` as synonym to `focused`.
- Added a `frame` for the description of the boundaries of the header and the possibility to change the size. 
This key is ignored if there is a `border`key. 
The value can have substrings:
   - `'no'` - there is no border and caption (others substring are ignored),
   - `'min-max'` - the header has buttons to minimize / maximize the form,
   - `'full-cap'` - show title bar with height like normal Windows,
   - `'resize'` - resize available.

Automatic action
- If you have event handler `on_resize`, the agent changes the settings of the border to allow resizing.
- If the settings allow resizing, the agent considers *the original sizes* as *minimum* and sets (if there is no explicit `w_min`/`h_min`) for the form
   - `w_min=w` 
   - `h_min=h`.
   
## Local menu support
The agent completely eliminates the plugin from explicit calls of the core `menu_proc`. 
Instead, the plugin proposes to use `DlgAg` method

`def show_menu(self, mn_content, name, where='+h', dx=0, dy=0, repro_to_file=None)`

or module function

`def show_menu(mn_content, x, y, ag=None, repro_to_file=None)`

Here
- `mn_content` - description of all menu items in a single structure (details below).
- `name` - the name of the control, near to which will be displayed the local menu.
- `where`, `dx`,`dy` - qualifiers of the place where the menu will be displayed.
   - If `where` is omitted or specified as `+h`, the menu will appear *under* of the `name` control.
   - If `where` is set to `+w`, the menu will appear *at right* of the `name` control.
   - If `where` is specified as `dxdy`, the menu will appear at the point on the left side of the control on `dx`, from the top - on `dy`. 
   This can be useful if you want to show the menu nearly at the click location.
- `x`, `y` - the exact location on the screen where the menu will be displayed.
- `ag` - optional object of DlgAg type. If it is set, handler can change the form through it, including simply returning a description of the changes.
- `repro_to_file` - optional name of file without path (to be completed as the file in the OS temporary folder) 
   where to write the sequence of calls `menu_proc` to reproduce the same menu without a agent.

### Menu description
The `mn_content` parameter is a list of menu item dictionaries.
Dictionary keys for one menu item:

| Key name    | value Type     | what contains                                                                                | Default     |
| :---------: | :------------: | ------------                                                                                 | :---------: |
| `cap`       | String         | Caption. May contain "&" to specify the accelerator. If it is `-`, it is a separator.        |             |
| `tag`       | Strnig         | String to be passed to the handler.                                                          | `''`        |
| `cmd`       | Function       | Handler ` def(ag, tag)`, which will be called when the menu item is selected.                | `None`      |
| `sub`       | List           | List of dictionaries for submenu items.                                                      | `[]`        |
| `mark`      | Strnig         | Set mark:                                                                                    | ''          |
|             |                | - If the line starts with "c" (from "check"), *checkmark* is setted.                         |             |
|             |                | - If the string starts with "r" (from "radio"), *radiomark* is setted.                       |             |
| `ch`        | `True`/`False` | Synonym for `mark='c'` to set *checkmark*.                                                   | `False`     |
| `rd`        | `True`/`False` | Synonym for `mark='r'` to set *radiomark*.                                                   | `False`     |
| `en`        | `True`/`False` | Set *unavailable* state.                                                                     | `True`      |
| `key`       | String         | String describing the hotkey that calls the same command as the menu item.                   | `''`        |

The menu handler result is used (if `ag` is specified) in the same way as from all event handlers in the agent:
   - you can return a new state descriptor for controls/forms,
   - you can return `False` (or empty list) to indicate `nothing has changed`,
   - you can return `None` to indicate that the dialog should be closed.

***

# Procedural method of extracting the state of the controls and forms
There are two versions of control/form state data at each time
- *in memory*, that is the last of the given description,
- *on the screen*, that is, the one that the user sees and changes.

They can be significantly different, because between the last state update and the event handling, 
the user can change the text or checkmark, move the carets and focus, stretch the shape and so on. 
The agent stores the state *in memory* and helps to know the state *on the screen*.

Agent, that is, an object of type DlgAg, provides the following survey methods
```python
def focused(self, live=True)                     # Name of the active control, None if no one
def fattr(self, attr, defv=None, live=True)      # One form attribute
def fattrs(self, attrs=None, live=True)          # Specified (or all) form attributes
def cattr(self, name, attr, defv=None, live=True)# One attribute of named control 
def cattrs(self, name, attrs=None, live=True)    # Specified (or all) attributes of named control
def val(self, name, live=True)                   # Val attribute of named control
def vals(self, names=None, live=True)            # Val attributes of named (all) controls
```
Here
- `live` - indicates where to get the value(s): 
   - if `True` from *screen* state,
   - if `False` from *memory* (the last declarative description).
- `attr` - any of the valid control/form attribute.
- `attrs` - list of `attr` (as any sequence). 
- `name` - control name from `ctrls=[('name', dict(...)),...]'`.
- `names` - list of names (as any sequence).
- `defv` - the value to be returned if there is no asked attribute.

## Formats of extracted values
1. Value formats *from memory*, that is, when polling `=***(..., live=False)`, does not change. What was specified in the description is returned.
2. Value formats *from the screen*, that is, when polling `=***(..., live=True)`, are given to the format that the value had in the description. For example,
   - if `val` from `memo` was set to a string, then the survey will return a string derived from the core API,
   - if `val` in `memo` was specified by the list, the poll will return the list by processing the string from the core API,
   - other complex values (`val`,` items`,`cols`/` columns`) are treated the same way, 
   - the boolean value will be converted to `True`/`False` or to `'1'`/`'0'`.

***

# Implicit management options
Parameter `opts` object creation `DlgAg` can contain following options

- `negative_coords_reflect` (default `False`) - to replace the negative values of control position attributes (`w`/`h` - form sizes):
```
x -> w - |x|
y -> h - |y|
l -> w - |l|
t -> h - |t|
r -> w - |r|
b -> h - |b|
```

That is, consider negative values as indents from the right/bottom edge of the form.

- `'store_col_widths'` - указание для посредника списка имен тех контролов, 
   для которых нужно сохранять и восстанавливать ширины колонок.

- `'auto_stretch_col'` - указание для посредника: менять ширину одной из колонок в нескольких контролах так, 
   чтобы при изменении ширины контрола колонки занимали его полностью. 
   Задается в виде словаря {имя-контрола: номер-колонки}.

- `'auto_start_col_width_on_min'` - указание для посредника списка имен тех контролов, 
   у которых нужно при достижении минимальной ширины восстанавливать ширины колонок, как они заданы в стартовом описании.

- `form data key` is an explicit key to store the position and size of the form in the `settings\plugin history.json`. 
   Without this option, the key obtained from the form header by dropping the end in parentheses will be used. 

- `gen_repro_to_file` is the file name (without path) for the trnslate of the description of controls and forms in the sequence of calls `dlg_proc`. 
   The file will be created in a folder for temporary files. 
   The console displays the description of how to execute it, such as `exec(open(r"...\Temp\repro_ag.py", encoding="UTF-8").read())`. 


Field `ag.opts` contains a copy of the `opts` constructor parameter. You can use it to transfer focus when you close the dialog.
   - By default, the agent will give the focus to the editor that was active when the dialog was called.
   - If `ag.opts['on_exit_focus_to_ed']` contains a handle to an open editor, then the agent will give it focus after closing the dialog. 
   This can be useful if the dialog opens this editor or finds an open editor by tabs.

***

# Plugin parts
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

2. Functions of `cuda_kv_dlg` module:
   - `def version ()` - module version in the format N.N.NN, for example, `0.8.02`.
   - `def show_menu (mn_content, x, y, ag=None, repro_to_file=None)` - to display the local menu.
   - `CB_HIDE` - control event handler to close dialog.
   - `CBP_WODATA` - handler converter, which allow to skip parameter `data`. Can be useful to display the local menu.
   - `def dlg_tuning_valigns()` - to call the dialog to adjust the control alignment by texts.

CudaText Commands
1. `plugin: Tuning vertical alignment for text into control pairs` - command to open a dialog where you can adjust the vertical alignment of controls by their texts.

Tests/demos
1. `cuda_kv_dlg/tests/test_dlg_ag.py` - class `TestDlgAg`, every method which is a test for the module API.


***

# Specific
1. The change descriptor that is generated in event handler can be 
   - as a dictionary of the form `dict(ctrls=[], form={}, vals={}, fid='...')`,
   - as a list of such dictionaries `[dict(ctrls=[], ...), dict(ctrls=[], ...),...]`, which are applied sequentially.
   - The list can be useful if the event handler is divided into several stages, and each stage generates its own changes.

2. In the creation and modification descriptors, the `ctrls` branch can be in one of two forms 
   - as a list of pairs (name, properties): `[(name1, dict(...)), (name2, dict(...)),...]`,
   - as a dictionary of {name:property}: `dict(name1=dict(...), name2=dict(...),...)`.
   - Starting with Python 3.7, these descriptions are same. 
   In previous versions they are different, because the sequence of keys in dictionaries does not coincide with the sequence of their declarations. 
   In the dialog that leads to a different alignment assignments of the default `tab_order`, ie changes the order of navigation between controls with Tab.
   - Since `tab_order` is already assigned and does not change in reactions to events, any of the forms can be used.

3. If you specify the control value twice:
    - the value from `vals` overlaps value from `ctrls`. 

4. If you specify the focused control twice:
    - parameter `fid` overlaps key `fid` in `form`.

5. After changing of form sizes at the start the agent calls the event handler `on_resize`, if it is.

6. `CB_HIDE` - ready control event handler that closes the dialog. 
   It is convenient to assign it to the `on`/`on_change` attribute of the `Cancel`/`Close` buttons to avoid writing `lambda ag,name,data='':None`.

7. After closing the dialog, pair is retured `(name,vals)=ag.show()` describing the *reason* for closing and the last control values. 
There are four ways to close the dialog.

| Close method                         | Return `name`                     |
| ------------------------------------ | --------------------------------- |
| User pushes `Esc`                    | `None`                            |
| Return `None` from any handler       | Name of the last handled control  |
| Call `ag.hide(retval)`               | `retval`                          |
| Call `ag.update(None, retval)`       | `retval`                          |

   - If the dialog needs to be closed in a control handler, it is enough to return `None`. The name of this control will be returned automatically.
   - If the dialog needs to be closed in a form/menu handler, it is advisable to use explicit `ag.hide`/`ag.update` to avoid ambiguity in the return value.

8. The agent adds a form event `on_exit`. 
A handler is not in the description of the form, and the parameter `on_exit` method `DlgAg().show()`. 
From this handler, you can query controls/forms states, but you cannot change them because the form is no longer displayed.

9. The agent adds *redundant* attributes to calculate the control position. Priorities:
   - `tid` overlaps `y`,
   - pair `x`, `w` overlaps `r`,
   - pair `y`, `h` overlaps `b`.

10. You can describe the dialog completely re-through method `ag.reset()`, to which pass the same parameters as in the constructor `DlgAg()`.

11. After calling `ag.show()` normally frees memory, so it cannot be called again. But there is a `onetime` parameter regulating this:
```python
ag.show(onetime=False)
ag.show()
```

12. When handling `on_key_down`/`on_key_up` events, the following parameters are passed to the `def f_callback(ag, key=-1, data='')`
   - `key` - code of pressed/unpressed key (see `cudatext_keys.py`),
   - `data` - the state of the `Shift`/`Ctrl`/`Alt`/`Meta` modifiers via the presence of the characters  `s`/`c`/`a`/`m` (in this sequence).

13. You can generate a repro-file using the method `ag.gen_repro_code(fn=None)`.
   - If you call it without parameters, the name from the constructor parameter `opts`, i.e. `opts['gen_repro_to_file']` will be used. 
   If such a name is not specified, the generation will not take place.
   - You can specify an explicit file name (without a path).
   - You can pass `True` and `repro_dlg_proc.py` will be used.
   - In all cases, the previous contents of the repro-file will be lost.

14. Methods `ag.fhandle ()` and `ag.сhandle(name)` provide access to lowlevel handles of the form/control 
that can use to call the other functions from the standard API: `statusbar_proc`, `listbox_proc`, `tree_proc`, etc.

15. Посредник предоставляе сокращения-синонимы для атрибутов: 
   `tp`/`type`, `cols`/`columns`, `au`/`autosize`, `ali`/`align`, `sto`/`tab_stop`, `tor`/`tab_order`.
   В опросах `ag.cattr(name, attr)` и `ag.cattrs(name, attrs)` можно применять их свободно.
   Только при запросе всех атрибутов одного контрола `ag.cattrs(name)` в возвращаемом словаре этих сокращений не будет - там будут полные имена.

16. Атрибут `au`/`autosize` имеет разные умолчания 
   - в штатном API это `True`,
   - у посредника это `False`.

17. Посредник поддерживает применение атрибута `props`, который в штатном API объявлен *deprecated*. 

18. При перехвате некоторых событий (`on_resize`) нельзя закрывать форму. 
   Попытки вернуть из перехвата `None` или вызвать `ag.hide()`/`ag.update(None)` игнорируются.