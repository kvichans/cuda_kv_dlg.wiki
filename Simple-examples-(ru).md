# Пример 1.
Цели: 
- Использовать диалог для редактирования строки.
- Демо настроек для выравнивания подписи и редактора *в одну строку*.
- Демо при реакции на действия пользователя
   - перестановка фокуса, 
   - изменение надписи, 
   - перемещение кнопки. 

Примененные контролы: `label`, `edit`, `button`

Примененные ключи/значения/методы: `tid`, `>`, `def_bttn`, `on`, `update`, `on_exit`, `cattr`, `cval`, `fid`.

Код примера:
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

***

# Пример 2. Локальное меню
Цели: 
- Использовать посредника для отображения локального меню и реакций на его элементы

Код примера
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
            return ag.show_menu(name
                , mn_its
                , where, dx, dy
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
Стартовый вид диалога

![image](https://user-images.githubusercontent.com/7419630/53249580-79205800-36c9-11e9-9fb2-f0bfc974f282.png)

Если нажать ПКМ или клавишу ![image](https://user-images.githubusercontent.com/7419630/53251621-239a7a00-36ce-11e9-9eea-674eeedc1c2d.png) или `Shift+F10`, то под кнопкой появится локальное меню

![image](https://user-images.githubusercontent.com/7419630/53251181-1e88fb00-36cd-11e9-824a-24cbbdcf5673.png)

Если нажать ПКМ внутри многострочного редактора, то это же меню появится чуть правее и ниже курсора

![image](https://user-images.githubusercontent.com/7419630/53251215-352f5200-36cd-11e9-9051-9f6b6478f2cb.png)

Продолжение
- Если выбрать первый элемент меню, диалог закроется. 
- Если выбрать элемент `Check/mark` или `Check/ch`, то при следующем отображении *галка* появится/исчезнет.
- Если выбрать один из двух доступных элементов `mr1: Select me` или `mr2: Select me`, то при следующем отображении радио-марка встанет у него.
- При вызове локального меню над редактором формируется репро-код, использующий только штатные вызовы `menu_proc`.

Пояснения
1. Функция `do_menu` вызывается два раза:
   - Для кнопки - по событию `on_menu`. Посредник знает, что меню нужно показывать под контролом.
   - Для редактора нужно показывать меню возле курсора. Поэтому перехватывается `on_mouse_down`, в параметре `data` есть информация о кнопке (`if 1==data['btn']`) и положении курсора (`data['x']` и `data['y']`). Эта информация используется внутри `do_menu`, чтобы сформировать для посредника `where, dx, dy`.

2. Диалог закрывается при выборе первого элемента меню, так как функция `wnen_menu` возвращает для него `None`.

3. Элементы `Check/mark` и `Check/ch` выглядят и действуют похоже. Разница у них только в способе установки *галки*. Можно пользоваться любым из них. 
   - У `Check/mark` в описателе меню задано `mark='c'` (через анализ переменной `chk`). 
   - У `Check/ch` в описателе меню задано `ch=True` (через значение переменной `chk`).

4. У радио-марок тоже есть два способа задания.
   - У `mr1: Select me` в описателе меню задано `mark='r'` (через анализ переменной `act_rd`). 
   - У `mr2: Select me` в описателе меню задано `rd=True` (через анализ переменной `act_rd`).

5. Репро-код формируется если в метод `ag.show_menu()` передан параметр `repro_to_file`. Примерный вид репро-кода (для исходного меню примера)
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

# Пример 3. Трансляция диалога в вызовы dlg_proc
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
