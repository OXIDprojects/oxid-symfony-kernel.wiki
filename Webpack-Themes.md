Themes werden direkt im `constructor` hinterlegt. 

In der Regel, gibt es ein Root- und ein Child-Theme. In diesem Beispiel gibt es drei Themes, in der Annahme, das `Wave-Theme`, wäre bereits auf den Kernel optimiert:

```
this.RootTheme = this.getTheme({ type: 'root', name: 'wave' })

this.Themes = [
    this.RootTheme,
    this.getTheme({ type: 'child', name: 'OxidRed' }, this.RootTheme)
    this.getTheme({ type: 'child', name: 'OxidBlue' }, this.RootTheme)
]
```
Mit dieser Einstellung, können zwei Themes verarbeitet werden.