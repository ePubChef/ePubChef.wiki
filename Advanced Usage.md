# Advanced Usage

## Templates
You may alter existing templates or add new ones in the templates folder. If you create a new template, add its name in the front or back matter section of the book's recipe file. All recipe data items are available for use in all templates.

## Insert reader or purchaser specific data into the eBook
Additional point of sale recipe data can be provided on a per reader/purchaser basis. The seller should provide data in a mybook_raw/mybook_pos_recipe.yaml file which will be included in book generation. An example might be:

    purchaser: Fred Smith
    date: 2014-09-19
    country: USA
    transaction_id: frt553tge3ss6
    price: $4.99
    stats_url: http://jcobobooks.com/frt553tge3ss6/

Such data can be used in a template the same way data from the main recipe, for example:

    {{#point_of_sale}}
    <hr/>
    <p class="centered"><span class="ipadcenterfix">Purchased by: {{purchaser}} on {{date}} for {{{price}}}.    </span></p>
    <p class="centered"><span class="ipadcenterfix">Thank you.</span></p>
    <p class="centered">What did you think of this book:</p>
     <ul>
       <li><a href="{{stats_url}}lovedit">Loved it, show me more!</a></li>
       <li><a href="{{stats_url}}notforme">Not for me</a></li>
     </ul>
     <hr/>
    {{/point_of_sale}}

We will soon be demonstrating adding the point of sale data via an HTTP POST request to the ePubChef as might happen in a sales environment.

## eBook startup page
* Change the startup page in templates/contentopf.mustache <guide> section type=text entry if desired.