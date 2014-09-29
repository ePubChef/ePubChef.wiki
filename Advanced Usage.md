# Advanced Usage

## Templates
Alter existing templates or add new ones in the templates folder.  Alter and change the recipe. Items in the recipe are available for use by templates.

## Insert reader or purchaser specific data into the eBook
Additional point of sale recipe data can be provided on a per reader/purchaser basis. The seller should provide data in a mybook_raw/mybook_pos_recipe.yaml file which will be included in book generation. An example might be:

# Point of Sale Date
purchaser: Fred Smith
date: 2014-09-19
country: USA
transaction_id: frt553tge3ss6
price: $4.99
stats_url: http://jcobobooks.com/frt553tge3ss6/


## eBook startup page
* Change the startup page in templates/contentopf.mustache <guide> section type=text entry if desired.