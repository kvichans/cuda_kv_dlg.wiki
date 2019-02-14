### Декларативное создание и изменение контролов/формы
Применяется в конструкторе
```python
DlgAg(ctrls=[(cid,dict(...)),...], form=dict(...))
```
А так же в обработчиках событий, чтобы изменить контролы: либо при вызове `ag.update()`, либо в возвращаемом словаре:
```python
def(cid, ag, data=''):
    ag.update(ctrls=[(cid,dict(...)),...], form=dict(...))
    return dict(ctrls=[(cid,dict(...)),...], form=dict(...))
```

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