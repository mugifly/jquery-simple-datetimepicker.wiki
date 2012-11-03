# Options
See below for explanation, options of this library.

## dateFormat

### Default value

yyyy-mm-dd hh:mm

### Example of use

```html
<div id="date_picker"> </div>
<script type="text/javascript">
    $(function(){
        $('#date_picker').dtpicker({
            'dateFormat' : 'yyyy/mm/dd hh:mm'
        });
    });
</script>
```

In that case...Sample output (input-field):

    2012/01/01 10:30

### Available format (example date: 2012-01-02 06:07)

* YYYY: Year (Full) - ex: 2012
* YY: Year (Century) - ex: 12
* MM: Month - ex: 01
* M: Month - ex: 1
* DD: Day - ex: 02
* D: Day - ex: 2
* HH: Hour - ex: 06
* H: Hour - ex: 6
* MM: Hour - ex: 07
* M: Hour - ex: 7

***

[Wiki top](Home)