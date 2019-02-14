### Декларативное создание и изменение контролов/формы
Декларативное описание применяется в конструкторе
```python
DlgAg(ctrls=[(cid,dict(...)),...], form=dict(...))
```
Каждый контрол должен иметь уникальное имя - `cid`. Все имена должны быть разными.
Кроме этих ограничений описания совершенно свободны. Если ключ не указывает на какое-то свойство контрола/формы, он пропускается.

Еще декларативное описание применяется в обработчиках событий, чтобы изменять контролы/форму: либо при вызове `ag.update()`, либо в возвращаемом словаре:
```python
def(cid, ag, data=''):
    ag.update(ctrls=[(cid,dict(...)),...], form=dict(...))
    return dict(ctrls=[(cid,dict(...)),...], form=dict(...))
```
На описание внутри обработчиков есть дополнительное ограничение - можно ссылаться только на существующие контролы. Ссылки на новые контролы приводят к ошибкам. Изменения типов игнорируются.

#### Описание одного контрола.
Это всегда пара `(cid, dict(...))` из уникального имени и словаря атрибутов.
Атрибуты контрола 
- (свойства)[http://wiki.freepascal.org/CudaText_API#Control_properties] и (события)[http://wiki.freepascal.org/CudaText_API#Control_events] из API CudaText
- дополнительные ключи от обертки
   - для расчета позиции: `t`, `b`, `l`, `r`, `tid`,
   - сокращения: `ali`=`align`, `sto`=`tab_stop`, `tor`=`tab_order`,
   - *внятные* имена для *хитрых* настроек: 
      - `def_bttn=1` вместо `ex0=1` для button, 
      - `min_max_inc='0,8,2'` вместо `ex0=0,ex1=8,ex2=2` для spinedit,
      - `url='...'` вместо `ex0='...'` для linklabel,
      - `grid=1` вместо `ex0=1` для listview,
      - `at_botttom=1` вместо `ex0=1` для tabs 
      - `grid=1` вместо `ex0=1` для listview,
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
  
### Процедурный способ извлечения состояния контролов/формы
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

### Сокращения для типов контролов
```
labl - label
lilb - linklabel
edit - edit
edtp - edit_pwd
sped - spinedit
memo - memo
bttn - button
rdio - radio
chck - check
chbt - checkbutton
chgp - checkgroup
rdgp - radiogroup
comb - combo
cmbr - combo_ro
libx - listbox
clbx - checklistbox
livw - listview
clvw - checklistview
tabs - tabs
clpn - colorpanel
imag - image
flbx - filter_listbox
flvw - filter_listview
bvel - bevel
pnel - panel
grop - group
splt - splitter
pags - pages
trvw - treeview
edtr - editor
stbr - statusbar
btex - button_ex
cols - columns
```