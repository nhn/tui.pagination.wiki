### Load require files

```html
...
<script type="text/javascript" src="jquery1.8.3.js"></script>
<script type="text/javascript" src="code-snippet.js"></script>
<script type="text/javascript" src="component-pagination.js"></script>
...
```

* Require files must be loaded first.

### Create Pagination

* Create instance with following options.
   * itemCount : Total item count
   * itemPerPage : Item count per page
   * pagePerPageList : Display page link count
   * page : page Display page after pagination draw
   * moveUnit : Unit for move
   * isCenterAlign : Whether current page keep center or not
   * insertTextNode : The coupler between page links <br>
(Ex &lt;a href="#">11&lt;/a>&lt;a href="#">12&lt;/a> => a can be "\n" or " ", use this option.
   * classPrefix : A prefix of class name
   * firstItemClassName : The class name will be granted first page link item
   * lastItemClassName : The class name will be granted first page link item
   * pageTemplate : The markup template to show page item such as 1, 2, 3, .. {=page} will be changed each page number
   * currentPageTemplate : The markup template for current page {=page} will be changed current page number
   * $pre_endOn : The button element to move first page. If this option is not exist and the element that has class 'pre_end', component do not create this button.The button element to move first page. If this option is not exist and the element that has class 'pre_end', component do not create this button.
   * $preOn : The button element to move previouse page. If this option is not exist and the element that has class 'pre', component do not create this button.
   * $nextOn : The button element to move next page. If this option is not exist and the element that has class 'next', component do not create this button.
   * $lastOn The button element to move last page. If this option is not exist and the element that has class 'last', component do not create this button.
   * $pre_endOff : The element to show that pre_endOn button is not enable. If this option is not exist and the element that has class 'pre_endOff', component do not create this button.
   * $preOff : The element to show that preOn button is not enable. If this option is not exist and the element that has class 'preOff', component do not create this button.
   * $nextOff : The element to show that nextOn button is not enable. If this option is not exist and the element that has class 'nextOff', component do not create this button.
   * $lastOff : The element to show that lastOn button is not enable. If this option is not exist and the element that has class 'lastOff', component do not create this button.
   * element : $element Pagination container


* First you have to make markup like next example.

``` html
....
<div class="paginate1 pagination loaded">
   <a href="#" class="pre_end">First</a>
   <a href="#" class="pre">Prev</a>
   <a href="#" class="next">Next</a>
   <a href="#" class="next_end">Last</a>
</div>
....
```

* And you can also make javascript code like next example.

````javascript
var pagination = new ne.component.Pagination({
    itemCount: 10,
    itemPerPage: 10,
    pagePerPageList: 10,
    page: 1,
    moveUnit: 'pagelist',
    isCenterAlign: false,
    insertTextNode: '',
    classPrefix: '',
    firstItemClassName: 'first-child',
    lastItemClassName: 'last-child',
    pageTemplate: '<a href="#">{=page}</a>',
    currentPageTemplate: '<strong>{=page}</strong>',
    $pre_endOn: $('.page1').find('.first'),
    $preOn: $('.page1').find('.prev'), 
    $nextOn: $('.page1').find('.next'),
    $lastOn: $('.page1').find('.last'),
    $pre_endOff: $('.page1').find('first_off'),
    $preOff: $('.page1').find('pre_off'),
    $nextOff: $('.page1').find('.next_off'),
    $lastOff: $('.page1').find('.last_off')
}, $('.paginate1'));
````
### Custom Event

* Custom event callback get parameter 'evetData'. The eventData include ePage that is target page.
* Next example call ajax and move page to 'ePage' defence on ajax result, If the custom event return false, pagination component escape from flow to move.

````javascript
pagination.on('beforeMove', function(eventData) {

    var ePage = eventData.page,
        result = ajax.call({page: ePage});
    if(result) {
        pagination. movePageTo(ePage);
    } else {
        return false;
    }

});
````

### Example for custom event
https://nhnent.github.io/fe.component-pagination/1.0.0/tutorial-sample1.html

### Notices
* If isCenterAlign option is set true, pageItemCount is odd better.
* The insertTextNode option can be change rendering.
* Each buttons show up only available case.