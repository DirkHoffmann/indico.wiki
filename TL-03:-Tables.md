### `.i-table-widget`

![](http://i.imgur.com/fmUAACO.png)

``` html
<table class="i-table-widget">
    <thead>
        <tr>
            <th>col1</th>
            <th>col2</th>
            <th>col3</th>
            <th class="thin-column"></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>lorem</td>
            <td>lorem</td>
            <td>lorem</td>
            <td class="thin-column">
                <a href="#" class="icon-edit"></a>
                <a href="#" class="icon-remove"></a>
            </td>
        </tr>
    </tbody>
</table>
```

#### with sortable rows and sortable columns

![](http://i.imgur.com/gOIdnSm.png)

> Example: `indico/modules/events/contributions/templates/management/_subcontribution_list.html` ([link](https://github.com/indico/indico/blob/master/indico/modules/events/contributions/templates/management/_subcontribution_list.html))

#### Using inside an `.i-box`

![](http://i.imgur.com/huGFbTg.png)

``` html
<div class="i-box">
    <div class="i-box-header">
        <div class="i-box-title">i-box</div>
        <div class="i-box-buttons toolbar">
            <a class="i-button">i-box button</a>
        </div>
    </div>
    <div class="i-box-table-widget">
        <table class="i-table-widget">
            ...
        </table>
    </div>
</div>
```