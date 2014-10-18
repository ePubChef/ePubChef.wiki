The innocent text file "abook_recipe.yaml" is much more powerful than it looks. At first glance the recipe appears to be meta-data about the book, author name, ISBN number and such. You might think this date is easier submitted via a form. That is not the case; the recipe is much more flexible than a form.

Note the .yaml file extension. "YAML is a human-friendly data serialization standard for all programming languages." Sound scary, well you are closer to writing code with the recipe than you may think. The recipe file is read directly by the Python code and directly creates Python variables used by the ePubChef code and templates.

Some examples:

     title: Edge of the Seat

     author: Fred Smith

These are simple enough. Recipe data items are used in an ePubChef template like this:

     {{title}} was written by {{author}}.

Templates exist for each type of page such as table of contents, about the author, title page, copyright and others. A key template is the chapter template which we will see later. New templates can be added and existing ones changed or ignored. The template snippet above will produce:

      Edge of the Seat was created by Fred Smith.

The templating works because the ePubChef passes the whole recipe into each template.

Optionally, one could add a new data item to the recipe, such as:

      color: green

and extend the template's XHTML fragment:

     {{title}} was written by {{author}}{{#color}}, who has {{color}} hair{{#color}}.

If the "color" exists you will get:

 Edge of the Seat was created by Fred Smith, who has green hair.

If "color" has not been set:

 Edge of the Seat was created by Fred Smith.

EPubChef and thousands of web sites use Mustache templates.

# Chapters
The recipe section for a chapter might look like this:

     chapters:
          -  code: '010'
             name: In the Beginning
             intro: When time began...
          -  code: '020'
             name: In the Middle
             photo: jazz_frog.jpg

Here we have two levels of data. There are many chapters, each with a "code", "name", other data. As before, the data is flexible. One chapter has an "intro" while another has a "photo". 

The chapter template includes  these lines:

     <h1>Chapter {{nbr}}<br/>{{{name}}}</h1>
    {{#photo}}<img class="displayed" src="../images/{{photo}}" height="100" alt="{{photo}}" /><br/>{{/photo}}

As before, if data items are present in the recipe, they will be placed in the output by the template. In this case, the "intro" and/or the "photo" will be produced.

EpubChef is very flexible, just add data to the recipe and call it in a template. Note the {{nbr}} which has been created automatically by the ePubChef and is the chapter number.
