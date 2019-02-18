# Пример 1.
Цели: 
- Использовать диалог для редактирования строки.
- Демо настроек для выравнивания подписи и редактора *в одну строку*.
- Демо при реакции на действия пользователя
   - перестановка фокуса, 
   - изменение надписи, 
   - перемещение кнопки. 

Примененные контролы: `label`, `edit`, `button`

Примененные ключи/значения/методы: `tid`, `>`, `def_bttn`, `call`, `update`, `on_exit`, `cattr`, `cval`, `fid`.

Код примера:
```python
from cuda_kv_dlg import *
if __name__ == '__main__' :
    def test_1_dlg_ag(self):
        val4edit    = 'Edit me'    # String to edit with dialog
        print('old val4edit=',val4edit)
        def do_acts(name, ag, data=''):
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
Стартовый вид

![default](https://user-images.githubusercontent.com/7419630/52783796-0d544480-3064-11e9-8e13-3d482743f784.png)

После клика по "Rename me"

![default](https://user-images.githubusercontent.com/7419630/52808506-18789600-309f-11e9-8ff2-fafac1089f5d.png)

После клика по "Short me"

![default](https://user-images.githubusercontent.com/7419630/52808575-45c54400-309f-11e9-8e2f-43424ec123ec.png)

Пояснения
1. Фокус на редактор при запуске диалога: `fid='e1'` в конструкторе DlgAg.
2. *Кнопка по умолчанию*: `def_bttn=1` при перечислении контролов.
3. Автоматическое выравнивание подписи `here` и строки `Edit me`: 
   - у редактора `e1` вместо `y` задан атрибут `t`,
   - у подписи `l1` вместо `y` задан атрибут `tid`, который указывает на `e1`.
4. Перехват события: `on` для кнопок вместо `on_change`.
5. Два способа обновить диалог в реакции на событие (структура описаний не зависит от способа):
   - вызывать `ag.update` с описанием изменений (см `name=='b2'`),
   - вернуть описания изменений (см `name=='b1'`).

# Пример 2
Цель: трансляция кода *с оберткой* в код, состоящий только из вызовов штатного API.

Примененные ключи/значения: `opts`, `gen_repro_to_file`.

Код примера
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
при вызове показывает 

![default](https://user-images.githubusercontent.com/7419630/52785262-98cfd480-3068-11e9-9731-3073931fe080.png)

и создает файл `<tempdir>/repro_ag.py` 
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
Если запустить код из этого файла, то появится 

![default](https://user-images.githubusercontent.com/7419630/52789524-17327380-3075-11e9-9717-f57ed4683a0b.png)

Пояснения
1. Чтобы получить репро-код не обязательно показывать диалог - достаточно только создать объект

`DlgAg(ctrls=[...], form={...}, fid='...', opts={'gen_repro_to_file':'repro_ag.py'))`
