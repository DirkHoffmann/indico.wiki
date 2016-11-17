## Toolbars
### Left toolbar
> ![](http://i.imgur.com/fYX8p6x.png)

``` html
<div class="toolbar">...</div>
```
### Right toolbar
> ![](http://i.imgur.com/AN10IFj.png)

``` html
<div class="toolbar flex-right">...</div>
```
### Left and right toolbars
> ![](http://i.imgur.com/3GRaTOA.png)

``` html
<div class="flex space-between">
    <div class="toolbar">...</div>
    <div class="toolbar">...</div>
</div>
```

## Conference page
The template of a conference page should follow the structure below:
``` jinja
{% extends 'layout/conference_page_base.html' %}
```
The available blocks are:
* `title`
* `title_actions`
* `subtitle`
* `page_actions`
* `description`
* `info`
* `content`

### {% block content %}
The `content` block should be split to `<section>`s. The following structure will apply the proper styling and spacing to the sections of the page:
``` html
<section>
    <div class="header">
        <div class="header-row">
            <h3>{% trans %}Section title{% endtrans %}</h3>
            <!-- For a toolbar in the same line as the h3 just add a simple toolbar below it: -->
            <div class="toolbar">...</div>
        </div>
        <!-- Otherwise, if you want a toolbar (or toolbars) in the next line, just wrap them in a header-row div: -->
        <div class="header-row">
            <div class="toolbar stretch">...</div>
            <div class="toolbar">...</div>
        </div>
    </div>
    <div>
        <!-- Content of the section -->
    </div>
</section>