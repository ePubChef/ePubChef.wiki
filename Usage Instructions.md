# Using ePubChef

First, see the [Installation](Installation) page if you haven't already.

## Creating an eBook Shell
To create a book titled: "My Book":

Open a command prompt and move to the directory containing ePubChef files and type: 

     python cook.py mybook

Your empty eBook has now been generated into _epubs/mybook.epub_. Open it with an EPUB reader of your choice (eg. Adobe Digital Editions or Firefox epubreader plugin).

## Personalize the book and add text

* In a text editor open _mybook_raw/mybook_recipe.txt_. As a minimum, edit the title, author and chapters sections. Other details can be updated and added as you go.
* Start with just one or two chapters as your high-level outline.
* Three empty scene files have been created for you in the newly created "mybook_raw" folder. These were created from the default recipe. Give the files sensible names to help you remember what is in them. 
* Replace mybook_raw/images/cover_image.jpg with your cover. Suggested size is 2mb and width to height ratio of 1:1.5

Example file names -  first digits are the chapter, the second set are scene number. Follow the numbers with any text you like to remind you what is in the scene or chapter.

_010_0010_Introduction.txt

_020_0010_joe_meets_sally.txt

_020_0020_joe_and_sally_eat_pizza.txt

By numbering "010", "020",... you to easily add a new chapters such as "015" between them without renumbering. One section per chapter is created by the recipe, but you can add more by creating .txt files. Ensure the first 3 digits match the chapter code. The next 4 digits are used to order scenes in the book.

Repeat <em>python cook.py mybook</em> as often as you wish. The generated book "mybook.epub" is in your ePubChef's /epubs folder. Unzipped EPUB files are in mybook/OEPBS/contents should you wish to examine them.

     Tip: to repeat the previous command, use the up arrow in your command line - saves retyping.

Book text files may contain markup or HTML to produce lists, tables, links and other features.

There is a <em>demo</em> book with examples which you can alter and re-generate if you wish. It contains examples of most ePubChef features.

## Images and front/back matter
The front and back matter sections of the recipe can be altered as you wish. Change the order or sections, add or delete pages. Adding a new page will cause the creation of a .txt file in the mybook_raw folder. If you add a new type of page which does not have a template (templates folder) an empty template will be created for you.

## Make it Fancy
* To add drop caps to the start of each chapter, alter the <em>auto_dropcaps</em> setting in the recipe to _True_.
* Multi-level Table of Contents, see below.
* EpubChef will automatically tidy up typography such as replacing straight quotes with curly quotes.

## Creating your own style
The ePubChef templates as well as the CSS files can be freely modified and saved with your book. Multiple books can be created with one copy of the ePubChef files. These will all take the same style choices. Alternatively, each book can have its own set of ePubChef files and be independent.

Templates for each type of page of a book are in the templates directory. They are standard web HTML pages using  [Mustache templates](http://mustache.github.io/). To see the full data provided to the templates run in debug mode: _python cook.py demo kindlegen_ and view /debug/augmented...recipe.json.

## Multi-level Table of Contents
Separate chapters into parts and create a two level table of contents using the recipe. Refer to the commented example lines in the in the default recipe. There are two things to do. First define your parts with part_name values, second set a start_parts item in the chapter where you wish to start the part. Match the start_parts value with the associated part_name value. 


## EPUB Validation
To validate the EPUB and zip it use a tool such as Pagina (Windows) or similar. 
You can also install the epubcheck tool in the directory above ePubChef and have it automatically triggered by added a "validate" argument, eg. _python cook.py demo validate_.

## Kindle (.mobi), and PDF versions
The Calibre software can migrate an EPUB file to Kindle, PDF, or other formats. Kindle can also be produced more directly with kindlegen or the Kindle Previewer available free Amazon. You may trigger kindlegen from ePubChef with the command: _python cook.py demo kindlegen_. Kindlegen must have been installed in the directory above ePubChef.
