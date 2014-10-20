# Insert reader or purchaser specific data into an eBook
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

Data can be used as social DRM. We will soon be demonstrating adding the point of sale data via an HTTP POST request to the ePubChef as might happen in a sales environment.

## Example data flow
Actors:

1. Purchaser - eg. Fred Smith
2. Seller - eg. jcbooks.com, an online eBook seller
3. eBookSupplier.com - eg. a server running ePubChef, could be part of jcbooks.com or not, they receive requests for a particular book and return an EPUB.
4. Reader - eg. Fred Smith

Flow:

1. Fred Smith decides to purchase the eBook "Heads and Tails" from jcbooks.com.
2. Fred enters his payment details, email address, and name to jcbooks.com
3. jcbooks.com accepts payment, creates a transaction id frt553tge3ss6 in their sales database.
4. jcbooks.com sends an eBook request to eBookSupplier.com. The request contains some of Fred's details
5. eBookSupplier.com generates an EPUB eBook (possibly a .mobi and pdf too) with Fred's details in the book.
6. Fred reads the book.

Details:

1. The book "Heads and Tails" is constructed with templates which use point of sale data (as described above)
2. If point of sale data is not present for eBpubChef generation point of sale sections in the generated book will be empty.
3. jcbooks.com could send an HTTP request to eBookSupplier.com with the point of sale data in the request body.
4. eBookSupplier.com would save the point of sale data in a yaml file "headsandtails_pos_data.yaml" before generating. Alternatively, ePubChef could be amended to accept point of sale data as a request argument.
5. ePubChef reads the "headsandtails_pos_data.yaml" data and makes it available to all book templates.

Notes:
Point of sale data in books requires EPUBS to be generated on the fly, at time of sale. Details items 1,2,4 and 5 are demonstrated in the demo book, see ePubChef code files  demo_raw/demo_recipe.yaml, templates/about_author.xhtml, and templates/title_page.xhtml. 

The about_author page template also demonstrates how a distributor (jcbooks.com) can insert links for a reader to click which include references to the purchase event.

     <li><a href="{{stats_url}}lovedit">Loved it, show me more!</a></li>
     
... where stats_url = http://jcobobooks.com/frt553tge3ss6/ from the headsandtails_pos_data.yaml.

The functionality described on this page is enabled by the ePubChef, but obviously requires coordination between the book seller and EPUB generator.