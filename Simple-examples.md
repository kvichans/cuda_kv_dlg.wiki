# Example 1.
Purposes: 
- Use dialog to edit a string.
- Demo of settings for alignment of label and editor *into single line*.
- Demo of reaction to user actions:
   - focus moving, 
   - text changing, 
   - caret moving. 

Used controls: `label`, `edit`, `button`

Used keys/values/methods: `tid`, `>`, `def_bttn`, `on`, `update`, `on_exit`, `cattr`, `cval`, `fid`.

Code of example:
```python
from cuda_kv_dlg import *
if __name__ == '__main__' :
    def test_1_dlg_ag(self):
        val4edit    = 'Edit me'    # String to edit with dialog
        print('old val4edit=',val4edit)
        def do_acts(ag, name, data=''):
            if name=='b1':
                return    dict(ctrls=[('b1', dict(cap='Renamed'))]
                              ,fid='b2')
            if name=='b2':
                x = ag.cattr('b2', 'x')
                w = ag.cattr('b2', 'w')
                ag.update(dict(ctrls=[('b2', dict(x=x+20, w=w-40))]
                              ,fid='b3'))
                return []
            if name=='b3':
                app.msg_box('Ask something', app.MB_OKCANCEL)
                return None # Close dlg
            return []
        def do_exit(ag):
            nonlocal val4edit
            val4edit = ag.cval('e1')
        DlgAg(
            ctrls=[0
   ,('b1',dict(tp='bttn',cap='Re&name me' ,x=0  ,y=  0      ,w=200  ,on=do_acts))
   ,('l1',dict(tp='labl',cap='>he&re'     ,x=0  ,tid='e1'   ,w= 50))
   ,('e1',dict(tp='edit',val=val4edit     ,x=50 ,t= 30      ,w=150))
   ,('b2',dict(tp='bttn',cap='Sh&ort me'  ,x=0  ,y= 60      ,w=200  ,on=do_acts))
   ,('b3',dict(tp='bttn',cap='A&sk,Close' ,x=0  ,y= 90      ,w=200  ,on=do_acts))
   ,('cl',dict(tp='bttn',cap='Close'      ,x=0  ,y=120      ,w=200  ,on=CB_HIDE   ,def_bttn=1))
   ][1:]
        ,   form=dict(cap='Try1'                  ,h=150,w=200)
        ,   fid='e1'
        ).show(do_exit)
        print('new val4edit=',val4edit)
```
Initial look

