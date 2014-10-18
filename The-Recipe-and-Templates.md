# The ePubChef Recipe
This innocent text file "abook_recipe.yaml" is much more powerful than it looks. At first glance the recipe appears to be meta-data about the book, author name, ISBN number and such. You might think this date is easier submitted via a form. That is not the case; the recipe is much more flexible than a form.

Note the .yaml file extension. "YAML is a human-friendly data serialization standard for all programming languages." Sound scary, well you are closer to writing code with the recipe than you may think. The recipe file is read directly by the Python code and directly creates Python variables used by the ePubChef code and templates.

Some examples:
    title: Edge of the Seat
    author: Fred Smith

These are simple enough. This is how they are used in an ePubChef template such as that for the title page of a book:
     {{title}} was written by {{author}}.

Which will produce:
     Edge of the Seat was created by Fred Smith.

The templating works because the ePubChef passes the whole recipe into each template.

Optionally, one could add a new data item to the recipe, such as:
     color: green

and another xhtml fragment to a template:

     {{title}} was written by {{author}} {{#color}}who has {{color}} hair{{#hair_color}}.