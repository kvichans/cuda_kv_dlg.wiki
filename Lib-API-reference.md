

### Описание контролов
Применяется в конструкторе
```python
DlgAg(ctrls=[(cid,dict(...)),...])
```
А так же в обработчиках событий, чтобы изменить контролы: либо при вызове `ag.update()`, либо в возвращаемом словаре:
```python
def(cid, ag, data=''):
    ag.update(ctrls=[(cid,dict(...)),...]
    return dict(ctrls=[(cid,dict(...)),...])
```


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