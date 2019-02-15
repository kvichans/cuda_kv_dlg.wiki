Содержание
- [Декларативные описания](https://github.com/kvichans/cuda_kv_dlg/wiki/Lib-API-reference-%28ru%29#Декларативные-описания)
   - [Описание одного контрола](https://github.com/kvichans/cuda_kv_dlg/wiki/Lib-API-reference-%28ru%29#Описание-одного-контрола)
      - [Имена атрибутов контрола](https://github.com/kvichans/cuda_kv_dlg/wiki/Lib-API-reference-%28ru%29#Имена-атрибутов-контрола)
      - [Значения атрибутов контрола](https://github.com/kvichans/cuda_kv_dlg/wiki/Lib-API-reference-%28ru%29#Значения-атрибутов-контрола)
      - [Расчет позиции](https://github.com/kvichans/cuda_kv_dlg/wiki/Lib-API-reference-%28ru%29#Расчет-позиции)
- [Процедурный способ извлечения состояния контролов/формы](https://github.com/kvichans/cuda_kv_dlg/wiki/Lib-API-reference-%28ru%29#Процедурный-способ-извлечения-состояния-контролов/формы)

# Декларативные описания
Декларативное описание применяется в конструкторе
```python
DlgAg(ctrls=[(cid,dict(...)),...], form=dict(...))
```
Каждый контрол должен иметь уникальное имя - `cid`. Все имена должны быть разными.
Кроме этих ограничений описания совершенно свободны. Если ключ не указывает на какое-то свойство контрола/формы, он пропускается.

Еще декларативное описание применяется в обработчиках событий, чтобы изменять контролы/форму: при вызове `ag.update()` или в возвращаемом словаре:
```python
def my_callback(cid, ag, data=''):
    ag.update(ctrls=[(cid,dict(...)),...], form=dict(...))
    return dict(ctrls=[(cid,dict(...)),...], form=dict(...))
```
На *описания* внутри обработчиков есть дополнительное ограничение - можно ссылаться только на существующие контролы. Ссылки на новые контролы приводят к ошибкам. Изменения типов игнорируются.

## Описание одного контрола
Это всегда пара `(cid, dict(...))` из уникального имени и словаря атрибутов.

### Имена атрибутов контрола 
Ожидаются следующие имена:
- [Свойства](http://wiki.freepascal.org/CudaText_API#Control_properties) и [события](http://wiki.freepascal.org/CudaText_API#Control_events) из API CudaText.
- Дополнительные ключи от *обертки*
   - сокращения: 
      - `tp`=`type`, 
      - `cols`=`columns`, 
      - `ali`=`align`, 
      - `sto`=`tab_stop`, 
      - `tor`=`tab_order`,
   - для расчета позиции: `t`, `b`, `l`, `r`, `tid` ([подробности]()),
   - *внятные* имена для *хитрых* настроек: 
      - `def_bttn=1` вместо `ex0=1` для button, 
      - `min_max_inc='0,8,2'` вместо `ex0=0,ex1=8,ex2=2` для spinedit,
      - `url='...'` вместо `ex0='...'` для linklabel,
      - `grid=1` вместо `ex0=1` для listview,
      - `at_botttom=1` вместо `ex0=1` для tabs 
      - `ralign=1` вместо `ex0=1` для label (либо `cap='>...'`),
      - `ro_mono_brd='1,0,1'` вместо `ex0=1,ex1=0,ex2=1` для edit и memo,
   - обобщенная замена: 
      - `call` вместо `on_select` для listview и treeview, 
      - `call` вместо `on_click` для linklabel, 
      - `call` вместо `on_change` для остальных, 
   - сжатие одинаковых: 
      - `sp_lr=2` вместо `sp_l=2,sp_r=2`, 
      - `sp_lrt=2` вместо `sp_l=2,sp_r=2,sp_t=2`, 
      - `sp_lrb=2` вместо `sp_l=2,sp_r=2,sp_b=2`.

### Значения атрибутов контрола
1. Если ожидается значение численного или логического типа, то обертка не влияет на него.

2. Типы контролов, то есть значения атрибута `type` или `tp` могут писаться как в [API](http://wiki.freepascal.org/CudaText_API#Types_2), либо в виде сокращений:
```
labl - label           livw - listview       
lilb - linklabel       clvw - checklistview  
edit - edit            tabs - tabs           
edtp - edit_pwd        clpn - colorpanel     
sped - spinedit        imag - image          
memo - memo            flbx - filter_listbox 
bttn - button          flvw - filter_listview
rdio - radio           bvel - bevel          
chck - check           pnel - panel          
chbt - checkbutton     grop - group          
chgp - checkgroup      splt - splitter       
rdgp - radiogroup      pags - pages          
comb - combo           trvw - treeview       
cmbr - combo_ro        edtr - editor         
libx - listbox         stbr - statusbar      
clbx - checklistbox    btex - button_ex      
```

3. Сложные значения.
   - `val` для `memo` можно задать как список строк (могут содержать `'\t'`).
   - `val` для `chgp`/`checkgroup` можно задать  как список строк `'0'` или `'1'`.
   - `val` для `clbx`/`checklistbox` и `clvw`/`checklistview` можно задать в виде `(7,['0','1',...])` - первый элемент пары указывает на индекс выделенного элемента, второй - на расстановку галок.
   - `items` для `livw`/`listview` и `clvw`/`checklistview` можно задать в виде 
      - ([(name,width),...], [[cell,...],[cell,...],...]) 
      - в первом элементе пары заданы имена и ширины колонок
      - во втором элементе пары заданы значения ячеек по строкам.
   - `cols`/`columns` для `livw`/`listview` и `clvw`/`checklistview` можно задать в виде словаря с ключами
      - `'nm'` - имя колонки,
      - `'wd'` - ширина,
      - `'mi'` - минимальная ширина (умолчание 0),
      - `'ma'` - максимальная ширина (умолчание 0),
      - `'al'` - выравнивание (из "", "L", "R", "C", умолчание ""),
      - `'au'` - автоподбор ширины (из True, False, умолчание False),
      - `'vi'` - видимость (из True, False, умолчание True).

### Обработчики событий
В штатном API все обработчики имели такие [сигнатуры](http://wiki.freepascal.org/CudaText_API#Callbacks):
```python
def my(id_dlg, id_ctl, data=''):...         #function
class MyClass:
  def my(self, id_dlg, id_ctl, data=''):... #method
```
В таком виде их нельзя примерять в *обертке*. 
Нужно объявлять по разному для контролов и для формы.
1. Для [событий контролов](http://wiki.freepascal.org/CudaText_API#Control_events) нужно использовать формат 
```python
def my(cid, ag, data=''):...         #function
class MyClass:
  def my(self, cid, ag, data=''):... #method
```
Здесь
- cid - уникальное имя контрола, который перехватил событие,
- ag - экземпляр посредника
- data - доп. информация к некоторым событиям, например, указание нажатой клавиши для `do_mouse_down`.

2. Для перехвата [событий формы](http://wiki.freepascal.org/CudaText_API#Form_events) нужно использовать формат
```python
def my(ag, data=''):...         #function
class MyClass:
  def my(self, ag, data=''):...	#method
```

### Расчет позиции
1. Добавленные атрибуты `t`, `b`, `l`, `r` вместе со штатными атрибутами `x`, `y`, `h`, `w` позволяют гибко задавать положения контролов. Например
   - Если заданы `r` и `x`, то вычисляется `w`.
   - Если заданы `b` и `y`, то вычисляется `h`.

2. Некоторые контролы имеют фиксированную высоту, но она зависит от платформы. Для них не нужно задавать атрибут `h`, он будет подставлен *оберткой*. В частности, это относится к 
   - `bttn`/`button`,
   - `chbt`/`checkbutton`,
   - `labl`/`label`,
   - `comb`/`combo`,
   - `cmbr`/`combo_ro`,
   - `edit`,
   - `sped`/`spinedit`,
   - `chck`/`check`,
   - `rdio`/`radio`

3. Атрибут `tid` указывает на cid другого контрола. Вертикальное положение первого контрола подбирается так, чтобы *тексты* (не границы!) обоих контролов оказались на одном уровне. Например, при задании
```python
 ,('l1',dict(tp='labl',cap='>====' ,x= 0 ,y=0     ,w= 50))
 ,('e1',dict(tp='edit',val='=====' ,x=50 ,y=0     ,w=150))
``` 
получается

![bad](https://user-images.githubusercontent.com/7419630/52805020-b4ea6a80-3096-11e9-9ace-0880bc8cc2e7.png)

Но при задании
```python
 ,('l1',dict(tp='labl',cap='>====' ,x= 0 ,tid='e1' ,w= 50))
 ,('e1',dict(tp='edit',val='=====' ,x=50 ,t=  0    ,w=150))
```
получается

![good](https://user-images.githubusercontent.com/7419630/52804945-87052600-3096-11e9-9e14-4b192840abfa.png)

Замечания
- Атрибут `tid` может применяться к любому контролу, отображающему однострочный текст.
- Атрибут `tid` может ссылаться на любой контрол, отображающий однострочный текст.
- Выравнивание выполняется по-разному в зависимости от платформы (оконного менеджера в Win, Linux, Mac).
- Может потребоваться разовая ручная подстройка, если платформа неизвестная или измененная.

# Процедурный способ извлечения состояния контролов/формы
Посредник, то есть объект типа DlgAg, предоставляет следующие методы опросов
```python
    def cattr(self, cid, attr, live=True, defv=None)
    def cattrs(self, cid, attrs=None, live=True)
    def cval(self, cid, live=True, defv=None)
    def cvals(self, cids, live=True)
    def fattr(self, attr, live=True, defv=None)
    def fattrs(self, live=True, attrs=None)
```
Здесь
- `cid` - имя контрола из `ctrls=[(cid,dict(...)),...]`.
- `cids` - список из `cid` (любое перечисление).
- `attr` - любой из допустимых атрибутов контрола/формы (вместе с добавленными оберткой).
- `attrs` список из `attr` (любое перечисление). 
- `live` - указывает откуда брать значение(я): 
   - при `live=True` из состояния, которое в форме (с экрана),
   - при `live=False` из последнего декларативного описания (из памяти).
- `defv` - значение, которое нужно вернуть, если нет опрашиваемого атрибута.

