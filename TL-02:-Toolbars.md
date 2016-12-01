A toolbar is an element that groups together a set of buttons (but also other elements, ex: search fields).

## Organizing toolbar contents
The simplest version of a toolbar is the one that contains a set of `.i-button` elements.

Example:

![](http://i.imgur.com/g6ticBT.png)
``` html
<div class="toolbar">
    <a class="i-button">Button 1</a>
    <button class="i-button">Button 2</button>
</div>
```

Buttons in a `toolbar` can be grouped.

Example:

![](http://i.imgur.com/38Lytdo.png)
``` html
<div class="toolbar">
    <div class="group">
        <a class="i-button">Button 1</a>
        <button class="i-button">Button 2</button>
    </div>
    <a class="i-button">Button 3</a>
</div>
```

## Aligning toolbars
### Left toolbar

Example:

![](http://i.imgur.com/fYX8p6x.png)
``` html
<div class="toolbar">...</div>
```
### Right toolbar

Example:

![](http://i.imgur.com/AN10IFj.png)

``` html
<div class="toolbar f-j-end">...</div>
```
### Left and right toolbars

Example:

![](http://i.imgur.com/3GRaTOA.png)
``` html
<div class="toolbars">
    <div class="toolbar">...</div>
    <div class="toolbar">...</div>
</div>
```

## Spacing toolbars
A toolbar does not add any margins by itself. This is to avoid complex situations where a toolbar needs to be used in combination with other elements.
In case a top and/or bottom margin is required, the `.toolbar` and `.toolbars` classes provide the modifiers `.space-before` and `.space-after`.

Example:

``` html
<div class="toolbar space-after">...</div>
```

---
Images: http://imgur.com/a/sGoPk