# Using ePubChef
<h3>Initial Setup</h3>
First, see the "Installation" page if you havn't already.

To create a book titled: "My Book":
<ul>
<li>Copy the demo_recipe.yaml file and name it mybook_recipe.yaml. As a minimum, edit the title, author and chapters section. Other details can be updated and added as you go.</li>
<li>Start with just one or two chapters as your high level outline.</li>
<li>Open a command prompt and move to the directory containing ePubChef files and type: <em>python cook.py mybook</em>, hit enter.</li>
</ul>
Your (empty) eBook will be generated.

Add words by populating the files in the newly created mybook_raw folder. Give the scenes (.txt) files sensible names to help you. Chapters are identified by the first three digits, scenes within chapters by the next 4 digits.

Example file names (first digits are the chapter, second set are scene number):
_001_0010_Introduction.txt
_002_0010_joe_meets_sally.txt
_002_0020_joe_and_sally_eat_pizza.txt

Repeat <em>python cook.py mybook as often as you wish. The generated book "mybook.epub" is in your ePubChef root folder. The book can be read by any EPUB reader such as Readium or Caliber. Unzipped epub files are in mybook/OEPBS/contents should you wish to examine them.

<h3>Images and front/back matter</h3>


<h3>First EPUB Generation</h3>


To validate the EPUB and zip it use a tool such as Pagina (Windows) or
similar.  Amazon Kindle requires a further transformation called Kindlegen which
can be done with the Kindle Previewer or directly.

<h3>Example Recipe</h3>
<h4>Part 1 - meta-data</h4>
<p><img src="../images/recipe1.jpg" width="300" alt="recipe example 1" /></p>

<h4>Part 2 - Content</h4>
<p><img src="../images/recipe2.jpg" width="300" alt="recipe example 1" /></p>