![default](https://user-images.githubusercontent.com/7419630/52783796-0d544480-3064-11e9-8e13-3d482743f784.png)

After click on "Rename me"

![default](https://user-images.githubusercontent.com/7419630/52808506-18789600-309f-11e9-8ff2-fafac1089f5d.png)

After click on "Short me"

![default](https://user-images.githubusercontent.com/7419630/52808575-45c54400-309f-11e9-8e2f-43424ec123ec.png)

Notes:
1. Put focus on editor on dialog show: `fid='e1'` in DlgAg constructor.
2. *Default buttton*: `def_bttn=1` in controls listing.
3. Auto alignment of label `here` and text `Edit me`: 
   - editor `e1` instead of `y` has attr `t`,
   - label `l1` instead of `y` has attr `tid`, which refers to `e1`.
4. Handling of event: `on` for buttons instead of `on_change`.
5. Two ways to update dialog in the event reaction (description structure don't depend on the way):
   - call `ag.update` with changes description (see `name=='b2'`),
   - return descriptions of changes (see `name=='b1'`).

***

# Example 2. Local menu.
Purposes: 
- Use the wrapper to show local menu and to react on its choices

Example code
```python
from cuda_kv_dlg import *
if __name__ == '__main__' :
    def test_ag_menu():
        chk     = True
        act_rd  = 'mr2'
        def wnen_menu(ag, tag):
            nonlocal chk, act_rd
            chk     = not chk   if tag in ('mc1','mc3')         else chk
            act_rd  = tag       if tag in ('mr1','mr2','mr3')   else act_rd
            print('wnen_menu: tag=',tag)
            return None if tag=='m1' else []
        def do_menu(ag, name, data=''):
            mn_its = [0
    ,dict(cap='&Close dialog'   , tag='m1'  , cmd=wnen_menu)
    ,dict(cap='&Cmd un'         , tag='m2'  , cmd=wnen_menu             , en=False)
    ,dict(cap='-')
    ,dict(cap='&Check/mark'     , tag='mc1' , cmd=wnen_menu, mark=('c' if chk else ''))           
    ,dict(cap='&Check/mark un'  , tag='mc2'                , mark='c'   , en=False)           
    ,dict(cap='&Check/ch'       , tag='mc3' , cmd=wnen_menu, ch=chk)           
    ,dict(cap='&Check/ch un'    , tag='mc4'                , ch=True    , en=False)           
    ,dict(cap='-')
    ,dict(cap='Radio group'                                             , en=False)
    ,dict(cap='&mr1: Select me' , tag='mr1' , cmd=wnen_menu, mark=('r' if act_rd=='mr1' else ''))
    ,dict(cap='&mr2: Select me' , tag='mr2' , cmd=wnen_menu, rd=(act_rd=='mr2'))
    ,dict(cap='&mr3: Select me' , tag='mr3'                             , en=False)
    ,dict(cap='-')
    ,dict(cap='&Sub', sub=
        [0
    ,dict(cap='Sub &1'          , tag='s1'  , cmd=wnen_menu)
    ,dict(cap='-')
    ,dict(cap='Sub &2'          , tag='s2'  , cmd=wnen_menu)
        ][1:])
                    ][1:]
            where, dx, dy   = ('dxdy', 7+data['x'], 7+data['y']) \
                                if type(data)==dict else \
                              ('+h', 0, 0)
            return ag.show_menu(mn_its
                , name, where, dx, dy
                , repro_to_file='test_ag_menu.py' if where=='dxdy' else ''
            )
        DlgAg(
            ctrls=[0
                ,('b1',dict(tp='bttn'  ,x=0,y=  0  ,w=200           ,cap='RightClick me'
                    ,on_menu=do_menu))
                ,('m1',dict(tp='memo'  ,x=0,y= 30  ,w=200   ,h=100  ,val='RightClick \nanywhere \ninside me'
                    ,on_mouse_down=lambda ag, name, data='':
                        do_menu(ag, name, data) if 1==data['btn'] else 0))
                  ][1:]
        ,   form=dict(cap='Demo "menu"'             ,w=200  ,h=130)
        ,   fid='b1'    # Start focus
        ).show()
```
Initial dialog look

![image](https://user-images.githubusercontent.com/7419630/53249580-79205800-36c9-11e9-9fb2-f0bfc974f282.png)

If user presses right button, or hotkey ![image](https://user-images.githubusercontent.com/7419630/53251621-239a7a00-36ce-11e9-9eea-674eeedc1c2d.png) or `Shift+F10`, the local menu shows below the button

![image](https://user-images.githubusercontent.com/7419630/53251181-1e88fb00-36cd-11e9-824a-24cbbdcf5673.png)

If user presses right button inside the multi-line editor, the same menu shows a little righter/lower than cursor

![image](https://user-images.githubusercontent.com/7419630/53251215-352f5200-36cd-11e9-9051-9f6b6478f2cb.png)

Continuation
- If user chooses 1st menu item, dialog closes.
- If user chooses the item `Check/mark` or `Check/ch`, the menu checkmark toggles, on next dialog show.
- If user chooses one of the items `mr1: Select me` or `mr2: Select me`, the menu radio-checkmark will be near this item.
- On showing local menu over the editor, the repro-code is made, which uses only usual calls `menu_proc`.

Notes:
1. Function `do_menu` is called twice:
   - For the button - by event `on_menu`. Wrapper knows that menu must be shown below the control.
   - For the editor - menu must show near cursor. So the `on_mouse_down` is handled, in param `data` we have info about the button (`if 1==data['btn']`) and cursor pos (`data['x']` and `data['y']`). This info is used in `do_menu`, to make `where, dx, dy` for wrapper.

2. Dialog is closed on choosing 1st menu item, because function `wnen_menu` returns `None`.

3. Items `Check/mark` and `Check/ch` look and act similar. The difference is in the way to set the checkmark. You can use both ways. 
   - Item `Check/mark` has `mark='c'` in description (via analysis of `chk`). 
   - Item `Check/ch` has `ch=True` (via value of variable `chk`).

4. Radio-checkmarks also have 2 ways to set.
   - Item `mr1: Select me` has `mark='r'` (via analysis of variable `act_rd`). 
   - Item `mr2: Select me` has `rd=True` (via analysis of `act_rd`).

5. Repro-code is made when you pass into method `ag.show_menu()` param `repro_to_file`. Example of such a repro-code (for the example menu)
```python
import  cudatext as app
m24765760=app.menu_proc(0,          app.MENU_CREATE)
m24766400=app.menu_proc(m24765760,app.MENU_ADD, caption='&Close dialog')
m24766720=app.menu_proc(m24765760,app.MENU_ADD, caption='&Cmd un')
app.menu_proc(m24766720,app.MENU_SET_ENABLED           , command=False)
app.menu_proc(m24765760,app.MENU_ADD, caption='-')
m24767360=app.menu_proc(m24765760,app.MENU_ADD, caption='&Check/mark')
app.menu_proc(m24767360,app.MENU_SET_CHECKED           , command=True)
m24767680=app.menu_proc(m24765760,app.MENU_ADD, caption='&Check/mark un')
app.menu_proc(m24767680,app.MENU_SET_CHECKED           , command=True)
app.menu_proc(m24767680,app.MENU_SET_ENABLED           , command=False)
m24768000=app.menu_proc(m24765760,app.MENU_ADD, caption='&Check/ch')
app.menu_proc(m24768000,app.MENU_SET_CHECKED           , command=True)
m24768320=app.menu_proc(m24765760,app.MENU_ADD, caption='&Check/ch un')
app.menu_proc(m24768320,app.MENU_SET_CHECKED           , command=True)
app.menu_proc(m24768320,app.MENU_SET_ENABLED           , command=False)
app.menu_proc(m24765760,app.MENU_ADD, caption='-')
m24768960=app.menu_proc(m24765760,app.MENU_ADD, caption='Radio group')
app.menu_proc(m24768960,app.MENU_SET_ENABLED           , command=False)
m24769280=app.menu_proc(m24765760,app.MENU_ADD, caption='&mr1: Select me')
app.menu_proc(m24769280,app.MENU_SET_CHECKED           , command=True)
app.menu_proc(m24769280,app.MENU_SET_RADIOITEM         , command=True)
m24769600=app.menu_proc(m24765760,app.MENU_ADD, caption='&mr2: Select me')
m24769920=app.menu_proc(m24765760,app.MENU_ADD, caption='&mr3: Select me')
app.menu_proc(m24769920,app.MENU_SET_ENABLED           , command=False)
app.menu_proc(m24765760,app.MENU_ADD, caption='-')
m24770560=app.menu_proc(m24765760,app.MENU_ADD, caption='&Sub')
m24770880=app.menu_proc(m24770560,app.MENU_ADD, caption='Sub &1')
app.menu_proc(m24770560,app.MENU_ADD, caption='-')
m24771520=app.menu_proc(m24770560,app.MENU_ADD, caption='Sub &2')
app.menu_proc(m24765760,app.MENU_SHOW                  , command='1221,251')
```

***

# Example 3. Translation of dialog to dlg_proc calls.
Purpose: translate code for wrapper into code which uses usual CudaText API.

Used keys/values: `opts`, `gen_repro_to_file`.

Example code
```python
from cuda_kv_dlg import *
if __name__ == '__main__' :
    def test_ag_repro(self):
        # Tricks: repro code
        DlgAg(
            ctrls=[0
   ,('b1',dict(tp='bttn',cap='Re&name me' ,x=0  ,y=  0      ,w=200))
   ,('l1',dict(tp='labl',cap='>he&re'     ,x=0  ,tid='e1'   ,w= 50))
   ,('e1',dict(tp='edit',val='Edit me'    ,x=50 ,t= 30      ,w=150))
   ,('b2',dict(tp='bttn',cap='Sh&ort me'  ,x=0  ,y= 60      ,w=200))
   ,('b3',dict(tp='bttn',cap='A&sk,Close' ,x=0  ,y= 90      ,w=200))
   ,('cl',dict(tp='bttn',cap='Close'      ,x=0  ,y=120      ,w=200,def_bttn=1))
   ][1:]
           ,form=dict(cap='Demo "repro-code"'   ,h=150      ,w=200)
           ,fid='e1'    # Start focus
           ,opts=dict(gen_repro_to_file='repro_ag.py')
        ).show()
```
Initial look

![default](https://user-images.githubusercontent.com/7419630/52785262-98cfd480-3068-11e9-9731-3073931fe080.png)

Makes file `<tempdir>/repro_ag.py` 
```python
idd=dlg_proc(0, DLG_CREATE)

idc=dlg_proc(idd, DLG_CTL_ADD,"button");dlg_proc(idd, DLG_CTL_PROP_SET, index=idc, prop={
'name':'b1', 'x':0, 'y':0, 'w':200, 'h':25, 'cap':'Re&name me'
,'tab_order':0, 'sp_l':0, 'sp_r':0, 'sp_t':0, 'sp_b':0, 'sp_a':0
,'tp':'bttn'})

idc=dlg_proc(idd, DLG_CTL_ADD,"label");dlg_proc(idd, DLG_CTL_PROP_SET, index=idc, prop={
'name':'l1', 'x':0, 'y':33, 'w':50, 'h':17, 'cap':'he&re'
,'tab_order':-1, 'ex0':True, 'sp_l':0, 'sp_r':0, 'sp_t':0, 'sp_b':0, 'sp_a':0
,'tp':'labl', 'tid':'e1'})

idc=dlg_proc(idd, DLG_CTL_ADD,"edit");dlg_proc(idd, DLG_CTL_PROP_SET, index=idc, prop={
'name':'e1', 'x':50, 'y':30, 'w':150, 'h':25, 'cap':'Edit me'
,'tab_order':1, 'sp_l':0, 'sp_r':0, 'sp_t':0, 'sp_b':0, 'sp_a':0
,'val':'Edit me'
,'tp':'edit', 't':30})

idc=dlg_proc(idd, DLG_CTL_ADD,"button");dlg_proc(idd, DLG_CTL_PROP_SET, index=idc, prop={
'name':'b2', 'x':0, 'y':60, 'w':200, 'h':25, 'cap':'Sh&ort me'
,'tab_order':2, 'sp_l':0, 'sp_r':0, 'sp_t':0, 'sp_b':0, 'sp_a':0
,'tp':'bttn'})

idc=dlg_proc(idd, DLG_CTL_ADD,"button");dlg_proc(idd, DLG_CTL_PROP_SET, index=idc, prop={
'name':'b3', 'x':0, 'y':90, 'w':200, 'h':25, 'cap':'A&sk,Close'
,'tab_order':3, 'sp_l':0, 'sp_r':0, 'sp_t':0, 'sp_b':0, 'sp_a':0
,'tp':'bttn'})

idc=dlg_proc(idd, DLG_CTL_ADD,"button");dlg_proc(idd, DLG_CTL_PROP_SET, index=idc, prop={
'name':'cl', 'x':0, 'y':120, 'w':200, 'h':25, 'cap':'Close'
,'tab_order':4, 'ex0':True, 'sp_l':0, 'sp_r':0, 'sp_t':0, 'sp_b':0, 'sp_a':0
,'tp':'bttn', 'def_bttn':1})

dlg_proc(idd, DLG_PROP_SET, prop={
'x':1126, 'y':460, 'w':221, 'h':166, 'cap':'Demo "repro-code"', 'tag':''
,'resize':False, 'topmost':True, 'focused':2
,'clicked': -1, 'vis': False, 'fid': 'e1', 'keypreview': True})
dlg_proc(idd, DLG_CTL_FOCUS, name="e1")
dlg_proc(idd, DLG_SHOW_MODAL)
dlg_proc(idd, DLG_FREE)
```
If you run code from this file, it will give

![default](https://user-images.githubusercontent.com/7419630/52789524-17327380-3075-11e9-9717-f57ed4683a0b.png)

Notes:
1. To get the repro-code, you don't need to show dialog, just create the object.

`DlgAg(ctrls=[...], form={...}, fid='...', opts={'gen_repro_to_file':'repro_ag.py'))`
